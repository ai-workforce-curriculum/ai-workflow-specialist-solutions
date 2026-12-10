# Exercise 01 — OpenAI Responses + Anthropic Messages in a Workflow Step (Solution)

> Reference solution: build the same "summarize an intake request into a structured ticket"
> workflow step twice — once with the OpenAI Responses API and once with the Anthropic
> Messages API — returning a shared internal `Ticket` schema so downstream steps are
> provider-agnostic. Includes a shape comparison, auth/retry patterns, and observability notes.

## Overview

As an AI Workflow Specialist, you rarely own the inference infrastructure. You own the
step-level call: prompt, structured output schema, model-tier choice from an approved
list, error handling, and the telemetry that proves the step is doing its job. The two
primitives you will hit most often are:

- OpenAI **Responses API** (`client.responses.create`) — the current canonical endpoint
  for new OpenAI builds; supersedes Chat Completions for new code. It unifies
  instructions, inputs, tools, and structured output.
- Anthropic **Messages API** (`client.messages.create`) — the native, only-supported
  surface on Anthropic. System prompt is a top-level field; structured output is
  typically produced by forcing a tool call.

This exercise shows the parity (both are "prompt in, structured ticket out") and the
small divergences that leak into your step wiring: role structure, system vs
instructions, how you pin JSON output, stop reason names, and usage fields.

---

## 1. Shared contract: the `Ticket` schema

Downstream workflow steps (routing, SLA assignment, CRM write-back) must not care which
provider ran. Define one schema, used by both implementations.

```python
# ticket_schema.py
from typing import Literal, TypedDict

Severity = Literal["low", "medium", "high", "critical"]
Category = Literal["billing", "bug", "feature_request", "access", "other"]

class Ticket(TypedDict):
    title: str
    summary: str
    category: Category
    severity: Severity
    customer_sentiment: Literal["positive", "neutral", "negative"]
    needs_human_review: bool

TICKET_JSON_SCHEMA = {
    "type": "object",
    "additionalProperties": False,
    "required": [
        "title", "summary", "category", "severity",
        "customer_sentiment", "needs_human_review",
    ],
    "properties": {
        "title": {"type": "string", "maxLength": 120},
        "summary": {"type": "string", "maxLength": 1000},
        "category": {
            "type": "string",
            "enum": ["billing", "bug", "feature_request", "access", "other"],
        },
        "severity": {
            "type": "string",
            "enum": ["low", "medium", "high", "critical"],
        },
        "customer_sentiment": {
            "type": "string",
            "enum": ["positive", "neutral", "negative"],
        },
        "needs_human_review": {"type": "boolean"},
    },
}
```

The same `TICKET_JSON_SCHEMA` object feeds both providers — OpenAI consumes it via
`response_format`, Anthropic consumes it via a tool's `input_schema`.

---

## 2. Shared prompt

Keep prompt wording identical between implementations so the only variable is the
provider. Treat the prompt as data that lives next to the step, not inside the client
code.

```python
# prompts.py
SYSTEM_PROMPT = (
    "You are an intake triage assistant for a B2B SaaS support team. "
    "Given a raw customer intake message, emit a single structured ticket. "
    "Rules:\n"
    "- Keep the title under 120 chars, imperative voice.\n"
    "- Set severity=critical only if the customer reports data loss, outage, "
    "  security incident, or explicit churn threat.\n"
    "- Set needs_human_review=true if the request mentions legal, security, "
    "  refunds over $1000, or if sentiment is strongly negative.\n"
    "- Never invent fields. If unknown, use category=other and severity=low."
)

def user_prompt(intake_text: str) -> str:
    return f"Intake message:\n---\n{intake_text}\n---"
```

---

## 3. OpenAI Responses implementation

