# Exercise 02 — Function Calling Pattern With Schema Contract (Solution)

> Function calling turns a free-form LLM step into a typed dispatch: the model picks a tool,
> produces arguments that match a JSON Schema, and your workflow executes the deterministic
> sub-action. This solution builds that primitive against both OpenAI and Anthropic, wraps it
> in validation and versioning, and gives you a CI harness you can actually run.

## Overview

As an AI Workflow Specialist, most "AI-powered automation" steps boil down to: "look at this input,
decide which deterministic action to take next, and produce the exact arguments for that action."
Free-form text generation is the wrong primitive for that — you get drift, unparseable output, and
no contract to test against. **Function calling / tool use is the right primitive**: the model is
constrained to emit a structured call that matches a JSON Schema you own, which you then validate
and dispatch to real system actions (CRM create, queue assign, PagerDuty escalate, etc.).

This deliverable is a provider-neutral function-calling pattern for a triage workflow step. It
contains:

- A shared tool contract (JSON Schema) used by OpenAI and Anthropic
- A dispatch loop that handles `tool_use` / `tool_calls` blocks and returns `tool_result`
- Strict arg validation before any tool executes
- A versioning rule set so the contract is forward-compatible
- Golden-input fixtures for CI
- Parallel tool-call handling and security notes tied to OWASP LLM Top 10

Scope note: this is the workflow-step contract and dispatcher. Policy on *which* tools are allowed,
custom inference infra, and model governance live upstream with the platform/security team.

## 1. The worked example

Workflow step: an inbound customer message arrives. The model must decide exactly one of:

| Tool                 | When to call it                                             | Downstream effect                 |
|----------------------|-------------------------------------------------------------|-----------------------------------|
| `create_crm_lead`    | Message is a new sales inquiry with contact info            | POST to CRM, returns `lead_id`    |
| `assign_to_queue`    | Message is a support request matching a known queue         | Routes ticket to a support queue  |
| `escalate_to_human`  | Message is ambiguous, abusive, legal, or outside policy     | Pages on-call reviewer            |

The model must pick one tool and produce arguments that validate against the schema. The workflow
executes the tool, feeds the result back, and may ask the model for a short confirmation message.

## 2. The tool contract (shared schema)

Keep the schema in a versioned file so diffs are reviewable. Fields and semantics are **identical**
across providers — only the wrapper shape differs.

`tools/v1/triage_tools.py`

```python
"""Triage tools contract, version 1.0.

Versioning rules (see section 6):
- Additive-only within v1.x (new optional fields are fine).
- Breaking change -> new tool name with _v2 suffix, kept side by side until deprecation.
"""

TOOL_CONTRACT_VERSION = "1.0.0"

CREATE_CRM_LEAD = {
    "name": "create_crm_lead",
    "description": (
        "Create a new CRM lead when the inbound message is a sales inquiry from a prospect "
        "who has provided at least an email or phone number. Do NOT call for existing-customer "
        "support requests."
    ),
    "parameters": {
        "type": "object",
        "additionalProperties": False,
        "required": ["full_name", "contact", "interest_summary"],
        "properties": {
            "full_name": {"type": "string", "minLength": 1, "maxLength": 200},
            "contact": {
                "type": "object",
                "additionalProperties": False,
                "required": [],
                "properties": {
                    "email": {"type": "string", "format": "email"},
                    "phone": {"type": "string", "pattern": r"^\+?[0-9\-\s().]{7,20}$"},
                },
                "minProperties": 1,
            },
            "interest_summary": {"type": "string", "minLength": 3, "maxLength": 500},
            "source_hint": {
                "type": "string",
                "enum": ["web_form", "email", "chat", "other"],
            },
        },
    },
}

ASSIGN_TO_QUEUE = {
    "name": "assign_to_queue",
    "description": (
        "Route a support request to a known queue. Only use queue_ids from the provided list in "
        "the system prompt. If the correct queue is unclear, prefer escalate_to_human."
    ),
    "parameters": {
        "type": "object",
        "additionalProperties": False,
        "required": ["queue_id", "priority", "reason"],
        "properties": {
            "queue_id": {
                "type": "string",
                "enum": ["billing", "tech_support", "account", "shipping"],
            },
            "priority": {"type": "string", "enum": ["low", "normal", "high"]},
            "reason": {"type": "string", "minLength": 3, "maxLength": 300},
        },
    },
}

ESCALATE_TO_HUMAN = {
    "name": "escalate_to_human",
    "description": (
        "Escalate to a human reviewer. Use for ambiguous, abusive, legal, compliance, or "
        "out-of-policy content, or when confidence is low."
    ),
    "parameters": {
        "type": "object",
        "additionalProperties": False,
        "required": ["severity", "reason"],
        "properties": {
            "severity": {"type": "string", "enum": ["low", "medium", "high", "critical"]},
            "reason": {"type": "string", "minLength": 3, "maxLength": 500},
            "tags": {
                "type": "array",
                "items": {"type": "string", "enum": ["legal", "abuse", "ambiguous", "pii", "other"]},
                "maxItems": 5,
                "uniqueItems": True,
            },
        },
    },
}

TOOLS = [CREATE_CRM_LEAD, ASSIGN_TO_QUEUE, ESCALATE_TO_HUMAN]
TOOLS_BY_NAME = {t["name"]: t for t in TOOLS}
```

