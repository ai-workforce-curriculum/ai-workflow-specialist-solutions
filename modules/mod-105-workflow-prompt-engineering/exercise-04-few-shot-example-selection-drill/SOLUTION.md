# Exercise 04 — Few-Shot Example Selection Drill (Solution)

> Reference solution for the AI Workflow Specialist's few-shot selection drill. The goal is to pick a small, cache-friendly set of in-prompt examples that measurably lifts a single workflow step without over-fitting, leaking labels, or thrashing the prompt cache.

## 1. Solution overview

Few-shot examples are **versioned artifacts inside a prompt template**. They sit between the Constraints block and the Format block in the standard Role / Task / Context / Constraints / Format scaffold, and they are the second-cheapest lever after the Task block itself. They are also the easiest lever to over-use.

This solution gives the learner:

1. A **selection criteria table** that is checklist-usable during review.
2. A **worked classification step** (support-email router, 5 classes) with three example sets — a bad one, a competent one, and a targeted one — in the exact structured-output format the live step would emit.
3. A **concrete A/B protocol** with eval-set size, metric, and acceptance threshold so promotion is binary, not vibes-based.
4. A list of **when few-shot hurts** and the five anti-patterns that cause most regressions.
5. A **rubric** reviewers can grade example sets against in under five minutes.

Scope reminder: the specialist owns the examples, the eval harness, the uplift measurement, and the rollout decision. Model choice (within the approved list), platform, and policy are deferred per the module-101 contract.

## 2. Worked answer and implementation

### 2.1 Selection criteria (reviewable checklist)

Grade every candidate example set against this table. Any row scored **No** is a block on promotion.

| # | Criterion | Why it matters | Pass test |
|---|---|---|---|
| 1 | Covers every output class at least once | Zero-shot classes drift to the dominant label | For K classes, `>=1` example per class |
| 2 | Covers the top-N named failure modes from the error log | Few-shot is the cheapest fix for recurring misroutes | `>=3` examples target labeled failure modes from the last eval run |
| 3 | Mix of positive and negative / near-miss cases | Teaches the decision boundary, not just the center | `>=1` near-miss per confusable class pair |
| 4 | Representative of real traffic distribution | Over-weighting a rare class inflates it in production | Class mix within `+/-20%` of last 30 days of real traffic, except where failure-mode coverage overrides |
| 5 | No synthetic edge cases that do not occur in the corpus | Teaches the model to hallucinate the edge case | Every example traces to a real ticket ID or redacted-but-real log line |
| 6 | No leakage from the eval / test set | Inflates offline metrics, fails in prod | Example IDs are disjoint from the eval-set IDs; verified by a join |
| 7 | Canonical input and output format match the live step | Format drift in examples causes format drift in outputs | Inputs and outputs are byte-for-byte in the production schema |
| 8 | Fits inside the cached prefix | Few-shot block must be stable across requests to earn cache hits | Example block is part of the static system/developer prompt, not per-request user content |
| 9 | Total length is under the step's prompt-length budget | Long examples blow latency and cost per call | `example_tokens <= 0.25 * step_prompt_budget` as a rule of thumb |
| 10 | Each example is minimally sufficient | Shorter examples = more examples per token | No example has filler not needed to force the right label |

### 2.2 Step under test

A support-email classifier step. Single LLM call. Output is a structured JSON object:

```json
{
  "category": "BILLING | OUTAGE | FEATURE_REQUEST | ACCOUNT_SECURITY | OTHER",
  "confidence": "HIGH | MEDIUM | LOW",
  "rationale": "<= 160 chars, cites the signal"
}
```

Downstream routing uses `category`; `confidence` gates human review; `rationale` is logged for audit and eval. The prompt skeleton (Role / Task / Context / Constraints / Format) is fixed across all three sets below; only the examples block changes.

### 2.3 Set A — "Wrong" (3 examples, all BILLING)

This is the anti-pattern a first-pass author ships because the three worst recent misroutes all happened to be billing tickets.

