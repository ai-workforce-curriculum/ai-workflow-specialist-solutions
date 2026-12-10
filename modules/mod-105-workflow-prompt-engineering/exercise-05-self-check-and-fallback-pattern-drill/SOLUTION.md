# Exercise 05 — Self-Check and Fallback Pattern Drill (Solution)

> Reference solution for the AI Workflow Specialist's "self-check and fallback" drill (mod-105). A workflow step must produce an output **and** a signal of whether it believes its own output so a downstream router can branch. This solution gives three self-check patterns, one worked task done three ways, a fallback policy table, and the governance tie-in that says *irreversible actions never promote on model-reported confidence alone*.

## 1. Solution overview

A production workflow step has two jobs:

1. Return the structured output the next step expects.
2. Return a *credibility signal* — a confidence number, a critique, a verifier verdict, or a validator flag — that lets the orchestrator decide whether to pass, retry, degrade, escalate, or fail-closed.

Model-reported confidence on its own is known to be weakly calibrated, so it is used only as a first-pass triage signal; the trustworthy signals are deterministic validators (schema, regex, business rule, cross-field math) and, for anything irreversible, an independent verifier step or a human gate. This maps directly to NIST AI RMF `MEASURE-2.9` (model performance and reliability) and `MANAGE-2.3` (human review of consequential decisions), and to the mod-101 Gate 7 deferral rule: *irreversible action without a human gate stops the build and routes to Governance*.

The deliverable is: (a) a three-pattern comparison table, (b) one task — invoice line-item extraction — implemented three ways with real prompt text, a copy-paste JSON schema, and example outputs, (c) a fallback policy table keyed to precise triggers, and (d) a rubric.

## 2. Worked answer and implementation

### 2.1 Three self-check patterns — comparison

| Pattern | When to use | Cost (vs baseline call) | Strength | Weakness |
|---|---|---|---|---|
| **(a) In-prompt self-critique** — same call returns `answer`, `self_critique`, `confidence` | Reversible steps, short chains, triage of obvious "I am guessing" cases | ~1.1–1.3x output tokens, 0 extra calls | Cheap, fast, catches obviously-unsure cases, no extra orchestration | Known to be poorly calibrated; a confident-wrong answer stays confidently wrong; same-model same-context blind spots |
| **(b) Separate verifier step** — a second prompt (often a cheaper/different-tier model) consumes `(input, answer)` and emits `verdict ∈ {pass, fail, unsure}` + `confidence` + `reason` | Consequential steps, tasks with a clear check (does the answer actually satisfy the input?), where the verifier can use a different model or tier | +1 call, ~0.3–0.6x input tokens of the primary step for the verifier prompt | Independent second opinion; can use smaller/cheaper model; easy to A/B swap; catches primary-model blind spots | Adds latency and a second failure mode; still probabilistic; verifier can share biases with primary if same model family |
| **(c) Deterministic validators** — schema parse, regex, business rule, cross-field math, lookups | **Always**, as the outermost gate; required for any step with a machine-checkable invariant | ~0 model cost, microseconds | Deterministic, auditable, zero hallucination risk, cheapest signal | Only catches what you wrote a rule for; does not catch semantic errors that happen to parse |

Default stack: **(c) always, (a) by default, (b) added for consequential or irreversible steps.** Never rely on (a) alone for anything you cannot undo.

### 2.2 Worked task — invoice line-item extraction

**Task.** Given the plain-text body of a supplier email that contains an invoice, extract the line items and compute the invoice total. Emit a structured output plus a credibility signal.