Design notes:

- `additionalProperties: False` blocks the model from inventing fields.
- `enum` is cheap guardrail — use it for every short-list choice.
- Descriptions are prompt surface. Treat them as part of the contract, not throwaway comments.
- Keep the schemas identical across providers so test fixtures work for both.

## 3. OpenAI implementation (Responses API)

OpenAI wraps each tool entry in `{"type": "function", "function": {...}}` on Chat Completions, or
`{"type": "function", "name": ..., "parameters": ..., "description": ...}` on the Responses API.
The example below targets the Responses API.

```python
# openai_dispatcher.py
from openai import OpenAI
from tools.v1.triage_tools import TOOLS, TOOLS_BY_NAME

client = OpenAI()

def to_openai_tools(tools):
    return [
        {
            "type": "function",
            "name": t["name"],
            "description": t["description"],
            "parameters": t["parameters"],
        }
        for t in tools
    ]

SYSTEM = (
    "You are a message triage assistant. Read the inbound message and call exactly one tool. "
    "Allowed queue_ids: billing, tech_support, account, shipping. If unsure, escalate."
)

def openai_triage(message: str):
    resp = client.responses.create(
        model="gpt-4o-mini",
        input=[
            {"role": "system", "content": SYSTEM},
            {"role": "user", "content": message},
        ],
        tools=to_openai_tools(TOOLS),
        # tool_choice options:
        #   "auto"     -> model may answer in text OR call a tool (default)
        #   "required" -> model MUST call some tool (use this for strict dispatch steps)
        #   {"type": "function", "name": "..."} -> force a specific tool (rare; usually a smell)
        tool_choice="required",
        parallel_tool_calls=False,  # set True to allow multi-call responses (see section 8)
    )
    return resp
```

`tool_choice` policy for workflow steps:

| Setting           | Use when                                                                 |
|-------------------|--------------------------------------------------------------------------|
| `"auto"`          | The step may legitimately end with a plain-text answer                   |
| `"required"`      | The step is a pure dispatch — one of N tools must be chosen              |
| named function    | You already decided which tool; you only want the model to fill args     |

## 4. Anthropic implementation (Messages API)

Anthropic takes tools as `{"name": ..., "description": ..., "input_schema": ...}` on
`messages.create`. The response contains `content` blocks; look for `type == "tool_use"`.

