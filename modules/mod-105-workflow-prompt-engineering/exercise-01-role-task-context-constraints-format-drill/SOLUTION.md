# Exercise 01 — Role / Task / Context / Constraints / Format Drill (Solution)

> Reference solution for the AI Workflow Specialist's RTCCF drill. Given an underspecified request for a workflow step, produce a prompt whose five slots are labeled, non-overlapping, and testable: Role, Task, Context, Constraints, Format. The prompt is a versioned artifact — treat it like code, not a chat message.

## Overview

This solution turns a vague "classify support emails" ask into an RTCCF-structured workflow prompt that a downstream validator can parse without heuristics. It provides (a) the filled template for the worked step, (b) a before/after showing what each slot fixes, and (c) a 13-row grading rubric that another reviewer can apply blind to any RTCCF prompt. The structure is deliberate: each slot prevents a distinct failure mode, and conflating slots is the single most common reason workflow prompts regress in production. Sections 1–4 are the deliverable; sections 5–7 explain how to validate, grade, and avoid the usual traps.

## 1. The five slots — one rule each

| Slot | What goes in it (1–2 line rule) | Failure mode it prevents |
|---|---|---|
| **Role** | The persona and scope the model should adopt for *this step only*. Name the function, not the vibe ("support-triage classifier", not "helpful assistant"). | Model drifts into general chit-chat, apologizes, or offers to help with other tasks the workflow does not want. |
| **Task** | The single imperative action for this step, stated as one sentence. If you need "and" twice, split the step. | Model performs partial work, re-interprets the goal, or produces a mix of two artifacts the next step cannot consume. |
| **Context** | The run-time inputs for this specific invocation (the email body, retrieved snippets, user metadata). No policy, no examples — those live elsewhere. | Model hallucinates missing fields or ignores supplied ones because they were buried in constraints or role text. |
| **Constraints** | The hard rules the output must satisfy (allowed categories, max length, refusal conditions, PII handling, do-not-guess behavior). | Model invents categories, overruns token budgets, leaks PII, or silently guesses when it should abstain. |
| **Format** | The machine-readable output contract — schema, field names, types, enum values, null semantics. One contract, no prose around it. | Downstream parser throws on prose, unexpected keys, trailing commentary, or missing required fields. |

Rule of thumb: if a line could move between two slots and nothing breaks, the slot definitions are too loose — rewrite until each line has exactly one home.

## 2. Worked workflow step and implementation

**Step in the workflow:** `classify_inbound_support_email` — first LLM step of a 4-step support-routing workflow. Input: raw email text plus sender metadata. Output consumed by a deterministic router that dispatches to one of five queues and by a second LLM step that drafts an acknowledgment.

### 2.1 Before — the vague prompt (what the intake ticket shipped with)

```text
You are a helpful assistant. Please read this customer email and tell me what
it's about and how urgent it is, and pull out the important details so we can
route it. Be accurate and don't make things up. Return JSON if you can.

Email:
{{email_body}}
```

Problems, slot by slot:

- **Role** is "helpful assistant" — generic; the model will hedge and apologize.
- **Task** is three tasks ("what it's about", "how urgent", "pull out details") fused with no priority.
- **Context** is only the email body. Sender domain, product line, and language are missing, so the model guesses.
- **Constraints** are hand-wavy ("be accurate", "don't make things up"). No category list, no abstain rule, no PII rule.
- **Format** is "JSON if you can" — not a contract. The next step will break on prose, markdown fences, or renamed keys.

### 2.2 After — the RTCCF prompt

The prompt is sent as a system message plus a user message. The system message carries Role + Task + Constraints + Format (the stable, versioned parts). The user message carries Context only (the per-run inputs). This split is deliberate so Context cannot overwrite Constraints via prompt injection in the email body.

**System message:**

```text
[ROLE]
You are support_triage_classifier_v3, a deterministic classification step inside
an automated support-routing workflow. You classify exactly one inbound customer
email per call. You do not draft replies, do not contact the customer, and do not
speculate about anything not present in the supplied inputs.

[TASK]
Classify the email into exactly one category from the allowed list and extract
three structured fields (product_area, urgency, requested_action). Emit a single
JSON object that conforms to the schema in the FORMAT section. Perform no other
work.

[CONSTRAINTS]
1. Allowed category values (exactly one): billing, technical_issue, account_access,
   feature_request, other.
2. Allowed product_area values: checkout, dashboard, api, mobile_app, unknown.
   Use "unknown" if the email does not clearly map to one.
3. Allowed urgency values: p1_outage, p2_degraded, p3_normal, p4_low. Use p3_normal
   if urgency signals are absent; do not infer p1_outage from tone alone — require
   explicit words like "down", "outage", "cannot access production".
4. requested_action is a free-text string of at most 140 characters, quoting the
   customer's own words where possible. If no action is requested, use null.
5. If the email is empty, non-English, or clearly not a support request, set
   category to "other", urgency to "p4_low", and set abstain_reason to a short
   phrase. Do not guess.
6. Never echo email content outside the schema. Never include email addresses,
   phone numbers, credit-card numbers, or government IDs in any field.
7. Output must be a single JSON object and nothing else — no prose, no markdown
   fences, no comments, no trailing text.

[FORMAT]
Return a JSON object matching this schema. All required fields must be present.
Use JSON null (not the string "null") where a field is not applicable.

{
  "category": "billing | technical_issue | account_access | feature_request | other",
  "product_area": "checkout | dashboard | api | mobile_app | unknown",
  "urgency": "p1_outage | p2_degraded | p3_normal | p4_low",
  "requested_action": "string (<=140 chars) or null",
  "abstain_reason": "string or null",
  "confidence": "number in [0,1]"
}
```