**Shared JSON output schema (used by all three patterns):**

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "InvoiceExtractionStepOutput",
  "type": "object",
  "required": ["answer", "confidence", "self_critique"],
  "additionalProperties": false,
  "properties": {
    "answer": {
      "type": "object",
      "required": ["invoice_id", "currency", "line_items", "subtotal", "tax", "total"],
      "additionalProperties": false,
      "properties": {
        "invoice_id": { "type": "string", "minLength": 1 },
        "currency": { "type": "string", "pattern": "^[A-Z]{3}$" },
        "line_items": {
          "type": "array",
          "minItems": 1,
          "items": {
            "type": "object",
            "required": ["sku", "description", "quantity", "unit_price", "line_total"],
            "additionalProperties": false,
            "properties": {
              "sku": { "type": "string", "minLength": 1 },
              "description": { "type": "string", "minLength": 1 },
              "quantity": { "type": "number", "exclusiveMinimum": 0 },
              "unit_price": { "type": "number", "minimum": 0 },
              "line_total": { "type": "number", "minimum": 0 }
            }
          }
        },
        "subtotal": { "type": "number", "minimum": 0 },
        "tax": { "type": "number", "minimum": 0 },
        "total": { "type": "number", "minimum": 0 }
      }
    },
    "confidence": { "type": "number", "minimum": 0, "maximum": 1 },
    "self_critique": { "type": "string", "maxLength": 500 },
    "verifier_verdict": {
      "type": "string",
      "enum": ["pass", "fail", "unsure"]
    },
    "verifier_confidence": { "type": "number", "minimum": 0, "maximum": 1 },
    "verifier_reason": { "type": "string", "maxLength": 500 },
    "validator_flags": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["code", "severity", "message"],
        "additionalProperties": false,
        "properties": {
          "code": { "type": "string" },
          "severity": { "type": "string", "enum": ["info", "warn", "error"] },
          "message": { "type": "string" }
        }
      }
    }
  }
}
```

Fields `verifier_verdict`, `verifier_confidence`, `verifier_reason` are filled only by pattern (b). `validator_flags` is filled only by pattern (c). `answer`, `confidence`, `self_critique` are filled by every pattern (self-critique is `""` for the pure-validator variant).

---

#### Pattern (a) — In-prompt self-critique

**Prompt (system):**

```text
Role: You are an invoice extraction step inside a procure-to-pay workflow.
Task: Extract line items from the supplier email body in <input> and compute
      subtotal, tax, and total. Return ONLY JSON matching the provided schema.
Context: Upstream filter has already confirmed this email contains exactly one
         invoice. Currency codes follow ISO-4217 (e.g., USD, EUR). Quantity may
         be fractional (e.g., 2.5 hours). If a value is missing from the email,
         do NOT invent it: lower your confidence and explain in self_critique.
Constraints:
 - Do not output prose outside the JSON.
 - line_total MUST equal round(quantity * unit_price, 2) for every row.
 - subtotal MUST equal the sum of line_total values.
 - total MUST equal round(subtotal + tax, 2).
 - If any of the above cannot be satisfied from the email text, still produce
   your best answer, then set confidence below 0.6 and state why in
   self_critique.
Format: JSON conforming to InvoiceExtractionStepOutput. Fill answer,
        confidence (0–1), self_critique. Leave verifier_* and validator_flags
        unset.
Self-check: After drafting answer, re-read the email once and ask:
 (1) is every line item actually present in the source text?
 (2) does my arithmetic hold?
 (3) are any fields guessed?
 Then set confidence accordingly. A score of 1.0 means "I can quote the source
 text for every field and the math holds". Anything else is less than 1.0.
```

**Example output (pattern a):**

```json
{
  "answer": {
    "invoice_id": "INV-2026-11423",
    "currency": "USD",
    "line_items": [
      { "sku": "WID-100", "description": "Widget, standard", "quantity": 10, "unit_price": 12.50, "line_total": 125.00 },
      { "sku": "WID-200", "description": "Widget, premium",  "quantity": 4,  "unit_price": 29.00, "line_total": 116.00 }
    ],
    "subtotal": 241.00,
    "tax": 19.28,
    "total": 260.28
  },
  "confidence": 0.82,
  "self_critique": "All SKUs and prices quoted directly from the email. Tax line was labeled 'Sales tax' with no rate shown; I used the numeric value as-is. No guessed fields."
}
```

---

#### Pattern (b) — Separate verifier step

The primary extraction prompt is the same as pattern (a) but strips the self-check instructions (optional — you may keep both). A second step receives the original email and the proposed `answer` and emits an independent verdict. Recommended tier split: primary on a general-purpose model (e.g., Sonnet-class or GPT-4.1-class), verifier on a cheaper tier (Haiku-class or GPT-4o-mini-class) to control cost. See Anthropic and OpenAI model docs for current tier options.

**Verifier prompt (system):**

```text
Role: You are a verifier for invoice extractions. You do NOT re-extract.
Task: Given the original email in <input> and the proposed extraction in
      <candidate>, decide whether the extraction is correct.