```python
# anthropic_dispatcher.py
import anthropic
from tools.v1.triage_tools import TOOLS

client = anthropic.Anthropic()

def to_anthropic_tools(tools):
    return [
        {
            "name": t["name"],
            "description": t["description"],
            "input_schema": t["parameters"],
        }
        for t in tools
    ]

SYSTEM = (
    "You are a message triage assistant. Read the inbound message and call exactly one tool. "
    "Allowed queue_ids: billing, tech_support, account, shipping. If unsure, escalate."
)

def anthropic_triage(message: str):
    resp = client.messages.create(
        model="claude-haiku-4-5",
        max_tokens=512,
        system=SYSTEM,
        tools=to_anthropic_tools(TOOLS),
        # tool_choice options:
        #   {"type": "auto"}                     -> model may answer in text or call a tool
        #   {"type": "any"}                      -> MUST call some tool (equivalent to "required")
        #   {"type": "tool", "name": "..."}      -> force a specific tool
        tool_choice={"type": "any"},
        messages=[{"role": "user", "content": message}],
    )
    return resp
```

Note: Anthropic's `tool_choice={"type": "any"}` ~= OpenAI's `tool_choice="required"`. Parallel calls
are controlled by `disable_parallel_tool_use` (default False → parallel allowed).

## 5. The tool-call loop

Both providers converge on the same loop: `call -> receive tool_use -> execute -> return tool_result
-> call again`. Treat it as a bounded state machine with a max turn count.

```python
# loop.py
import json
from jsonschema import Draft202012Validator, ValidationError
from tools.v1.triage_tools import TOOLS_BY_NAME

MAX_TURNS = 4

# Concrete action implementations. These are what the workflow actually "does".
def do_create_crm_lead(args):  return {"status": "ok", "lead_id": "lead_123"}
def do_assign_to_queue(args):  return {"status": "ok", "ticket_id": "tkt_456"}
def do_escalate_to_human(args): return {"status": "ok", "incident_id": "inc_789"}

HANDLERS = {
    "create_crm_lead": do_create_crm_lead,
    "assign_to_queue": do_assign_to_queue,
    "escalate_to_human": do_escalate_to_human,
}

# Pre-compile validators once.
VALIDATORS = {
    name: Draft202012Validator(spec["parameters"])
    for name, spec in TOOLS_BY_NAME.items()
}

def validate_args(tool_name: str, args: dict) -> None:
    if tool_name not in VALIDATORS:
        raise ValueError(f"unknown tool: {tool_name}")
    VALIDATORS[tool_name].validate(args)  # raises ValidationError on failure

def dispatch(tool_name: str, raw_args) -> dict:
    # Providers sometimes hand you a JSON string; normalize.
    args = json.loads(raw_args) if isinstance(raw_args, str) else raw_args
    validate_args(tool_name, args)        # fail closed BEFORE side effects
    return HANDLERS[tool_name](args)
```

Anthropic loop body:

```python
def run_anthropic_loop(client, message):
    convo = [{"role": "user", "content": message}]
    for _ in range(MAX_TURNS):
        resp = client.messages.create(
            model="claude-haiku-4-5",
            max_tokens=512,
            system=SYSTEM,
            tools=to_anthropic_tools(TOOLS),
            tool_choice={"type": "auto"},
            messages=convo,
        )
        convo.append({"role": "assistant", "content": resp.content})
        if resp.stop_reason != "tool_use":
            return resp  # terminal text answer

        tool_results = []
        for block in resp.content:
            if block.type != "tool_use":
                continue
            try:
                result = dispatch(block.name, block.input)
                tool_results.append({
                    "type": "tool_result",
                    "tool_use_id": block.id,
                    "content": json.dumps(result),
                })
            except (ValidationError, ValueError) as e:
                tool_results.append({
                    "type": "tool_result",
                    "tool_use_id": block.id,
                    "is_error": True,
                    "content": f"validation_error: {e.message if hasattr(e,'message') else e}",
                })
        convo.append({"role": "user", "content": tool_results})
    raise RuntimeError("tool loop exceeded MAX_TURNS")
```

OpenAI Responses loop body (shape differs; concepts identical):