```python
# providers/openai_step.py
import os, time, logging, uuid
from openai import OpenAI, APIError, RateLimitError, APITimeoutError
from ticket_schema import Ticket, TICKET_JSON_SCHEMA
from prompts import SYSTEM_PROMPT, user_prompt

log = logging.getLogger("workflow.step.triage.openai")
_client = OpenAI(api_key=os.environ["OPENAI_API_KEY"])

OPENAI_MODEL = os.getenv("OPENAI_TRIAGE_MODEL", "gpt-4o-mini")

def run_openai(intake_text: str, correlation_id: str | None = None) -> Ticket:
    correlation_id = correlation_id or str(uuid.uuid4())
    started = time.monotonic()

    resp = _with_retry(lambda: _client.responses.create(
        model=OPENAI_MODEL,
        instructions=SYSTEM_PROMPT,
        input=[{"role": "user", "content": user_prompt(intake_text)}],
        response_format={
            "type": "json_schema",
            "json_schema": {
                "name": "Ticket",
                "schema": TICKET_JSON_SCHEMA,
                "strict": True,
            },
        },
        max_output_tokens=600,
    ))

    latency_ms = int((time.monotonic() - started) * 1000)

    # Responses API: `output_text` is the convenience accessor for the first
    # text output block. For strict json_schema, it is a JSON string.
    import json
    ticket: Ticket = json.loads(resp.output_text)

    log.info(
        "triage_step_ok",
        extra={
            "provider": "openai",
            "model": OPENAI_MODEL,
            "correlation_id": correlation_id,
            "latency_ms": latency_ms,
            "prompt_tokens": resp.usage.input_tokens,
            "completion_tokens": resp.usage.output_tokens,
            "stop_reason": getattr(resp, "stop_reason", None),
        },
    )
    return ticket

def _with_retry(fn, attempts: int = 4, base_delay: float = 0.5):
    for i in range(attempts):
        try:
            return fn()
        except (RateLimitError, APITimeoutError) as e:
            if i == attempts - 1:
                raise
            delay = base_delay * (2 ** i)
            log.warning("retryable_error", extra={"err": str(e), "delay_s": delay})
            time.sleep(delay)
        except APIError:
            raise
```

Key points:

- `instructions=` carries the system prompt; `input=` carries the user turn(s).
- `response_format={"type": "json_schema", ..., "strict": True}` pins the output shape.
  The model will refuse rather than produce invalid JSON, and `output_text` is a parseable
  JSON string.
- `resp.usage.input_tokens` / `resp.usage.output_tokens` are the fields to log.

---

## 4. Anthropic Messages implementation

Anthropic does not expose a strict `response_format`. The practitioner pattern is to
define a tool whose `input_schema` is your target JSON schema and force the model to
call it with `tool_choice`.

```python
# providers/anthropic_step.py
import os, time, logging, uuid
import anthropic
from anthropic import APIError, APITimeoutError, RateLimitError
from ticket_schema import Ticket, TICKET_JSON_SCHEMA
from prompts import SYSTEM_PROMPT, user_prompt

log = logging.getLogger("workflow.step.triage.anthropic")
_client = anthropic.Anthropic(api_key=os.environ["ANTHROPIC_API_KEY"])

ANTHROPIC_MODEL = os.getenv("ANTHROPIC_TRIAGE_MODEL", "claude-haiku-4-5")

EMIT_TICKET_TOOL = {
    "name": "emit_ticket",
    "description": "Emit the final structured triage ticket. Call exactly once.",
    "input_schema": TICKET_JSON_SCHEMA,
}

def run_anthropic(intake_text: str, correlation_id: str | None = None) -> Ticket:
    correlation_id = correlation_id or str(uuid.uuid4())
    started = time.monotonic()

    resp = _with_retry(lambda: _client.messages.create(
        model=ANTHROPIC_MODEL,
        system=SYSTEM_PROMPT,
        max_tokens=600,
        tools=[EMIT_TICKET_TOOL],
        tool_choice={"type": "tool", "name": "emit_ticket"},
        messages=[{"role": "user", "content": user_prompt(intake_text)}],
    ))

    latency_ms = int((time.monotonic() - started) * 1000)

    # content is a list of blocks; find the forced tool_use block.
    ticket: Ticket | None = None
    for block in resp.content:
        if block.type == "tool_use" and block.name == "emit_ticket":
            ticket = block.input  # already a dict, schema-shaped
            break
    if ticket is None:
        raise RuntimeError("anthropic_no_tool_use_block")

    log.info(
        "triage_step_ok",
        extra={
            "provider": "anthropic",
            "model": ANTHROPIC_MODEL,
            "correlation_id": correlation_id,
            "latency_ms": latency_ms,
            "prompt_tokens": resp.usage.input_tokens,
            "completion_tokens": resp.usage.output_tokens,
            "stop_reason": resp.stop_reason,
        },
    )
    return ticket

def _with_retry(fn, attempts: int = 4, base_delay: float = 0.5):
    for i in range(attempts):
        try:
            return fn()
        except (RateLimitError, APITimeoutError) as e:
            if i == attempts - 1:
                raise
            delay = base_delay * (2 ** i)
            log.warning("retryable_error", extra={"err": str(e), "delay_s": delay})
            time.sleep(delay)
        except APIError:
            raise
```