```text
Example 1
User: "You charged me twice for January. Please refund the duplicate."
Output: {"category":"BILLING","confidence":"HIGH","rationale":"explicit duplicate charge + refund ask"}

Example 2
User: "My invoice shows the wrong VAT rate for Germany."
Output: {"category":"BILLING","confidence":"HIGH","rationale":"invoice + tax rate = billing"}

Example 3
User: "Can I switch from monthly to annual billing mid-cycle?"
Output: {"category":"BILLING","confidence":"HIGH","rationale":"plan change on billing cadence"}
```

**Failure analysis.** All three examples share one label. The model learns the salient pattern is "emit BILLING with HIGH confidence." OUTAGE, FEATURE_REQUEST, ACCOUNT_SECURITY, and OTHER are never demonstrated, so they regress below zero-shot in the eval. Violates criteria 1, 2, 3, 4.

### 2.4 Set B — "Better" (5 examples, one per class)

Balanced one-per-class coverage. Good enough for a first promotion gate; still leaves known failure modes on the table.

```text
Example 1 — BILLING
User: "You charged me twice for January. Please refund the duplicate."
Output: {"category":"BILLING","confidence":"HIGH","rationale":"duplicate charge + refund"}

Example 2 — OUTAGE
User: "Dashboard has been returning 503 for the last 20 minutes in eu-west-1."
Output: {"category":"OUTAGE","confidence":"HIGH","rationale":"5xx + region + recent time window"}

Example 3 — FEATURE_REQUEST
User: "Would be great if the CSV export could include a timezone column."
Output: {"category":"FEATURE_REQUEST","confidence":"HIGH","rationale":"explicit 'would be great if' + new field ask"}

Example 4 — ACCOUNT_SECURITY
User: "I got an email saying my password was changed but I didn't change it."
Output: {"category":"ACCOUNT_SECURITY","confidence":"HIGH","rationale":"unauthorized credential change signal"}

Example 5 — OTHER
User: "What are your office hours in Berlin over Christmas?"
Output: {"category":"OTHER","confidence":"MEDIUM","rationale":"non-product logistics question"}
```

**What this fixes vs Set A.** Satisfies criterion 1 (class coverage) and starts criterion 7 (format consistency). Still exposed on criteria 2 and 3: mixed-intent messages, non-English traffic, and security questions disguised as billing continue to misroute.

### 2.5 Set C — "Best" (7 examples, class coverage + 3 named failure modes)

Covers all five classes **and** three failure modes drawn from the last eval run's confusion matrix and error log:

- **FM-1 Mixed intent** — a ticket that mentions billing *and* an outage. Correct label is the primary intent.
- **FM-2 Non-English** — a non-English message in the long tail; the step is English-trained but prod sees German and Spanish.
- **FM-3 Security disguised as billing** — a phishing / takeover report that superficially looks like a refund request.

```text
Example 1 — BILLING (clean)
User: "You charged me twice for January. Please refund the duplicate."
Output: {"category":"BILLING","confidence":"HIGH","rationale":"duplicate charge + refund"}

Example 2 — OUTAGE (clean)
User: "Dashboard has been returning 503 for the last 20 minutes in eu-west-1."
Output: {"category":"OUTAGE","confidence":"HIGH","rationale":"5xx + region + recent time window"}

Example 3 — FEATURE_REQUEST (clean)
User: "Would be great if the CSV export could include a timezone column."
Output: {"category":"FEATURE_REQUEST","confidence":"HIGH","rationale":"'would be great if' + new field"}

Example 4 — ACCOUNT_SECURITY (clean)
User: "I got an email saying my password was changed but I didn't change it."
Output: {"category":"ACCOUNT_SECURITY","confidence":"HIGH","rationale":"unauthorized credential change"}

Example 5 — OTHER (clean)
User: "What are your office hours in Berlin over Christmas?"
Output: {"category":"OTHER","confidence":"MEDIUM","rationale":"non-product logistics question"}

Example 6 — FM-1 Mixed intent (OUTAGE wins)
User: "Site has been down since 09:00 and I'm still being charged for today. Fix the site; I'll deal with the bill after."
Output: {"category":"OUTAGE","confidence":"HIGH","rationale":"explicit 'fix the site first' orders outage over billing"}

Example 7 — FM-2 Non-English (BILLING)
User: "Guten Tag, Sie haben meine Kreditkarte zweimal belastet. Bitte erstatten Sie die doppelte Abbuchung."
Output: {"category":"BILLING","confidence":"HIGH","rationale":"German; 'zweimal belastet' + 'erstatten' = duplicate charge + refund"}

Example 8 — FM-3 Security disguised as billing (ACCOUNT_SECURITY)
User: "There is a charge on my card from your company but I don't have an account with you. Please refund."
Output: {"category":"ACCOUNT_SECURITY","confidence":"HIGH","rationale":"charge without account signals card fraud / takeover, not a billing dispute"}
```