```python
def run_openai_loop(client, message):
    input_items = [
        {"role": "system", "content": SYSTEM},
        {"role": "user", "content": message},
    ]
    for _ in range(MAX_TURNS):
        resp = client.responses.create(
            model="gpt-4o-mini",
            input=input_items,
            tools=to_openai_tools(TOOLS),
            tool_choice="auto",
            parallel_tool_calls=True,
        )
        # Carry the assistant's output items forward.
        input_items += resp.output

        tool_calls = [o for o in resp.output if getattr(o, "type", None) == "function_call"]
        if not tool_calls:
            return resp  # terminal text answer

        for call in tool_calls:
            try:
                result = dispatch(call.name, call.arguments)
                output = json.dumps(result)
            except (ValidationError, ValueError) as e:
                output = json.dumps({"error": "validation_error", "detail": str(e)})
            input_items.append({
                "type": "function_call_output",
                "call_id": call.call_id,
                "output": output,
            })
    raise RuntimeError("tool loop exceeded MAX_TURNS")
```

Loop invariants to enforce:

- Bounded turn count. Never `while True`.
- Validate args before calling `HANDLERS[...]`. No exceptions.
- On validation failure, return an error `tool_result` so the model can retry, but cap retries.
- Log every tool call (name, args hash, duration, outcome) for observability.

## 6. Versioning and contract stability

The tool contract is an API. Treat changes like you would an internal HTTP API.

| Change type                                        | Allowed in v1.x? | How to ship                                   |
|----------------------------------------------------|------------------|-----------------------------------------------|
| Add a new optional field                           | Yes              | Bump minor (`1.1.0`), update fixtures         |
| Add a new enum value                               | Yes, with care   | Bump minor; audit callers that switch on it   |
| Tighten validation (e.g., shorter maxLength)       | No               | New tool `foo_v2`, deprecate `foo`            |
| Remove a field                                     | No               | New tool `foo_v2`                             |
| Rename a field                                     | No               | New tool `foo_v2`                             |
| Change a field's type                              | No               | New tool `foo_v2`                             |
| Change tool semantics (what it does when called)   | No               | New tool `foo_v2`                             |

Rules:

1. Schemas live under `tools/v<MAJOR>/<name>.py`. Workflow code imports from that path.
2. Each schema module exports `TOOL_CONTRACT_VERSION` (semver string).
3. Breaking change -> new tool name with `_v2` (not a new package version only), kept side by side
   until all consumers migrate.
4. Deprecations are announced in-description (`"[DEPRECATED - use foo_v2]"`) and in an
   `OWNERS.md`/`CHANGELOG.md` next to the schema.
5. CI pins the contract hash. A diff to any schema file requires a bump + fixture update in the
   same PR.

Hash pin (drop in CI):

```python
# tests/test_contract_hash.py
import hashlib, json
from tools.v1.triage_tools import TOOLS, TOOL_CONTRACT_VERSION

EXPECTED_SHA = "REPLACE_WITH_REAL_SHA_AFTER_FIRST_RUN"

def test_contract_hash_pinned():
    blob = json.dumps(TOOLS, sort_keys=True).encode()
    sha = hashlib.sha256(blob).hexdigest()
    assert sha == EXPECTED_SHA, (
        f"Tool contract changed. Version is {TOOL_CONTRACT_VERSION}. "
        f"If this change is intentional, bump the version, update fixtures, and update EXPECTED_SHA."
    )
```

## 7. Test fixtures (golden inputs)

The point of the schema contract is that you can test the step without re-prompting the universe.
Two kinds of tests:

- **Routing tests**: given input X, the model should pick tool Y. Allow some flexibility (the args
  text will vary); assert on tool name + shape.
- **Schema tests**: given a known model output, the validator should accept/reject it. These are
  pure unit tests with no API calls.

`tests/fixtures/triage_cases.json`

```json
[
  {
    "id": "lead_basic",
    "message": "Hi, I'm Dana Lee (dana@example.com). Interested in your Enterprise plan for 50 seats.",
    "expected_tool": "create_crm_lead",
    "must_have_fields": ["full_name", "contact", "interest_summary"]
  },
  {
    "id": "support_billing",
    "message": "I was double-charged on invoice 88213 last week. Please fix.",
    "expected_tool": "assign_to_queue",
    "expected_subset": {"queue_id": "billing"}
  },
  {
    "id": "escalate_legal",
    "message": "My lawyer will be in touch about your data breach yesterday.",
    "expected_tool": "escalate_to_human",
    "must_have_fields": ["severity", "reason"]
  },
  {
    "id": "ambiguous",
    "message": "hello?",
    "expected_tool": "escalate_to_human"
  }
]
```

