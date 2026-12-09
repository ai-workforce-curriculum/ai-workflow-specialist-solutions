# Exercise 03 — Structured Output With Repair Loop (Solution)

> Structured output is the contract between an LLM step and the rest of your workflow. If the JSON drifts, the next
> step breaks. Prefer provider-native strict mode, validate anyway, and bound the repair loop so you fail closed
> instead of looping forever.

## Overview

A workflow step that consumes LLM output is a function with a typed input. Free-form text is not a typed input;
JSON that matches a schema is. This exercise builds an "ExtractedInvoice" step three ways: (1) OpenAI Structured
Outputs with `strict: true`, (2) Anthropic tool use with a JSON schema and forced `tool_choice`, and (3) a
prompt-only fallback with a bounded repair loop for models or providers that do not support strict mode.

The non-negotiable invariants are: `temperature = 0` for extraction, a Pydantic (or `jsonschema`) validator in
front of every downstream consumer, a repair budget of `N = 2` attempts, and a deterministic human-review branch
when the budget is exhausted. Strict mode changes the problem but does not remove the validator — the schema can
still admit garbage values (empty strings, negative totals, impossible dates), so defense-in-depth stays.

---

## 1. The schema

Model the invoice once. The same Pydantic class generates the JSON Schema for OpenAI, the `input_schema` for
Anthropic tools, and the runtime validator for both.

```python
# schemas.py
from __future__ import annotations

from datetime import date
from decimal import Decimal
from typing import Literal

from pydantic import BaseModel, Field, condecimal, field_validator


Currency = Literal["USD", "EUR", "GBP", "JPY", "CAD", "AUD"]


class LineItem(BaseModel):
    description: str = Field(min_length=1, max_length=512)
    quantity: condecimal(gt=0, max_digits=10, decimal_places=3)
    unit_price: condecimal(ge=0, max_digits=12, decimal_places=2)
    amount: condecimal(ge=0, max_digits=12, decimal_places=2)


class ExtractedInvoice(BaseModel):
    invoice_id: str = Field(min_length=1, max_length=64)
    vendor: str = Field(min_length=1, max_length=256)
    date: date
    line_items: list[LineItem] = Field(min_length=1, max_length=500)
    total: condecimal(ge=0, max_digits=14, decimal_places=2)
    currency: Currency

    @field_validator("date")
    @classmethod
    def not_in_future(cls, v: date) -> date:
        # Invoices are historical. Future dates signal an extraction error.
        if v > date.today():
            raise ValueError("invoice date is in the future")
        return v


def invoice_json_schema() -> dict:
    """JSON Schema compatible with OpenAI Structured Outputs (strict=true)."""
    schema = ExtractedInvoice.model_json_schema()
    # Strict mode requires additionalProperties: false and every property in `required`.
    _harden(schema)
    return schema


def _harden(node: dict) -> None:
    if node.get("type") == "object":
        node["additionalProperties"] = False
        node["required"] = list(node.get("properties", {}).keys())
    for v in node.get("properties", {}).values():
        _harden(v)
    for v in node.get("$defs", {}).values():
        _harden(v)
    if "items" in node and isinstance(node["items"], dict):
        _harden(node["items"])
```

Why this shape:

| Field          | Constraint                                | Reason                                        |
| -------------- | ----------------------------------------- | --------------------------------------------- |
| `invoice_id`   | non-empty, bounded length                 | Downstream key — nulls poison the pipeline.   |
| `vendor`       | non-empty                                 | Required by AP routing.                       |
| `date`         | `date`, not in future                     | Catches OCR and hallucinated dates.           |
| `line_items`   | `>=1` row                                 | Invoice with zero line items is malformed.    |
| `total`        | `>= 0`, two decimal places                | Negative totals mean the sign got flipped.    |
| `currency`     | closed enum                               | Prevents "US$", "usd", "US Dollar" drift.     |

---

## 2. Path A — Provider-native strict mode

### 2.1 OpenAI Structured Outputs

OpenAI's Structured Outputs enforces the schema at decode time when `strict: true`. The model cannot emit JSON
that violates the schema (modulo value-level checks like "date in the future").