Key points:

- `system=` is a top-level kwarg, not a message with `role: "system"`.
- `max_tokens` is **required** on Anthropic; OpenAI's `max_output_tokens` is optional.
- `tool_choice={"type": "tool", "name": "emit_ticket"}` forces the model to return a
  tool-use block containing a validated JSON object in `block.input`.
- `stop_reason` of a successful forced tool call is typically `"tool_use"`, not `"end_turn"`.

---

## 5. Provider-agnostic step wrapper

```python
# step.py
from typing import Literal
from ticket_schema import Ticket
from providers.openai_step import run_openai
from providers.anthropic_step import run_anthropic

Provider = Literal["openai", "anthropic"]

def triage_step(
    intake_text: str,
    provider: Provider,
    correlation_id: str | None = None,
) -> Ticket:
    if provider == "openai":
        return run_openai(intake_text, correlation_id)
    if provider == "anthropic":
        return run_anthropic(intake_text, correlation_id)
    raise ValueError(f"unknown provider: {provider}")
```

Downstream steps receive a `Ticket` dict and have no idea which vendor served it. That
is the point: you get to switch providers for cost, latency, residency, or outage
reasons without touching the rest of the workflow.

---

## 6. Side-by-side shape comparison

| Concern                    | OpenAI Responses                                                             | Anthropic Messages                                                           |
|----------------------------|------------------------------------------------------------------------------|------------------------------------------------------------------------------|
| Python entrypoint          | `client.responses.create(...)`                                               | `client.messages.create(...)`                                                |
| System prompt              | `instructions="..."` top-level kwarg                                         | `system="..."` top-level kwarg                                               |
| Message roles              | `input=[{"role":"user","content":...}, ...]`; no system role in messages     | `messages=[{"role":"user",...},{"role":"assistant",...}]`; no system role    |
| Content shape (user)       | string or list of typed parts                                                | string or list of blocks (`text`, `image`, `tool_result`, ...)               |
| Max output tokens          | `max_output_tokens` (optional)                                               | `max_tokens` (REQUIRED)                                                      |
| Force JSON output          | `response_format={"type":"json_schema","json_schema":{...,"strict":true}}`   | Define tool with `input_schema`; set `tool_choice={"type":"tool","name":...}`|
| Parse structured output    | `json.loads(resp.output_text)`                                               | Find `block.type=="tool_use"`; `block.input` is a dict                       |
| Tool definitions           | `tools=[{"type":"function","function":{...}}]`                               | `tools=[{"name":...,"description":...,"input_schema":{...}}]`                |
| Stop reason field          | `resp.stop_reason` (e.g. `"stop"`, `"max_output_tokens"`, `"tool_calls"`)    | `resp.stop_reason` (e.g. `"end_turn"`, `"max_tokens"`, `"tool_use"`)         |
| Input token usage          | `resp.usage.input_tokens`                                                    | `resp.usage.input_tokens`                                                    |
| Output token usage         | `resp.usage.output_tokens`                                                   | `resp.usage.output_tokens`                                                   |
| Streaming shape            | SSE event types: `response.output_text.delta`, `response.completed`, etc.    | SSE event types: `message_start`, `content_block_delta`, `message_stop`      |
| Error class (rate limit)   | `openai.RateLimitError`                                                      | `anthropic.RateLimitError`                                                   |
| Error class (timeout)      | `openai.APITimeoutError`                                                     | `anthropic.APITimeoutError`                                                  |

---

## 7. Auth, env, and model selection

Keep secrets and model pins out of code. Treat model IDs as config so you can rotate
tiers without a code change.

```bash
# .env (loaded by your runtime or platform secret store; never commit)
OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=sk-ant-...
OPENAI_TRIAGE_MODEL=gpt-4o-mini
ANTHROPIC_TRIAGE_MODEL=claude-haiku-4-5
```