Context: The schema guarantees shape only; your job is semantic correctness.
         Be adversarial: look for fabricated SKUs, swapped unit prices,
         arithmetic that does not hold, wrong currency code, and
         hallucinated line items.
Constraints:
 - Return ONLY JSON with fields:
     verifier_verdict: "pass" | "fail" | "unsure"
     verifier_confidence: number in [0, 1]
     verifier_reason: short string, cite the specific field(s) you checked
 - "pass" requires that every line_item appears verbatim in <input> AND the
   arithmetic (line_total, subtotal, total) holds to 2 decimal places.
 - "fail" if any single field is wrong or fabricated.
 - "unsure" if the email is ambiguous (e.g., unit price given as a range).
 - Do not output the extracted answer; do not output prose outside the JSON.
Format: JSON object only.
```

**Orchestrator pseudocode:**

```python
primary = call_primary(email)                  # returns answer, confidence, self_critique
verdict = call_verifier(email, primary.answer) # returns verifier_verdict, verifier_confidence, verifier_reason
output = {**primary, **verdict}
```

**Example output (pattern b, verifier disagrees with primary):**

```json
{
  "answer": {
    "invoice_id": "INV-2026-11423",
    "currency": "USD",
    "line_items": [
      { "sku": "WID-100", "description": "Widget, standard", "quantity": 10, "unit_price": 12.50, "line_total": 125.00 },
      { "sku": "WID-200", "description": "Widget, premium",  "quantity": 4,  "unit_price": 29.00, "line_total": 116.00 }
    ],
    "subtotal": 241.00,
    "tax": 19.28,
    "total": 260.28
  },
  "confidence": 0.91,
  "self_critique": "All fields grounded in source; math checked.",
  "verifier_verdict": "fail",
  "verifier_confidence": 0.86,
  "verifier_reason": "Email shows WID-200 unit_price = 28.00, not 29.00; line_total and subtotal are therefore off by 4.00."
}
```

This is the value of (b): primary was confidently wrong, verifier caught it. Downstream routing uses `verifier_verdict` not `confidence`.

---

#### Pattern (c) — Deterministic validators

Validators run **after** either (a) or (b) and before the output is passed downstream. They are code, not prompts. Minimum set for this task:

1. **Schema parse.** Reject if JSON does not conform to `InvoiceExtractionStepOutput`.
2. **Currency regex.** `^[A-Z]{3}$` on `answer.currency`.
3. **Per-line math.** For each `line_item`, assert `round(quantity * unit_price, 2) == line_total`.
4. **Subtotal math.** `round(sum(line_total), 2) == subtotal`.
5. **Total math.** `round(subtotal + tax, 2) == total`.
6. **Business rule — known supplier.** `invoice_id` prefix is on the approved-supplier list (lookup).
7. **Business rule — cap.** `total <= per_invoice_dollar_cap` for this supplier; otherwise flag for human gate.
8. **Cross-field consistency.** Every `line_item.sku` exists in the product catalog (lookup).

Reference implementation (Python, stdlib + `jsonschema`):

```python
import json, re
from decimal import Decimal, ROUND_HALF_UP
from jsonschema import Draft202012Validator

CURRENCY_RE = re.compile(r"^[A-Z]{3}$")

def _round2(x: float) -> Decimal:
    return Decimal(str(x)).quantize(Decimal("0.01"), rounding=ROUND_HALF_UP)