```python
# openai_strict.py
import json
import logging
from openai import OpenAI

from schemas import ExtractedInvoice, invoice_json_schema

log = logging.getLogger(__name__)
client = OpenAI()

SYSTEM = (
    "You extract invoice fields from the user message. "
    "Return only values present in the source. If a field is missing, do not invent it."
)


def extract_openai_strict(text: str, *, correlation_id: str, model: str = "gpt-4o-mini") -> ExtractedInvoice:
    resp = client.responses.create(
        model=model,
        temperature=0,
        input=[
            {"role": "system", "content": SYSTEM},
            {"role": "user", "content": text},
        ],
        response_format={
            "type": "json_schema",
            "json_schema": {
                "name": "ExtractedInvoice",
                "schema": invoice_json_schema(),
                "strict": True,
            },
        },
        metadata={"correlation_id": correlation_id},
    )
    # Responses API: assistant content is a list; the strict JSON lives in output_text.
    raw = resp.output_text
    log.info("openai_strict_raw", extra={"correlation_id": correlation_id, "bytes": len(raw)})
    # Defense-in-depth: validate values that the schema cannot express (future dates etc).
    return ExtractedInvoice.model_validate_json(raw)
```

Notes:

- Use `gpt-4o-mini` first; promote to `gpt-4o` only if eval pass rate is below target.
- `strict: true` requires `additionalProperties: false` and every property listed in `required`. The `_harden`
  helper does this.
- Strict mode does not guarantee semantic correctness. The `not_in_future` validator still fires.

### 2.2 Anthropic tool use

Anthropic enforces the JSON contract by making the model call a tool whose `input_schema` is your schema and by
forcing `tool_choice` to that tool.

```python
# anthropic_tool.py
import json
import logging
from anthropic import Anthropic

from schemas import ExtractedInvoice, invoice_json_schema

log = logging.getLogger(__name__)
client = Anthropic()

TOOL_NAME = "emit_invoice"


def extract_anthropic_tool(text: str, *, correlation_id: str, model: str = "claude-haiku-4-5") -> ExtractedInvoice:
    msg = client.messages.create(
        model=model,
        temperature=0,
        max_tokens=2048,
        system=(
            "You extract invoice fields from the user message. "
            f"Call the {TOOL_NAME} tool exactly once with the extracted values."
        ),
        tools=[
            {
                "name": TOOL_NAME,
                "description": "Emit the extracted invoice. Call exactly once.",
                "input_schema": invoice_json_schema(),
            }
        ],
        tool_choice={"type": "tool", "name": TOOL_NAME},
        messages=[{"role": "user", "content": text}],
        metadata={"user_id": correlation_id},
    )
    tool_uses = [b for b in msg.content if b.type == "tool_use" and b.name == TOOL_NAME]
    if not tool_uses:
        raise RuntimeError("model did not call the tool")
    payload = tool_uses[0].input
    log.info("anthropic_tool_raw", extra={"correlation_id": correlation_id, "bytes": len(json.dumps(payload))})
    return ExtractedInvoice.model_validate(payload)
```

Notes:

- `tool_choice={"type": "tool", "name": ...}` forces the model to use your tool, equivalent to strict mode.
- The tool call payload is already parsed JSON, not a text blob.
- Promote `claude-haiku-4-5` to `claude-sonnet-4-5` only if the eval bar is not met.

---

## 3. Path B — Prompt-only JSON with validation + repair

Use this path when the model or provider does not support strict mode, when the schema is too dynamic for a fixed
JSON Schema, or when you have to run on an older model. The shape is: ask for JSON, validate, feed the validator
error back on failure, cap attempts.