Model tier guidance for this step (an intake summarizer is small-context, low-risk):

| Tier       | OpenAI example   | Anthropic example      | Use when                                                     |
|------------|------------------|------------------------|--------------------------------------------------------------|
| Small/fast | `gpt-4o-mini`    | `claude-haiku-4-5`     | High volume, tight latency, structured output is the goal.   |
| Mid        | `gpt-4o`         | `claude-sonnet-4-5`    | Edge cases, nuanced sentiment, rare languages.               |
| Large      | (reasoning tier) | `claude-opus-4`        | Policy-sensitive or multi-document inputs. Usually overkill. |

Only use models on your org's approved-vendor list. The workflow specialist does not
onboard new vendors.

---

## 8. Error handling and retry

Both SDKs expose comparable exception classes. Retry only the transient ones with
capped exponential backoff; surface everything else so the workflow platform can mark
the step failed.

Retryable:

- Rate limit (`RateLimitError`) — backoff, then retry.
- Timeout (`APITimeoutError`) — backoff, then retry.
- 5xx `APIStatusError` — backoff, then retry.

Not retryable (fail the step, alert):

- 4xx `BadRequestError` / `AuthenticationError` / `PermissionDeniedError` — your prompt,
  key, or model ID is wrong; retrying will not fix it.
- Content-policy refusals — route to `needs_human_review=true` instead of retrying.

The `_with_retry` helper in sections 3 and 4 covers the common case: 4 attempts, 0.5s
base, doubling. Keep attempts low; the workflow platform itself usually has a
step-level retry you don't want to multiply against.

---

## 9. Observability: what to log per call

Emit one structured log line per provider call. The workflow specialist uses these to
report ROI, debug drift, and compare providers.

| Field              | Why                                                        |
|--------------------|------------------------------------------------------------|
| `correlation_id`   | Stitch logs across workflow steps and external systems.    |
| `provider`         | `"openai"` or `"anthropic"` for A/B and cost attribution.  |
| `model`            | Exact pinned model ID (not a tier alias).                  |
| `latency_ms`       | Wall-clock on your side, start to parsed result.           |
| `prompt_tokens`    | `usage.input_tokens`.                                      |
| `completion_tokens`| `usage.output_tokens`.                                     |
| `stop_reason`      | Detects truncation (`max_tokens` / `max_output_tokens`).   |
| `retry_count`      | Transient-error visibility.                                |
| `schema_valid`     | Did the parsed output validate against `Ticket`?           |
| `needs_human_review` | Feeds downstream handoff dashboards.                     |

Do NOT log the raw intake text or the full model output by default — intake messages
may contain PII. Log a hash plus length, and gate full-payload logging behind a
debug flag.

Pricing note: pull current per-million-token prices for each listed model from the
provider pricing pages at review time rather than hard-coding them into this solution.
Prices move; the shape of the cost calculation does not.

---

## 10. Picking a provider for THIS step

Practitioner guidance only; your approved-vendor list wins ties.

| Factor                      | Lean OpenAI when...                               | Lean Anthropic when...                                      |
|-----------------------------|---------------------------------------------------|-------------------------------------------------------------|
| Structured output ergonomics| You want strict JSON-schema enforcement natively. | You already standardize on tool-use blocks across steps.    |
| Data residency              | Your approved region is covered by OpenAI tenancy.| Your approved region is covered by Anthropic / a cloud resale (e.g. Bedrock, Vertex). |
| Latency target              | Benchmark on your own traffic; do not trust marketing numbers. | Benchmark on your own traffic; do not trust marketing numbers. |
| Existing contracts          | Org already has an OpenAI enterprise agreement.   | Org already has an Anthropic / Bedrock / Vertex contract.   |
| Long-context inputs         | Rare for an intake step; usually not a factor.    | Rare for an intake step; usually not a factor.              |
| Risk of refusals on intake  | Test with your real intake corpus.                | Test with your real intake corpus.                          |

For an intake triage step specifically: both the small/fast tier on either provider
will handle it. Pick based on (1) approved vendor list, (2) measured latency on your
own traffic, (3) your org's existing contract.

---

## Validation

Learner-testable checklist:

- [ ] `run_openai("Our account is locked and the CTO is on the line.")` returns a
      `Ticket` dict that validates against `TICKET_JSON_SCHEMA`.
- [ ] `run_anthropic(...)` on the same input returns a `Ticket` dict with the same keys.
- [ ] Both implementations log `provider`, `model`, `latency_ms`, `prompt_tokens`,
      `completion_tokens`, `stop_reason`, `correlation_id`.
- [ ] Removing `tool_choice` from the Anthropic call breaks the test (you no longer
      guarantee a tool_use block) — confirming that forced tool choice is what gives
      you structured output on Anthropic.
- [ ] Setting `max_output_tokens=10` on the OpenAI call causes `stop_reason` to indicate
      truncation and the parse step to fail cleanly.
- [ ] Injecting an invalid `OPENAI_API_KEY` surfaces an `AuthenticationError` and is
      NOT retried.
- [ ] A simulated `RateLimitError` triggers at least one retry with increasing delay.
- [ ] The downstream caller (`triage_step`) does not import either SDK directly.

---

## Rubric

| Criterion                                | Weight | Evidence                                                        |
|------------------------------------------|--------|-----------------------------------------------------------------|
| Shared `Ticket` schema reused by both    | 15%    | One schema object, consumed by both providers.                  |
| OpenAI Responses call is correct         | 15%    | Uses `responses.create`, `instructions`, `response_format` JSON schema, strict. |
| Anthropic Messages call is correct       | 15%    | Uses `messages.create`, `system`, forced tool_choice for structured output. |
| Provider-agnostic wrapper                | 10%    | Caller receives `Ticket` without importing SDKs.                |
| Retry + error taxonomy                   | 10%    | Retries only transient errors; capped backoff; non-retryables surfaced. |
| Side-by-side shape table                 | 10%    | Covers system prompt, roles, structured output, usage, stop reason, streaming. |
| Observability fields                     | 10%    | Logs provider, model, latency, tokens, correlation_id, stop_reason. |
| Provider selection guidance              | 10%    | Framed as practitioner tradeoffs, not vendor advocacy.          |
| Security hygiene                         |  5%    | Keys from env; intake payload not logged in plaintext by default. |

---

## Common mistakes

- **Treating system prompt as a message.** On Responses it is `instructions=`; on
  Messages it is `system=`. Putting `{"role":"system", ...}` into either `input` or
  `messages` is wrong and will either be ignored or raise.
- **Assuming Anthropic has a `response_format`.** It does not. Force JSON output via a
  tool with an `input_schema` and `tool_choice={"type":"tool","name":...}`.
- **Forgetting `max_tokens` on Anthropic.** It is required; omitting it raises a
  `BadRequestError`. Set it to an honest ceiling for your schema size.
- **Parsing `output_text` as a dict.** On OpenAI Responses with strict JSON schema,
  `output_text` is a **string** containing JSON — you still call `json.loads`.
- **Retrying 4xx errors.** `BadRequestError`, `AuthenticationError`, and
  `PermissionDeniedError` are terminal. Retrying them burns quota and hides bugs.
- **Logging raw intake text.** Intake messages often contain PII; log hashes/lengths
  by default and gate full payloads behind a debug flag.
- **Hard-coding model IDs.** Put them in env/config so you can rotate tiers or respond
  to a deprecation notice without a code change.
- **Multiplying retries.** If the workflow platform already retries failed steps and
  your code retries 4 times, a transient blip becomes 16 calls against the provider.

---

## References

- OpenAI — Responses API reference: https://platform.openai.com/docs/api-reference/responses
- OpenAI — Structured Outputs guide: https://platform.openai.com/docs/guides/structured-outputs
- OpenAI — Python SDK: https://github.com/openai/openai-python
- Anthropic — Messages API reference: https://docs.anthropic.com/en/api/messages
- Anthropic — Tool use guide: https://docs.anthropic.com/en/docs/build-with-claude/tool-use
- Anthropic — Python SDK: https://github.com/anthropics/anthropic-sdk-python
- OWASP — Top 10 for LLM Applications: https://owasp.org/www-project-top-10-for-large-language-model-applications/
- NIST — AI Risk Management Framework: https://www.nist.gov/itl/ai-risk-management-framework