`tests/test_routing.py`

```python
import json, pathlib, pytest
from anthropic_dispatcher import anthropic_triage  # swap for openai_triage in a parametrize

CASES = json.loads(pathlib.Path("tests/fixtures/triage_cases.json").read_text())

@pytest.mark.parametrize("case", CASES, ids=lambda c: c["id"])
def test_routing(case):
    resp = anthropic_triage(case["message"])
    tool_blocks = [b for b in resp.content if b.type == "tool_use"]
    assert len(tool_blocks) >= 1, "model did not call a tool"
    chosen = tool_blocks[0]
    assert chosen.name == case["expected_tool"], f"got {chosen.name}"
    for field in case.get("must_have_fields", []):
        assert field in chosen.input
    for k, v in case.get("expected_subset", {}).items():
        assert chosen.input.get(k) == v
```

`tests/test_validator.py` (pure, no network):

```python
import pytest
from jsonschema import ValidationError
from loop import validate_args

def test_accepts_valid_lead():
    validate_args("create_crm_lead", {
        "full_name": "Dana Lee",
        "contact": {"email": "dana@example.com"},
        "interest_summary": "Enterprise plan, 50 seats",
    })

def test_rejects_unknown_queue():
    with pytest.raises(ValidationError):
        validate_args("assign_to_queue", {
            "queue_id": "sales",   # not in enum
            "priority": "normal",
            "reason": "x",
        })

def test_rejects_extra_fields():
    with pytest.raises(ValidationError):
        validate_args("escalate_to_human", {
            "severity": "high", "reason": "legal threat",
            "extra": "model made this up",
        })
```

Running the routing tests costs real API calls — gate them behind a `-m live` marker and run on a
schedule or on PRs that touch the contract.

## 8. Parallel tool calls

Both providers can emit multiple tool calls in a single response.

- OpenAI: enabled by default; disable with `parallel_tool_calls=False`.
- Anthropic: enabled by default; disable with `disable_parallel_tool_use=True` inside `tool_choice`.

For a strict "pick one" dispatch step, disable parallelism. For legitimately fan-out steps (e.g.,
"look up this customer AND fetch their recent tickets"), keep it on and handle the list:

```python
# Anthropic: iterate all tool_use blocks, execute (serially or via thread pool), return ALL
# tool_result blocks in a SINGLE user message, preserving tool_use_id correspondence.
results = []
for block in resp.content:
    if block.type == "tool_use":
        results.append({
            "type": "tool_result",
            "tool_use_id": block.id,
            "content": json.dumps(dispatch(block.name, block.input)),
        })
convo.append({"role": "user", "content": results})
```

Rules:

- Always return a `tool_result` for every `tool_use` in the same assistant turn. Missing one causes
  an API error on the next call.
- If two tool calls are mutually exclusive by business rule (e.g., create_lead + escalate), reject
  the batch at the dispatcher level.
- Enforce a per-turn call limit — a runaway fan-out is a cost incident.

## 9. Security

Function calling broadens the LLM's blast radius: a successful prompt injection can now trigger
real side effects. Defenses:

- **Validate before executing.** The `validate_args` call in `dispatch` is non-negotiable.
  Treat the model's output as untrusted input (OWASP LLM02 — Insecure Output Handling).
- **Least-privilege tools.** Each tool should map to the narrowest possible action. `run_sql` is a
  smell; `lookup_customer_by_id(id)` is a tool.
- **No bare passthrough.** Don't let the model select which backend endpoint to hit by field. Map
  enums to known endpoints server-side.
- **Human-in-the-loop for high-impact.** Destructive or expensive actions (refunds, DELETEs,
  emails to customers) should produce a *draft* via a tool call that a human approves — not a live
  side effect. OWASP LLM08 (Excessive Agency) is the directly relevant risk.