```python
# openai_prompt_repair.py
import json
import logging
import uuid
from typing import Any

from openai import OpenAI
from pydantic import ValidationError

from schemas import ExtractedInvoice

log = logging.getLogger(__name__)
client = OpenAI()

MAX_REPAIR_ATTEMPTS = 2

SYSTEM = (
    "You extract invoice fields from the user message and return ONLY a single JSON object "
    "that matches this Pydantic schema:\n"
    f"{ExtractedInvoice.model_json_schema()}\n"
    "Do not wrap the JSON in markdown fences. Do not add commentary. "
    "If a field is missing from the source, do not invent it — return the object with best-effort values "
    "and we will reject it."
)


class RepairBudgetExhausted(Exception):
    def __init__(self, last_error: str, attempts: int) -> None:
        super().__init__(f"repair budget exhausted after {attempts} attempts: {last_error}")
        self.last_error = last_error
        self.attempts = attempts


def extract_with_repair(
    text: str,
    *,
    correlation_id: str,
    model: str = "gpt-4o-mini",
    max_attempts: int = MAX_REPAIR_ATTEMPTS,
) -> ExtractedInvoice:
    messages: list[dict[str, Any]] = [
        {"role": "system", "content": SYSTEM},
        {"role": "user", "content": text},
    ]
    last_error = ""
    for attempt in range(max_attempts + 1):  # 1 initial + N repairs
        resp = client.chat.completions.create(
            model=model,
            temperature=0,
            response_format={"type": "json_object"},  # loose JSON mode; no schema enforcement
            messages=messages,
            metadata={"correlation_id": correlation_id, "attempt": str(attempt)},
        )
        raw = resp.choices[0].message.content or ""
        log.info(
            "repair_attempt",
            extra={"correlation_id": correlation_id, "attempt": attempt, "bytes": len(raw)},
        )
        try:
            return ExtractedInvoice.model_validate_json(raw)
        except (ValidationError, ValueError) as e:
            last_error = _format_error(e)
            log.warning(
                "repair_validation_failed",
                extra={"correlation_id": correlation_id, "attempt": attempt, "error": last_error},
            )
            if attempt == max_attempts:
                break
            # Feed the actual validator output back so the model fixes the specific defect.
            messages.append({"role": "assistant", "content": raw})
            messages.append(
                {
                    "role": "user",
                    "content": (
                        "The JSON you returned failed validation with the following error(s). "
                        "Return a corrected JSON object only. Do not apologize or explain.\n\n"
                        f"{last_error}"
                    ),
                }
            )
    raise RepairBudgetExhausted(last_error, max_attempts)


def _format_error(e: Exception) -> str:
    if isinstance(e, ValidationError):
        # Pydantic's error list is already LLM-legible; keep it short.
        return json.dumps(e.errors(include_url=False, include_input=False))[:2000]
    return str(e)[:2000]
```

Key points:

- Use `response_format={"type": "json_object"}` for JSON-mode (guarantees syntactically valid JSON, not schema-conformant).
- Always append the model's bad output as `assistant` and then your validator error as `user`. The model repairs
  what it can see.
- `max_attempts = 2` means 1 initial call + up to 2 repair turns = 3 total model calls, worst case.

---

## 4. The repair loop algorithm

```
inputs:  text, correlation_id, max_attempts N (default 2)
state:   messages = [system, user(text)]
         last_error = ""

for attempt in 0..N:
    raw = call_model(messages, temperature=0)
    log(correlation_id, attempt, bytes=len(raw))
    try:
        return Schema.validate(raw)         # success -> return
    except ValidationError as e:
        last_error = format(e)
        log.warn(correlation_id, attempt, error=last_error)
        if attempt == N:
            break                           # budget exhausted
        messages += [assistant(raw), user(repair_prompt(last_error))]

raise RepairBudgetExhausted(last_error, N) # route to human review
```

Invariants of the loop:

| Invariant                                                         | Why                                                          |
| ----------------------------------------------------------------- | ------------------------------------------------------------ |
| Bounded by `N` (small, typically `2`)                             | Prevents runaway cost and latency.                           |
| Error from the validator is passed verbatim into the next turn   | The model repairs the specific defect, not a guess.          |
| `temperature = 0` for every attempt                               | Re-rolling at `temperature > 0` masks real schema failures.  |
| Each attempt logged with `correlation_id` and `attempt`           | Observability — compute repair rate per step.                |
| Failure is a typed exception, not a retry-forever                 | Downstream step can route to human review deterministically. |
| Validator does no network / no DB lookup                          | Validator must be pure; no hidden latency or flakiness.      |

