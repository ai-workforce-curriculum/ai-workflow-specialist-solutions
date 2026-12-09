# mod-103-low-code-ai-orchestration-platforms/exercise-03-make-openai-scenario-drill — Reference Solution

## 1. Solution overview

The learner builds a Make.com scenario that ingests a batch of items, calls the OpenAI **Create a Chat Completion** module on each item, routes the response based on content/classification, and attaches an error handler to the OpenAI module. The drill targets three Make-specific competencies:

- **Bundles vs operations** — every item passed downstream of an Iterator is a *bundle*; every module invocation per bundle is an *operation*. Operation count drives both cost and run-time risk.
- **Router + Iterator composition** — Iterator fans out an array into sequential bundles; Router fans out each bundle to parallel filtered routes.
- **Error-handler directives** — `Break`, `Resume`, `Rollback`, `Commit` behave differently for transient (HTTP 429, 500, timeout) vs permanent (HTTP 400 malformed prompt, 401 auth, 404 model) failures.

Framing against the module's governance anchors:

- **NIST AI RMF (Govern/Map/Measure/Manage)** — the scenario must be *observable*. Error-handler branches + Make's execution history satisfy `MEASURE` and `MANAGE`.
- **OWASP ML Top 10** — the Router's filter conditions are the first enforcement point for ML02:2023 Data Poisoning (reject oversized/malformed input) and ML06:2023 Output Integrity (quarantine responses that fail schema).
- **MITRE ATLAS** — a Make scenario that forwards raw user text into OpenAI without input filters is vulnerable to `AML.T0051 LLM Prompt Injection`; the error handler + Router filters are the mitigation evidence.

## 2. Worked answer or implementation

### 2.1 Scenario diagram (numbered module list)

```
[1] Trigger: Webhooks > Custom webhook               (or Schedule, every 15 min)
[2] JSON > Parse JSON                                 (schema: { items: [{id, prompt}] })
[3] Flow Control > Iterator                           (array = {{2.items}})
[4] OpenAI > Create a Chat Completion                 (per-bundle LLM call)
         └── error handler route ──► [E1] Tools > Sleep (5s) ──► [E2] Resume (with fallback bundle)
[5] Flow Control > Router
    ├── Route A  filter: {{4.choices[].message.content}} contains "APPROVE"
    │     └── [6a] HTTP > Make a request              (POST to downstream API)
    ├── Route B  filter: {{4.choices[].message.content}} contains "REJECT"
    │     └── [6b] Google Sheets > Add a row          (quarantine log)
    └── Route C  fallback: no filter
          └── [6c] Email > Send an email              (human-in-the-loop review)
```

Rationale for layout:

- Trigger first so the webhook/scheduler owns scenario entry — never let the OpenAI module be module #1.
- Parse JSON early; the Iterator needs a typed array to emit bundles.
- Router *after* the LLM call so routing decisions are driven by model output, not raw input.
- Error handler is *attached to the OpenAI module only* — handlers attached to every module obscure the real failure mode.

### 2.2 OpenAI module parameters (Make mapped-expression format)

In Make, mapped expressions use `{{ }}` and bundle references like `{{3.value.prompt}}` (module ID `3` = Iterator, field `value.prompt`). Use these exact values:

| Field | Value |
|---|---|
| Connection | `OpenAI - <your connection name>` |
| Select Method | `Create a Chat Completion` |
| Model | `gpt-4o-mini` (or whatever the module's dropdown exposes — do not hand-type unknown model names) |
| Messages | array of 2 items (see below) |
| Max Tokens | `512` |
| Temperature | `0.2` |
| Top P | *leave default* |
| N (number of completions) | `1` |
| Stream | `false` |
| Response Format | `json_object` if your downstream filters expect structured output |

**Messages array** — Make renders this as two collection items:

```
Messages[1]
  role:    system
  content: You are a classification assistant. Reply with exactly one token:
           APPROVE, REJECT, or ESCALATE.

Messages[2]
  role:    user
  content: {{3.value.prompt}}
```

The `{{3.value.prompt}}` reference is the key Make idiom: module `3` is the Iterator, and `value` is the name Make assigns to each emitted array element. If the learner wrote `{{2.items[].prompt}}` instead, Make would collapse the array and the scenario would run once with an array-stringified prompt — the drill's most common failure.

### 2.3 Error-handler route attached to the OpenAI module

Right-click module `[4]` → **Add error handler**. The handler branch gets its own terminator directive. Use this decision table:

| Failure class | HTTP | Directive | Why |
|---|---|---|---|
| Rate limit (transient) | `429` | `Resume` after `Tools > Sleep 5s`, with fallback bundle `{ "choices": [{ "message": { "content": "ESCALATE" } }] }` | Lets the scenario continue, routes to the human-review branch, preserves operation accounting. |
| Server error (transient) | `500`, `502`, `503`, timeout | `Resume` with fallback bundle (same as above) | Same reasoning; do not retry inside a single run — let the scheduler re-fire. |
| Malformed request (permanent) | `400` | `Rollback` | The input bundle is unrecoverable; abort the scenario run so the bad payload is surfaced in Make's history rather than silently escalated. |
| Auth / quota exhausted (permanent) | `401`, `403` | `Break` with `Automatically complete execution = No`, retries = `3`, interval = `15 min` | Keeps the incomplete execution in the queue so an operator can fix the connection and resume. |
| Model not found (permanent) | `404` | `Rollback` | Same as 400 — code/config fix required. |

`Commit` is **not** used here; it is only meaningful inside a transactional group (e.g., with a Data Store + explicit commit module) and would silently drop the failed bundle.

Rationale for the transient vs permanent split: a 429 is a *rate signal* about *our* traffic — the request itself is valid and will likely succeed later, so `Resume` preserves progress. A 400 is a *correctness signal* about *this bundle* — retrying it wastes operations and will never succeed, so `Rollback` surfaces it for human diagnosis. This mapping is the NIST AI RMF `MEASURE-2.7` (error monitoring) and `MANAGE-4.1` (incident response) evidence for the scenario.

### 2.4 Operations and bundle cost note

Make bills **per operation**, and every module execution per bundle is one operation.

- **Baseline (naive)**: N input items → Iterator emits N bundles → OpenAI runs N times → Router runs N times × 3 routes (filter evaluation counts) → 3N–4N operations per scenario run.
- **Optimization 1 — batch inside the prompt.** If the items are independent short classifications, concatenate up to ~20 items into a single `messages[1].content` with a numbered list and ask the model to return a JSON array. The OpenAI module then runs **once** instead of N times. Trade-off: one 400 or 429 fails the whole batch, so pair with a stricter error handler and keep batch size small.
- **Optimization 2 — filter before the Iterator.** Add a `Tools > Set multiple variables` + Router upstream of the Iterator to drop obviously-invalid items. Fewer bundles = fewer operations.
- **Optimization 3 — collapse the Router.** If two routes always hit the same downstream (e.g., Approve and Reject both log to Sheets), merge them with an `OR` filter on a single route.
- **Scheduling.** For a Webhook trigger, scheduling is immediate. For a Schedule trigger, prefer longer intervals (`every 15 min`) over short ones (`every 1 min`) unless latency is required — short intervals burn operations even when the input array is empty, because the trigger module itself counts as one operation per run.

> **Pricing note:** Make's per-operation price and the operations allowance included with each plan change over time. Check the vendor's live pricing page before sizing a scenario: https://www.make.com/en/pricing.

## 3. Validation steps

Perform these checks in Make's scenario editor without running the scenario against a paid OpenAI key:

1. **Module order** — confirm the scenario reads Trigger → Parse JSON → Iterator → OpenAI → Router, with Router feeding ≥2 output modules plus a fallback route.
2. **Bundle reference correctness** — open the OpenAI module and verify the `user` message content is `{{N.value.prompt}}` where `N` is the Iterator's module ID (not the Parse JSON module ID).
3. **Model + parameters** — model selected from dropdown (not free-text), `max_tokens` set (not blank), `temperature` ≤ 0.3 for a classification task.
4. **Error handler attached** — the OpenAI module shows the small "handler" indicator (orange triangle in the UI); click it and confirm the branch ends in `Resume` with a fallback bundle whose shape matches the module's normal output (`choices[].message.content`).
5. **Router filters are mutually unambiguous** — Route A filter and Route B filter cannot both be true for the same content; Route C has no filter (fallback). Use Make's *Run once* with a hand-crafted input to confirm each route fires on its intended case.
6. **Scheduling sanity** — if using a Schedule trigger, the interval is justified against expected input volume (short intervals on empty queues are the top operation-waste pattern).
7. **Operations preview** — in the scenario editor, note the "Operations" count after a single test run; recompute by hand (`1 trigger + 1 parse + 1 iterator + N × (1 OpenAI + 1 router + 1 output)`) and confirm they match.
8. **Governance mapping** — the learner can point to at least one module that implements an OWASP ML Top 10 mitigation (typically the Router's input-validation filter) and one that implements a NIST AI RMF MEASURE control (the error handler's logging route).

## 4. Rubric or review checklist

| Criterion | Weight | Evidence to look for |
|---|---|---|
| Correct module sequence (Trigger → Parse → Iterator → OpenAI → Router → Outputs) | 15% | Screenshot or module list in the submission matches section 2.1; no module is skipped or reordered. |
| OpenAI module parameters populated using Make mapped-expression syntax | 20% | `messages[].content` uses `{{N.value.X}}` referring to the Iterator; model chosen from dropdown; `max_tokens` and `temperature` set to task-appropriate values. |
| Error handler attached specifically to the OpenAI module | 20% | Handler branch exists on module `[4]` only; directive choice matches the failure class (Resume for 429/5xx, Rollback for 400/404, Break for 401/403). |
| Router has ≥2 filtered routes plus a fallback | 10% | Filters are mutually unambiguous; fallback route has no filter and leads to a human-review destination. |
| Bundles-vs-operations reasoning is explicit | 15% | Written note in the submission explains operation count = trigger + parse + iterator + N × (OpenAI + router + output), and proposes at least one batching or filter-upstream optimization. |
| Governance mapping to module sources | 10% | Submission names at least one OWASP ML Top 10 item, one MITRE ATLAS technique, and one NIST AI RMF function implemented by a specific module in the scenario. |
| No invented facts (pricing, SLAs, benchmarks) | 10% | All quantitative claims are either from Make.com docs cited in the submission, or marked as `needs-research`. |

## 5. Common mistakes

- **Referencing the array, not the iterator element.** Writing `{{2.items[].prompt}}` instead of `{{3.value.prompt}}` in the OpenAI message collapses the array; the scenario runs once with garbage input. The telltale sign is one OpenAI operation per run regardless of `items.length`.
- **Attaching error handlers to every module.** Handlers on the Iterator or Router hide the actual OpenAI failure; the scenario always reports "success" and bad bundles leak downstream. Attach the handler to the OpenAI module only.
- **Choosing `Commit` as the error directive.** `Commit` only finalizes transactional groups (e.g., Data Store writes); on a non-transactional OpenAI call it silently drops the failed bundle. Use `Resume` with a fallback bundle instead.
- **Treating 400 the same as 429.** Retrying a 400 wastes operations and never succeeds. The directive table in 2.3 must distinguish transient vs permanent.
- **Router with overlapping filters and no fallback.** If Route A fires on `contains "APPROVE"` and Route B fires on `contains "APP"`, both execute per bundle, doubling operations. Fallback-less routers also silently drop bundles whose content matched no filter.
- **Free-typing a model name.** Models change; hand-typed names break silently on model deprecation. Use the dropdown.
- **Short Schedule intervals on empty queues.** `Every 1 min` on a queue that averages one item per hour burns 60× the operations of `every 1 hour` for zero benefit.
- **No input-size guard.** Passing unbounded user text straight into `messages[1].content` is the prompt-injection surface called out by MITRE ATLAS `AML.T0051`. Add a length filter or sanitizer before the OpenAI module.

## 6. References

- OWASP Foundation — *OWASP Machine Learning Security Top 10* — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE Corporation — *MITRE ATLAS (Adversarial Threat Landscape for AI Systems)* — https://atlas.mitre.org/
- National Institute of Standards and Technology — *AI Risk Management Framework (AI RMF 1.0)* — https://www.nist.gov/itl/ai-risk-management-framework
- Make.com — *Make Help Center: OpenAI (ChatGPT) app* — https://www.make.com/en/help/app/openai-chatgpt
- Make.com — *Make Help Center: Error handling (Break, Resume, Rollback, Commit)* — https://www.make.com/en/help/scenarios/error-handling
- Make.com — *Make Help Center: Operations and data transfer* — https://www.make.com/en/help/scenarios/scenario-operations
- Make.com — *Make Help Center: Router module* — https://www.make.com/en/help/tools/flow-control#router
- Make.com — *Make Help Center: Iterator module* — https://www.make.com/en/help/tools/flow-control#iterator