**User message (Context only, per run):**

```text
[CONTEXT]
sender_domain: {{sender_domain}}
sender_tier: {{sender_tier}}           # one of: free, pro, enterprise
detected_language: {{detected_language}} # ISO-639-1 code from upstream step
received_at_utc: {{received_at_utc}}

email_subject:
{{email_subject}}

email_body:
<<<BEGIN_EMAIL
{{email_body}}
END_EMAIL>>>
```

### 2.3 The output contract as JSON Schema

This is the validator the next step runs before the router sees the message. Failure routes back for a single retry with the error echoed to the model; a second failure routes to a human-review queue.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "SupportTriageClassification",
  "type": "object",
  "additionalProperties": false,
  "required": [
    "category",
    "product_area",
    "urgency",
    "requested_action",
    "abstain_reason",
    "confidence"
  ],
  "properties": {
    "category": {
      "type": "string",
      "enum": [
        "billing",
        "technical_issue",
        "account_access",
        "feature_request",
        "other"
      ]
    },
    "product_area": {
      "type": "string",
      "enum": ["checkout", "dashboard", "api", "mobile_app", "unknown"]
    },
    "urgency": {
      "type": "string",
      "enum": ["p1_outage", "p2_degraded", "p3_normal", "p4_low"]
    },
    "requested_action": {
      "type": ["string", "null"],
      "maxLength": 140
    },
    "abstain_reason": {
      "type": ["string", "null"],
      "maxLength": 200
    },
    "confidence": {
      "type": "number",
      "minimum": 0,
      "maximum": 1
    }
  }
}
```

### 2.4 Why each slot earns its place

| Slot | What it adds vs. the "before" prompt | Specific failure it blocks |
|---|---|---|
| Role | Names the step, forbids reply drafting and speculation. | Model writing "Here is a draft reply you could send…" alongside the classification. |
| Task | Collapses three asks into one classification-plus-extraction call. | Model returning a summary and a category, which the router cannot consume. |
| Context | Adds sender_tier, detected_language, received_at_utc as structured inputs. | Model guessing urgency from a free-tier user's panic language when SLA is tier-driven. |
| Constraints | Encodes allowed enums, abstain rule, PII rule, and "no prose" rule. | Model inventing a sixth category (e.g., "refund_request") that breaks the router's switch. |
| Format | Pins field names, types, nullability, confidence range. | Model emitting `` ```json … ``` `` fences, trailing "Let me know if…", or renaming `category` to `type`. |

### 2.5 Versioning and change control

The prompt is checked in as `prompts/support_triage_classifier.v3.md` next to its eval set `evals/support_triage_classifier.v3.jsonl`. A change to any slot bumps the minor version (v3 → v3.1 for a constraint tweak, v3 → v4 for a schema-breaking change). The workflow definition pins the prompt version by filename; promotions follow dev → stage → prod only after offline eval pass/fail thresholds are met.

## 3. Validation steps

A reviewer can confirm the deliverable is complete by walking this list against the artifact:

- Each of the five slots is **present and labeled** (`[ROLE]`, `[TASK]`, `[CONTEXT]`, `[CONSTRAINTS]`, `[FORMAT]`) and appears **exactly once**.
- No line in Role mentions output fields, enums, or JSON — those belong in Constraints or Format.
- The Task is **one imperative sentence** or can be read aloud as one; no "and also" for a second artifact.
- Context contains **only run-time inputs** (templated variables and the email body). No policy text, no few-shot examples.
- Every Constraint is **testable**: a reviewer can write a unit test that passes or fails on a sample output ("category must be in the allowed enum" is testable; "be accurate" is not).
- The Format block contains a **schema or schema-equivalent contract**, not a free-text description.
- The accompanying JSON Schema **validates as Draft 2020-12** and rejects the "before" prompt's prose output.
- At least one **abstain path** exists: the model has an explicit, non-guessing way out when inputs are unusable.
- At least one **PII rule** is stated in Constraints, matching the data classification the workflow is approved for.
- The prompt is checked in with a **version string** in the filename and referenced by that version in the workflow definition.
- An **eval set of at least 20 labeled examples** exists next to the prompt and the prompt passes its documented thresholds.
- The before/after artifact names **which slot** fixed **which specific failure** for each line that changed.

## 4. Rubric / review checklist

Pass requires all 13 rows marked yes. Any no is a blocker; the prompt is rewritten and re-reviewed. Use this blind — the reviewer should not need to speak to the author.

| # | Criterion | Pass if | Fail if |
|---|---|---|---|
| 1 | Role names the step | Role says what this step is (e.g., "support_triage_classifier_v3") | Role says "helpful assistant", "expert", or no persona |
| 2 | Role scopes behavior | Role forbids out-of-step actions (reply drafting, follow-up questions, speculation) | Role is only a persona, no scope guardrails |
| 3 | Task is singular | One imperative sentence; one artifact produced | Multiple deliverables fused with "and" |
| 4 | Task is output-shaped | Task references the Format contract ("emit a JSON object matching …") | Task describes work without referencing an output contract |
| 5 | Context holds only run-time inputs | Only templated variables and the payload under classification | Contains examples, policy text, or constraints |
| 6 | Context fields are declared | Every `{{variable}}` has a name, type, or enum documented upstream | Undocumented variables appear |
| 7 | Constraints are enumerable | Each constraint is a numbered rule with an observable pass/fail | Constraints are adjectives ("be accurate", "be concise") |
| 8 | Allowed-values lists are closed | Enums are stated in Constraints and mirrored in Format | Open-ended category guidance ("choose an appropriate label") |
| 9 | Abstain path is explicit | A rule tells the model exactly what to emit when inputs are unusable | No abstain path, or "say you don't know" without a schema-valid shape |
| 10 | PII / sensitive-data rule present | Constraint names classes not to echo and where PII may appear | No mention of PII, or vague "respect privacy" |
| 11 | Format is a contract | Schema with field names, types, enums, nullability, numeric ranges | "Return JSON" or a sample without a schema |
| 12 | No format drift bait | Explicitly forbids markdown fences, prose, or trailing commentary | No rule against extra text |
| 13 | Versioning and eval link | Prompt filename carries version; eval set with thresholds exists | No version, no eval set, or eval set not pinned to this version |

## 5. Common mistakes (slot confusion anti-patterns)

| # | Anti-pattern | Why it fails | Fix |
|---|---|---|---|
| 1 | **Constraints hidden in Role** ("You are a careful classifier who only uses the allowed categories…") | The model treats role text as flavor; enums are not enforced. Downstream parser trips on invented categories. | Move allowed-values lists to Constraints; keep Role about scope and forbidden actions. |
| 2 | **Few-shot examples stuffed into Context** | Examples become mixed with the payload under classification; the model may classify the example instead of the real input, or copy its phrasing. | Keep examples in a dedicated `[EXAMPLES]` block or in the eval set, not in the per-run Context. |
| 3 | **Task doing two jobs** ("Classify and draft a reply") | One slot, two artifacts — the next step can only consume one. The model splits attention and quality drops on both. | Split into two workflow steps, each with its own RTCCF prompt. |
| 4 | **Format described in prose** ("Return a JSON with fields for category, urgency, and so on") | The model paraphrases field names, adds friendly text, or wraps JSON in markdown. Parser fails. | Put an explicit schema in Format; add a constraint forbidding prose and fences. |
| 5 | **Soft constraints** ("Be accurate", "Avoid hallucinating") | Not testable. The model complies in natural language but still invents fields. | Replace with observable rules: enum membership, max-length, abstain condition. |
| 6 | **Policy text pasted into Constraints** | Long acceptable-use language inflates token count, dilutes attention, and gets re-interpreted each run. | Keep policy in a platform guardrail; in Constraints, cite the specific rule that applies to this step. |
| 7 | **No abstain path** | When input is empty, garbled, or off-topic, the model guesses rather than declining. Guesses enter the routing pipeline silently. | Add an explicit abstain rule that produces a schema-valid output with an `abstain_reason`. |
| 8 | **Context trusted as code** (email body concatenated into the system message) | A hostile email can override instructions via prompt injection. | Place Context in the user message inside a delimited block; keep Role/Task/Constraints/Format in the system message. |

## 6. References

- OpenAI, *Prompt engineering guide*: <https://platform.openai.com/docs/guides/prompt-engineering>
- OpenAI, *Structured Outputs*: <https://platform.openai.com/docs/guides/structured-outputs>
- Anthropic, *Prompt engineering overview*: <https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview>
- Anthropic, *Use XML tags to structure your prompts*: <https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/use-xml-tags>
- Anthropic, *Giving Claude a role with a system prompt*: <https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/system-prompts>
- Google Cloud Vertex AI, *Introduction to prompt design*: <https://cloud.google.com/vertex-ai/generative-ai/docs/learn/prompts/introduction-prompt-design>
- OWASP, *Top 10 for LLM Applications* (LLM01 Prompt Injection, LLM02 Insecure Output Handling): <https://owasp.org/www-project-top-10-for-large-language-model-applications/>
- NIST AI Risk Management Framework (AI RMF 1.0): <https://www.nist.gov/itl/ai-risk-management-framework>
- JSON Schema, *Draft 2020-12 specification*: <https://json-schema.org/draft/2020-12>