def validate(output: dict, schema: dict, approved_suppliers: set[str],
             catalog_skus: set[str], per_invoice_cap: Decimal) -> list[dict]:
    flags: list[dict] = []
    # 1. schema
    errs = sorted(Draft202012Validator(schema).iter_errors(output), key=lambda e: e.path)
    for e in errs:
        flags.append({"code": "SCHEMA", "severity": "error", "message": e.message})
    if flags:
        return flags  # stop; nothing below is meaningful on a malformed object

    ans = output["answer"]
    # 2. currency
    if not CURRENCY_RE.match(ans["currency"]):
        flags.append({"code": "CURRENCY", "severity": "error",
                      "message": f"currency not ISO-4217: {ans['currency']}"})
    # 3. per-line math
    for i, li in enumerate(ans["line_items"]):
        expected = _round2(li["quantity"] * li["unit_price"])
        if _round2(li["line_total"]) != expected:
            flags.append({"code": "LINE_MATH", "severity": "error",
                          "message": f"line {i}: {li['line_total']} != {expected}"})
    # 4. subtotal
    sub = sum((_round2(li["line_total"]) for li in ans["line_items"]), Decimal("0"))
    if sub != _round2(ans["subtotal"]):
        flags.append({"code": "SUBTOTAL_MATH", "severity": "error",
                      "message": f"subtotal {ans['subtotal']} != sum(line_total) {sub}"})
    # 5. total
    if _round2(ans["subtotal"] + ans["tax"]) != _round2(ans["total"]):
        flags.append({"code": "TOTAL_MATH", "severity": "error",
                      "message": "total != subtotal + tax"})
    # 6. supplier prefix
    prefix = ans["invoice_id"].split("-", 1)[0]
    if prefix not in approved_suppliers:
        flags.append({"code": "UNKNOWN_SUPPLIER", "severity": "error",
                      "message": f"supplier prefix {prefix} not approved"})
    # 7. cap (triggers human gate, not a hard fail)
    if _round2(ans["total"]) > per_invoice_cap:
        flags.append({"code": "OVER_CAP", "severity": "warn",
                      "message": f"total {ans['total']} > per-invoice cap {per_invoice_cap}"})
    # 8. catalog
    for li in ans["line_items"]:
        if li["sku"] not in catalog_skus:
            flags.append({"code": "UNKNOWN_SKU", "severity": "error",
                          "message": f"sku {li['sku']} not in catalog"})
    return flags