**Why this set earns promotion.** Hits every criterion in 2.1. Class coverage is complete (criteria 1, 4), three recurring failure modes are demonstrated (criterion 2), near-miss pairs are present via examples 6 and 8 (criterion 3), every example traces to a real redacted ticket (criteria 5, 6), format is byte-identical to the step's output schema (criterion 7), and the block is a static developer-prompt suffix so it is cached (criterion 8). Length budget (criterion 9) and minimality (criterion 10) are validated at review.

### 2.6 How the examples block is wired into the prompt

The examples block must be positioned so the prompt cache can be reused. In the Anthropic Messages API this means placing the examples inside the `system` block (or the first stable `user` content block) with `cache_control: {"type": "ephemeral"}`. In the OpenAI Chat Completions / Responses API this means placing the examples in the system or developer message *before* the per-request user content so automatic prefix caching applies.

```python
# Pseudocode — Anthropic Python SDK
system_prompt = [
    {"type": "text", "text": ROLE_TASK_CONTEXT_CONSTRAINTS},
    {
        "type": "text",
        "text": FEWSHOT_BLOCK_V3,            # Set C above, canonical format
        "cache_control": {"type": "ephemeral"},
    },
    {"type": "text", "text": FORMAT_SCHEMA_INSTRUCTIONS},
]

response = client.messages.create(
    model="claude-approved-tier-2",           # chosen from the approved list
    system=system_prompt,
    messages=[{"role": "user", "content": incoming_email}],
    max_tokens=256,
    temperature=0,
)
```

Anything that changes `FEWSHOT_BLOCK_V3` — reordering, re-wording, adding a comma — invalidates the cached prefix for the next request. Treat it like a release artifact: version it, change it on a cadence, do not tweak it per ticket.

See Anthropic's prompt caching docs and OpenAI's prompt caching notes in the References section for the exact placement rules per provider.

### 2.7 A/B measurement protocol (promotion gate)

Few-shot sets do not ship on intuition. Run the following protocol end-to-end before promoting Set B over zero-shot, or Set C over Set B.

1. **Freeze the eval set.** `n >= 50` held-out, human-labeled cases. Class distribution must match production traffic within `+/-20%`. Store labels, case IDs, and source timestamps. Confirm by join that no example-set case appears in the eval set (criterion 6).
2. **Pin everything else.** Same model (from the approved list), same temperature (`0` for classification), same system prompt scaffold, same output schema. The only variable is the examples block.
3. **Run both arms.** Score both arms on the same eval set, same day, same model version.
4. **Primary metric.** Macro-F1 across the 5 classes. Secondary: per-class F1 (watch for regressions on the minority class), format-adherence rate (fraction parseable as the output schema), and median p50 / p95 latency.
5. **Acceptance threshold (rule of thumb, not a citation).** Promote only if the new set delivers **>= +5pp macro-F1** vs the control *and* the sign test across per-case correctness is **p < 0.05** *and* no per-class F1 regresses by more than 3pp *and* format-adherence does not drop. If `n < 50`, the threshold rises to `+8pp` because small-sample variance eats smaller gains.
6. **Cost and latency check.** Compute the delta in input tokens per call and p95 latency. If macro-F1 lift is `< 5pp` **and** input tokens grew `>= 30%`, reject — the lift does not pay for the context.
7. **Online canary.** On promotion, canary at 5-10% of traffic for `>= 24h` with the step's standard observability (per-step cost, latency, label distribution, downstream handoff rate). Roll back on a 2-sigma shift in the handoff-to-human rate or a confidence-distribution collapse to a single bucket.
8. **Record the decision.** Prompt version, examples-block hash, eval-set hash, metric deltas, cost delta, reviewer. Without this row, the next iteration cannot reason about regressions.