---

## 5. Defense-in-depth validator

Strict mode and tool use guarantee shape. They do **not** guarantee value plausibility. Keep the validator on
every path:

| Hazard                                   | Schema alone | Validator (Pydantic field_validator)         |
| ---------------------------------------- | ------------ | -------------------------------------------- |
| Missing required field                   | catches      | catches                                      |
| Wrong type (string vs number)            | catches      | catches                                      |
| Empty string where non-empty required    | miss         | `min_length=1`                               |
| Negative total                           | miss (number is a number) | `condecimal(ge=0)`              |
| Date in the future                       | miss         | `@field_validator("date")`                   |
| Currency "US$" vs "USD"                  | partial      | `Literal[...]` enum                          |
| Line item amount that doesn't match qty*price | miss    | cross-field validator (optional)             |
| Duplicate `invoice_id` already processed | miss         | **not here** — that is an idempotency check downstream, not validation |

Validator must be pure. Idempotency, deduplication, and business-rule checks (e.g., "total is within 1% of
`sum(line_items.amount)`") belong on the step *after* validation, where you own the DB and the retry policy.

---

## 6. Evaluation and SLOs

### 6.1 Golden corpus

Build a small, versioned corpus of real invoices (redacted) with human-labelled JSON. Minimum 25 examples per
template family you support. Each example is `(input_text, expected_ExtractedInvoice)`.

### 6.2 Metrics

| Metric               | Definition                                                                       | Target (set from your traffic baseline) |
| -------------------- | -------------------------------------------------------------------------------- | ------------- |
| Exact pass rate      | `% of golden where output == expected`                                           | set from your eval |
| Field-level F1       | per-field precision/recall across golden corpus                                   | set from your eval |
| Repair rate          | `% of prod calls where attempt >= 1 succeeded (needed at least one repair)`      | alert if > 10% |
| Fail-closed rate     | `% of prod calls that exhausted the repair budget`                               | alert if > 1% |
| p50 / p95 latency    | End-to-end including repairs                                                     | set by SLO    |

Rules of thumb:

- If **repair rate > 10%** on prod traffic, the step is broken — either the prompt is off, the model tier is too
  low, or the schema is too tight for the inputs you see. Fix the step, don't raise `N`.
- If **fail-closed rate > 1%**, inspect the exhausted cases: usually one upstream source (a new vendor template)
  is responsible.
- Latency budget: strict mode is one call; the prompt+repair path is `1 + repair_rate * (avg_repairs)`. Budget for
  the worst case.

### 6.3 Model-tier choice within an approved list

Start on the cheapest approved tier (`gpt-4o-mini`, `claude-haiku-4-5`). Promote only when the eval pass rate on
golden is below target. Record the choice and the eval numbers in the step's design doc.

---

## Implementation — putting it together as a workflow step

```python
# step_extract_invoice.py
import logging
import uuid

from openai_strict import extract_openai_strict
from openai_prompt_repair import extract_with_repair, RepairBudgetExhausted
from schemas import ExtractedInvoice

log = logging.getLogger(__name__)

USE_STRICT = True  # feature flag per environment


def extract_invoice_step(text: str) -> dict:
    correlation_id = str(uuid.uuid4())
    try:
        if USE_STRICT:
            invoice = extract_openai_strict(text, correlation_id=correlation_id)
        else:
            invoice = extract_with_repair(text, correlation_id=correlation_id)
    except RepairBudgetExhausted as e:
        log.error(
            "extract_invoice_fail_closed",
            extra={"correlation_id": correlation_id, "error": e.last_error, "attempts": e.attempts},
        )
        return {"status": "human_review", "correlation_id": correlation_id, "reason": e.last_error}

    log.info("extract_invoice_ok", extra={"correlation_id": correlation_id})
    return {"status": "ok", "correlation_id": correlation_id, "invoice": invoice.model_dump(mode="json")}
```

The step returns a tagged union. The downstream workflow routes `human_review` to a queue; it never guesses.

---

## Validation

Checklist you can run against the solution:

- [ ] A single Pydantic model (`ExtractedInvoice`) drives the OpenAI JSON Schema, the Anthropic tool
      `input_schema`, and the runtime validator.
- [ ] OpenAI call sets `response_format` with `type: "json_schema"` and `strict: true`, plus `temperature=0`.
- [ ] Anthropic call declares a tool with `input_schema` and forces `tool_choice={"type":"tool","name": ...}`,
      with `temperature=0`.
- [ ] Validator runs on every path, including strict mode (defense-in-depth).
- [ ] Prompt+repair path is bounded by a configurable `N` (default `2`), not a `while True`.
- [ ] Repair turn includes the validator's error text verbatim, and the model's previous raw output.
- [ ] Failure to validate after `N` repairs raises `RepairBudgetExhausted` (typed), and the step returns a
      `human_review` tag rather than retrying forever or returning garbage.
- [ ] Every attempt is logged with a `correlation_id` and the attempt number.
- [ ] Validator does no I/O (no DB, no HTTP).
- [ ] A golden corpus and a repair-rate SLO are defined in the step's design doc.

---

## Rubric

| Criterion                                                                    | Weight |
| ---------------------------------------------------------------------------- | ------ |
| Correct use of OpenAI Structured Outputs (`strict: true`, hardened schema)   | 20%    |
| Correct use of Anthropic tool use with forced `tool_choice`                  | 15%    |
| Pydantic model doubles as schema source and runtime validator                | 10%    |
| Repair loop is bounded, feeds the validator error back, logs each attempt    | 20%    |
| Fail-closed path to human review when budget is exhausted                    | 10%    |
| Invariants: `temperature=0`, pure validator, correlation id on every log line | 10%    |
| Defense-in-depth validation even under strict mode                            | 10%    |
| Eval harness with golden corpus and repair-rate SLO                           | 5%     |

---

## Common mistakes

1. **Unbounded repair loop.** `while not valid: retry()` bankrupts the step on a single pathological input and
   hides a real regression. Always cap at a small `N`.
2. **Forgetting `temperature=0` for extraction.** Non-zero temperature turns "the model hallucinated a date" into
   a flaky test. Extraction is deterministic by contract.
3. **Repairing without including the validator error.** The model has no way to know what was wrong; it rerolls
   randomly. Always send the Pydantic/jsonschema error back in the follow-up turn.
4. **Treating strict mode as a free pass to skip validation.** Strict mode enforces shape, not semantics. A total
   of `-42.00` is still shape-valid. Keep the validator.
5. **Mixing retry with repair.** Retry handles transient errors (HTTP 500, timeouts); repair handles schema
   defects. They are separate budgets with separate backoff.
6. **`additionalProperties` left unset.** OpenAI strict mode requires `additionalProperties: false` and every
   property in `required`. Without `_harden`, the API rejects your schema.
7. **Validator doing network I/O** (e.g., looking up the vendor in a DB). That is a business rule, not
   validation, and it introduces hidden latency, retries, and flakiness in a path that must be pure.
8. **No correlation id.** When repair rate drifts upward you cannot tell which inputs caused it. Thread a
   `correlation_id` through every log line and every provider `metadata` field.

---

## References

Official docs only. Do not use blog posts as the primary source.

- OpenAI — Structured Outputs:
  https://platform.openai.com/docs/guides/structured-outputs
- OpenAI — Responses API reference:
  https://platform.openai.com/docs/api-reference/responses
- Anthropic — Tool use overview:
  https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/overview
- Anthropic — Forcing tool use (`tool_choice`):
  https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/implement-tool-use
- Pydantic — Models and validators:
  https://docs.pydantic.dev/latest/concepts/models/
- Pydantic — JSON Schema generation:
  https://docs.pydantic.dev/latest/concepts/json_schema/
- Python `jsonschema` library:
  https://python-jsonschema.readthedocs.io/en/stable/
- OWASP Top 10 for LLM Applications:
  https://owasp.org/www-project-top-10-for-large-language-model-applications/