```

**Example output (pattern c, validators attached):**

```json
{
  "answer": {
    "invoice_id": "INV-2026-11423",
    "currency": "USD",
    "line_items": [
      { "sku": "WID-100", "description": "Widget, standard", "quantity": 10, "unit_price": 12.50, "line_total": 125.00 },
      { "sku": "WID-200", "description": "Widget, premium",  "quantity": 4,  "unit_price": 29.00, "line_total": 116.00 }
    ],
    "subtotal": 241.00,
    "tax": 19.28,
    "total": 260.28
  },
  "confidence": 0.82,
  "self_critique": "All SKUs and prices quoted from email; math checks locally.",
  "validator_flags": [
    { "code": "LINE_MATH",    "severity": "error", "message": "line 1: 116.00 != 112.00 (4 * 28.00 per email)" },
    { "code": "SUBTOTAL_MATH","severity": "error", "message": "subtotal 241.00 != sum(line_total) 237.00" },
    { "code": "TOTAL_MATH",   "severity": "error", "message": "total != subtotal + tax" }
  ]
}
```

Here the model self-reported high confidence, but deterministic math caught the fabricated unit price. Deterministic validators are the gate of last resort; they are the only signal here with zero hallucination risk.

### 2.3 Fallback policy table

The orchestrator reads the output above and maps it to one of four actions. Triggers are evaluated **in order**; the first match wins. Thresholds below are starting points — tune on your eval set and freeze per workflow.

| # | Trigger (precise) | Action | Success criterion |
|---|---|---|---|
| 1 | `validator_flags` contains any `severity == "error"` that is a **math or schema** code (`SCHEMA`, `LINE_MATH`, `SUBTOTAL_MATH`, `TOTAL_MATH`, `CURRENCY`) **and** this is the first attempt | **retry-once-with-echo** — re-call the primary with the original input *plus* the prior output *plus* the validator flags appended to the prompt; must return within same latency budget | Second attempt passes all deterministic validators; attempt counter capped at 1 |
| 2 | Retry (#1) also fails validators, **or** `confidence < 0.6` with no validator errors, **or** `verifier_verdict == "unsure"` | **degrade-to-simpler-prompt** — re-call with a reduced-scope prompt that extracts only `invoice_id`, `currency`, `total` and marks `line_items` as `[]`; downstream step knows "partial" | Partial output passes schema + currency validator; downstream payment step refuses to run on partial and routes to #3 |
| 3 | `verifier_verdict == "fail"`, **or** any `severity == "error"` validator on the second attempt, **or** `validator_flags` contains `UNKNOWN_SUPPLIER` or `UNKNOWN_SKU`, **or** `OVER_CAP` warn | **escalate-to-human-queue** — write the full record (input, primary output, verifier output, validator flags) to the AP-review queue with SLA; workflow pauses for this invoice only | A human either approves (record resumes), rejects (record closed), or edits (edits re-enter validators); median queue time within AP team's SLA |
| 4 | Any of: PII-redaction guardrail fired, prompt-injection filter fired, downstream irreversible step would run without a verifier or human gate, provider returned an error after retry budget exhausted, cost/latency circuit-breaker open | **fail-closed-and-page** — no output is emitted, workflow is halted for this record, on-call is paged, kill-switch state is logged | Workflow halted within one step; page delivered; no irreversible downstream call fired; incident ticket created automatically |

Notes on each action:

- **retry-once-with-echo.** Echoing the validator messages back into the prompt lets the model correct an arithmetic slip without a full re-extraction. Cap at one retry; a loop here is a bug, not a feature.
- **degrade-to-simpler-prompt.** The point is to produce a *useful partial* (e.g., still route the invoice to a human with correct supplier and total) rather than block the queue.
- **escalate-to-human-queue.** This is the mod-101 Gate 7 pattern for consequential steps. The handoff is the *success* state, not the failure state — it is how the workflow earns its right to run unattended on the 95% easy cases.
- **fail-closed-and-page.** Default for guardrail trips, injection detections, and any state where a downstream irreversible action would otherwise fire on an un-verified output.

### 2.4 Governance tie-in — irreversible actions

An **irreversible action** in this workflow is any step the user cannot cheaply undo: *send email to supplier, post payment, close ticket, delete record, auto-approve invoice above $0, trigger a webhook to an external system*.

**Rule.** Irreversible actions require **(verifier step with `verifier_verdict == "pass"`) OR (human gate approval)**, even when the primary model reports `confidence == 1.0`. Model-reported confidence is not, on its own, a sufficient control for irreversible action. This is the step-level realization of:

- **NIST AI RMF `MANAGE-2.3`** — establish human review for consequential AI decisions, proportional to risk.
- **NIST AI RMF `MEASURE-2.9`** — measure and document model reliability; do not substitute self-reported confidence for measured reliability on the eval set.
- **OWASP LLM Top 10 — LLM09 Overreliance** — do not let downstream systems treat model output as ground truth without independent checks.
- **mod-101 Gate 7** — *"workflow would take an irreversible action without a human gate → stop, route to Governance and the workflow sponsor, file a risk register entry and a proposed human-in-the-loop design."*

Concretely in this exercise: the invoice-extraction step may run unattended; the *post-payment* step may not run without `verifier_verdict == "pass"` **and** either `total <= auto-approve cap` (policy-set, not model-set) or a human AP approver's sign-off.

## 3. Validation steps

Validate your self-check and fallback design the same way you would validate any other workflow change: measurably, on a frozen eval set, before promotion.

1. **Build a labeled eval set of 50–200 inputs** covering: clean invoices, invoices with arithmetic traps, invoices in a non-USD currency, invoices with an unknown SKU, truncated emails, prompt-injection attempts in the email body, and at least one edge case per deterministic validator. Each example has a gold `answer` and an expected final action (`pass`, `retry`, `degrade`, `escalate`, `fail-closed`).
2. **Run each pattern (a, b, c) independently** on the eval set and record: schema-parse rate, validator-pass rate, primary confidence distribution, verifier verdict distribution, end-to-end outcome vs gold action.
3. **Run the full stack (c on top of b on top of a)** and record the same metrics. The full stack's validator-pass rate on the clean subset should be at or above the single-pattern baselines; its escalate+fail-closed rate on adversarial inputs should rise accordingly.
4. **Check calibration of `confidence` and `verifier_confidence`** by bucketing predictions into deciles and comparing to observed correctness; document the calibration curve in the step's README. Poorly calibrated signals are allowed but must not be the sole trigger for action #1 or #2.
5. **Chaos-test the fallback paths.** Inject a forced validator failure, a forced verifier `fail`, a forced guardrail trip, and a forced provider error; confirm the orchestrator reaches the expected action and that `fail-closed-and-page` actually pages.
6. **Confirm no irreversible step runs on primary confidence alone.** Grep the workflow definition for any downstream action tagged `irreversible: true`; each must have an upstream guard on `verifier_verdict == "pass"` or on human-gate approval. Fail the build if a tagged irreversible step lacks a guard.
7. **Promotion gate.** Freeze thresholds (confidence cutoffs, retry count, cap), tag the prompt version, and record the eval report in the step's `evals/` folder before enabling in prod. This is the mod-105 eval-before-promote rule.

## 4. Rubric / review checklist

| Dimension | Pass criterion |
|---|---|
| **Three patterns covered** | (a) in-prompt, (b) separate verifier, (c) deterministic validators are each described with when-to-use, cost, strength, weakness; defaults stated |
| **Prompts are copy-paste valid** | Prompt (a) and verifier prompt (b) follow Role/Task/Context/Constraints/Format; constraints are testable; outputs constrained to JSON only |
| **Schema is copy-paste valid** | `InvoiceExtractionStepOutput` parses as JSON Schema 2020-12; required fields include `answer`, `confidence`, `self_critique`; `verifier_*` and `validator_flags` are optional; `additionalProperties: false` is set |
| **Example outputs** | One per pattern; pattern (b) example explicitly shows the verifier *overriding* a confidently-wrong primary; pattern (c) example shows deterministic math catching an error the model missed |
| **Fallback policy is precise** | Each row has a measurable trigger, one action, one success criterion; triggers are evaluated in a defined order; retry is capped; fail-closed has a paging action |
| **Governance tie-in** | Irreversible actions require verifier-pass OR human gate regardless of model confidence; NIST AI RMF `MANAGE-2.3` / `MEASURE-2.9` and mod-101 Gate 7 cited |
| **Validation is testable** | Named eval-set size, named metrics (schema-parse rate, validator-pass rate, calibration), chaos-tested fallback paths, build-time check for irreversible-without-guard |
| **Role fit** | Everything above is specialist-owned: prompt text, schema, validator code, fallback policy. Base-model behavior, platform guardrail availability, and acceptable-use policy are deferred, not authored |

## 5. Common mistakes

1. **Treating model-reported `confidence` as a probability.** Self-reported confidence from current LLMs is often poorly calibrated; a 0.95 is not "95% correct". Use it to triage, not to authorize action. Measure calibration on your eval set and document it.
2. **Using the same model as primary and verifier with no change in prompt or tier.** The verifier then shares the primary's blind spots. At minimum change the model tier, the prompt framing (adversarial), or both.
3. **Skipping deterministic validators because "the model already checked".** Deterministic validators are the only zero-hallucination signal in the stack. They are the cheapest and the most trustworthy; they are not optional.
4. **Unbounded retries.** A retry loop that keeps echoing validator errors back to the model will spend the cost budget and hide the real failure. Cap at one retry per step per record; log and escalate after.
5. **Letting an irreversible step read `answer.confidence` directly.** Irreversible means verifier-pass OR human-gate; `confidence` is not a gate for irreversible actions.
6. **Forgetting the degrade path.** Teams write "retry" and "escalate" but no "useful partial" path; the queue then blocks on perfectly recoverable records that only needed `invoice_id` and `total`.
7. **Omitting prompt-injection and guardrail fallbacks.** The email body is attacker-controlled. A detected injection must fall straight into `fail-closed-and-page`, not into `retry` (OWASP LLM01).
8. **Promoting without an eval report.** The prompt, schema, validator set, and thresholds are a *bundle*; promote only when the bundle has cleared the frozen eval set and the report is in the repo (mod-105 eval-before-promote).

## 6. References

- NIST AI Risk Management Framework (AI RMF 1.0): <https://www.nist.gov/itl/ai-risk-management-framework>
- OWASP Top 10 for LLM Applications (LLM01 Prompt Injection, LLM09 Overreliance): <https://owasp.org/www-project-top-10-for-large-language-model-applications/>
- OWASP Machine Learning Security Top 10: <https://owasp.org/www-project-machine-learning-security-top-10/>
- MITRE ATLAS: <https://atlas.mitre.org/>
- Anthropic, *Building Effective Agents* (evaluator-optimizer pattern): <https://www.anthropic.com/research/building-effective-agents>
- Anthropic documentation (models, structured output, tool use): <https://docs.anthropic.com/>
- OpenAI platform documentation (structured outputs, model tiers): <https://platform.openai.com/docs/>
- Google Cloud Vertex AI documentation: <https://cloud.google.com/vertex-ai/docs>
- JSON Schema 2020-12 specification: <https://json-schema.org/draft/2020-12/schema>
- mod-101 Exercise 01 — Role Scope and Deferral Contract (Gate 7, irreversible-action deferral): `../../mod-101-ai-workflow-specialist-position-and-foundations/exercise-01-role-scope-and-deferral-contract/SOLUTION.md`