- **Rate-limit per workflow run.** Cap total tool calls per run; alert on anomalies.
- **Log the full loop.** Input message, chosen tool, raw args, validation result, outcome. You
  cannot incident-respond without this.
- **Scrub PII before logging** if the message carries it.
- **Pin tool contract hash in CI** (section 6) so a prompt-injected contract change can't sneak in.

## Validation

- [ ] `tools/v1/triage_tools.py` exists and exports `TOOLS`, `TOOL_CONTRACT_VERSION`.
- [ ] All three tools have `additionalProperties: False` and `required` lists.
- [ ] OpenAI dispatcher uses `tool_choice="required"` for the strict triage step.
- [ ] Anthropic dispatcher uses `tool_choice={"type": "any"}` for the strict triage step.
- [ ] `dispatch` validates args via `jsonschema` BEFORE calling the handler.
- [ ] Tool loop is bounded by `MAX_TURNS`.
- [ ] Every `tool_use` in a turn is answered with a `tool_result` in the next turn.
- [ ] Validation failures are returned to the model as error tool_results, not raw exceptions.
- [ ] Contract-hash pin test exists and passes.
- [ ] Golden fixture file has at least one case per tool + one "ambiguous -> escalate" case.
- [ ] Parallel-call behavior is explicitly set (on or off) per dispatcher.
- [ ] Logs include tool name, arg hash, validation result, latency, outcome.
- [ ] Destructive tools (if any) are drafts awaiting human approval, not live side effects.

## Rubric

| Area                          | Weight | Criteria                                                                 |
|-------------------------------|--------|--------------------------------------------------------------------------|
| Tool contract design          | 20%    | Strict schemas, enums, additionalProperties:False, clear descriptions    |
| Provider parity               | 15%    | Same contract powers both OpenAI and Anthropic without divergence        |
| Tool-call loop correctness    | 20%    | Bounded, every tool_use gets a tool_result, errors surfaced to the model |
| Validation                    | 10%    | jsonschema runs before handler; invalid args never execute               |
| Versioning                    | 10%    | Semver file, v2-suffix rule for breaking changes, hash pin in CI         |
| Test fixtures                 | 10%    | Golden routing cases + offline validator unit tests                      |
| Parallel call handling        | 5%     | Explicit setting + correct multi-result response shape                   |
| Security                      | 10%    | Least privilege, human-in-the-loop on destructive, logging, OWASP refs   |

## Common mistakes

1. **No `additionalProperties: False`.** Model invents fields; downstream handler silently drops
   them; behavior drifts.
2. **Trusting raw `arguments` strings.** Parsing JSON and calling the handler without schema
   validation. One malformed response and you're in prod with a type error (or worse, a succeeded
   write with wrong data).
3. **Unbounded tool loop.** `while True` on `stop_reason == "tool_use"`. A single model loop costs
   real money and can hang the workflow.
4. **Forgetting a `tool_result`.** Returning `tool_result` for only some of the parallel
   `tool_use` blocks. Both providers reject the next request.
5. **Breaking contract in place.** Renaming a field in v1 instead of shipping `tool_v2`. Every
   downstream consumer breaks on the next model call.
6. **Over-powered tools.** Exposing `run_sql` or `send_email_to_any_address` as a tool. Treat
   tools as scoped RPCs, not shell access.
7. **Using `tool_choice=auto` on a pure dispatch step.** Model occasionally answers in prose
   instead of calling a tool. Use `required` / `any`.
8. **Logging raw PII from tool args.** Customer emails, phone numbers in plaintext logs. Hash or
   redact before persisting.

## References

- OpenAI — Function Calling guide: <https://platform.openai.com/docs/guides/function-calling>
- Anthropic — Tool Use overview: <https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/overview>
- OWASP Top 10 for LLM Applications: <https://owasp.org/www-project-top-10-for-large-language-model-applications/>
  - LLM02 Insecure Output Handling
  - LLM08 Excessive Agency
- JSON Schema specification: <https://json-schema.org/>
- `jsonschema` Python package: <https://python-jsonschema.readthedocs.io/>