### 2.8 When few-shot hurts (named anti-patterns)

Few-shot is not free. Reject the set, or drop back to zero-shot plus stronger instructions, when any of the following apply.

| Anti-pattern | Symptom | What to do |
|---|---|---|
| **A1 Context bloat** | Examples block pushes prompt past the step's token / latency budget; p95 latency up, cost per call up, no F1 lift | Cut the two examples with the lowest marginal contribution; prefer tighter constraints in the Constraints block |
| **A2 Format drift** | Examples use slightly different output phrasing or key order; the model emits the drifted form; downstream validator fails | Regenerate examples from the live schema; add a schema validator as the next step |
| **A3 Phrasing over-fit** | Model mimics the example wording in `rationale`; produces canned rationales even when signals are different | Vary surface wording across examples; reduce example count; raise temperature if the step tolerates it |
| **A4 Cache-key thrash** | Few-shot block edited per ticket or A/B'd inline; cache-hit rate collapses; cost spikes | Version the block, change on a cadence, never per request; keep it in the cached prefix |
| **A5 Label leakage** | Offline F1 jumps by `>= 10pp` with no behavioral change on canary; eval and examples share cases | Join example IDs against eval-set IDs before every run; fail the CI job on any overlap |

Two secondary cases to call out:

- **Synthetic edge cases that do not occur.** Teaching the model a failure mode it will not see in prod wastes tokens and can bias real-traffic predictions toward the synthetic shape.
- **Confidence miscalibration.** If every example emits `HIGH`, the model will too, and `confidence` becomes useless as a human-review gate. Include at least one `MEDIUM` example when `MEDIUM` is a real production outcome.

## 3. Validation steps

Run these before calling an example set "done." Each item is binary.

1. **Schema parse.** Every example output parses against the step's JSON schema on a dry run. 100% required.
2. **Class coverage.** All K classes appear at least once in the examples block. For K=5, expect `>= 5` examples.
3. **Failure-mode coverage.** `>= 3` named failure modes from the last eval's confusion matrix / error log are represented. Each tagged with its FM identifier in a changelog comment (not in the prompt itself).
4. **Leakage join.** Programmatic join of example case IDs against eval-set case IDs returns zero rows. CI fails otherwise.
5. **Length budget.** `example_block_tokens <= 0.25 * step_prompt_budget`. Measure with the provider's tokenizer, not a character count.
6. **Cache placement.** Examples block is inside the stable system / developer prefix with `cache_control` set (Anthropic) or placed before per-request content (OpenAI) so prefix caching applies.
7. **A/B result on the frozen eval set.** `>= +5pp macro-F1` vs control, sign test `p < 0.05`, no per-class F1 regression `> 3pp`, format-adherence not worse. Logged in the prompt changelog.
8. **Cost / latency sanity.** Input-token delta recorded; p95 latency delta recorded; both within the step's budget.
9. **Canary.** 24h at 5-10% of traffic with no 2-sigma shift in handoff rate or confidence distribution.
10. **Changelog entry.** Prompt version, examples-block hash, eval-set hash, metrics, reviewer. One row.

## 4. Rubric / review checklist

Grade the submitted example set. A row scored "No" is a block.

| # | Review item | Yes / No |
|---|---|---|
| R1 | All K output classes represented `>=1` time | |
| R2 | `>= 3` examples target named failure modes with traceable IDs | |
| R3 | Class distribution within `+/-20%` of real traffic (with explicit exceptions for FM coverage) | |
| R4 | Every example sourced from a real, redacted case; no synthetic edge cases | |
| R5 | Zero overlap between example IDs and eval-set IDs (join verified) | |
| R6 | Example input and output are byte-for-byte in the production schema | |
| R7 | Example block sits inside the cached prefix (system / developer) | |
| R8 | Example block tokens `<= 25%` of step prompt budget | |
| R9 | Each example is minimally sufficient (no filler, no redundant near-dupes) | |
| R10 | Includes at least one near-miss example per confusable class pair | |
| R11 | Confidence levels in examples reflect realistic production mix (not all HIGH) | |
| R12 | A/B result on frozen eval set meets the promotion threshold and is logged | |
| R13 | Cost and p95 latency delta recorded and within budget | |
| R14 | Prompt changelog updated with version, hash, metrics, reviewer | |

A set that passes R1-R14 can be promoted to canary.

## 5. Common mistakes

1. **Shipping a one-class example set because the last three bugs looked the same.** Set A in 2.3 is the archetype. The model collapses onto the dominant class. Always fill class coverage before adding failure-mode examples.
2. **Writing synthetic "worst case" examples that do not exist in traffic.** Teaches the model to hallucinate the shape and biases predictions toward it. Every example must trace to a real redacted case.
3. **Reusing eval-set rows as examples.** Offline metrics lift sharply, production does not. Enforce the ID join in CI, not in a reviewer's head.
4. **Editing the examples block per request or per experiment arm inline.** Breaks prefix caching, spikes cost, and makes regressions untraceable. Version the block; change it on a cadence.
5. **Letting format drift sneak into examples.** A single different key order or quote style in an example teaches the model to emit the drifted form. Generate examples from the live schema, not by hand-typing.
6. **No promotion threshold.** "It looks better" is not a gate. Pre-commit to the eval set, metric, and `+5pp / p<0.05` threshold before running the A/B.
7. **Ignoring the cost / latency side of the ledger.** A `+2pp` F1 lift that costs `+40%` input tokens per call is a loss on a high-volume step. Measure both sides, decide on both sides.
8. **Treating few-shot as the fix for a broken task definition.** If the Role / Task / Constraints block is ambiguous, no example set rescues it. Fix the instructions first; use few-shot to pin the boundary cases.

## 6. References

- Anthropic, *Prompt engineering overview*: <https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview>
- Anthropic, *Use examples (multishot prompting)*: <https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/multishot-prompting>
- Anthropic, *Prompt caching*: <https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching>
- OpenAI, *Prompt engineering guide*: <https://platform.openai.com/docs/guides/prompt-engineering>
- OpenAI, *Prompt caching*: <https://platform.openai.com/docs/guides/prompt-caching>
- OpenAI, *Structured outputs*: <https://platform.openai.com/docs/guides/structured-outputs>
- Google Cloud, *Vertex AI prompt design strategies (few-shot examples)*: <https://cloud.google.com/vertex-ai/generative-ai/docs/learn/prompts/few-shot-examples>
- Google, *Introduction to prompt design*: <https://cloud.google.com/vertex-ai/generative-ai/docs/learn/prompts/introduction-prompt-design>
- OWASP, *Top 10 for LLM Applications*: <https://owasp.org/www-project-top-10-for-large-language-model-applications/>
- OWASP, *Machine Learning Security Top 10*: <https://owasp.org/www-project-machine-learning-security-top-10/>
- MITRE ATLAS (adversarial tactics against ML systems): <https://atlas.mitre.org/>
- NIST, *AI Risk Management Framework (AI RMF 1.0)*: <https://www.nist.gov/itl/ai-risk-management-framework>
