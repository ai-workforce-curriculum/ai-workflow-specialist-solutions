# Exercise 05 — Model Tier Selection And Cost Table (Solution)

> Reference solution. Build a tier-selection framework that picks the cheapest model that passes the eval SLA,
> documents capability floors, and layers governance on top. Pricing figures are left as placeholders — the
> learner is expected to research current numbers at build time, not trust a stale table.

## Overview

Workflow steps are not uniform. A routing classifier that runs 50k times a day and a once-per-case legal draft
have wildly different latency, cost, and reasoning profiles. Picking one "house model" for every step either
burns budget on trivial calls or caps quality on the hard ones. The AI Workflow Specialist owns step-level
model-tier choice within an approved list, and must be able to defend it with numbers.

The rubric is simple and asymmetric: start at the cheapest tier that passes your evals, promote up only when
quality regresses, and never downgrade without a shadow-eval and a re-cutover. Governance (approved vendors,
residency, training opt-out, PII class) intersects every choice. Batch APIs are the escape hatch for
non-latency-sensitive volume.

---

## 1. The Three Generic Tiers

Every major provider ships roughly three tiers. Names change; the shape does not.

| Tier               | Role                              | Example model names (illustrative)                     | Typical use                                                         |
|--------------------|-----------------------------------|--------------------------------------------------------|---------------------------------------------------------------------|
| Frontier           | Best reasoning, highest cost      | `claude-opus-4`, GPT-4-class top-end                   | Multi-step agent reasoning, hard code gen, legal/medical drafting   |
| Balanced           | Workhorse, good quality/cost      | `claude-sonnet-4-5`, `gpt-4o`                          | Drafting, long-form summarization, moderate tool use                |
| Cheap / fast       | High-volume, low-latency          | `claude-haiku-4-5`, `gpt-4o-mini`                      | Classification, extraction, routing, simple summarization           |

Rules of thumb (verify per step with your own evals):

- Latency: cheap tier is often 2-5x faster end-to-end than frontier on short completions.
- Cost spread between cheap and frontier is roughly an order of magnitude or more per token — not a 20%
  difference. This is why defaulting to frontier is a budget mistake, not a rounding error.
- Capability floors differ: not every tier ships the same structured-output guarantees, vision support,
  function-calling quality, or context window. Check provider docs per model.

Confirm current tier naming, context windows, and feature parity at
https://platform.openai.com/docs/models and https://docs.anthropic.com/en/docs/about-claude/models
before publishing the final selection — model lineups rotate on a quarterly cadence.

---

## 2. Selection Rubric

The default is NOT "pick the best model we have access to." The default is the opposite.

**Core rule: START at the CHEAPEST approved tier that clears the capability floor. Promote only on
eval failure. Downgrade is a one-way door that requires re-eval.**

Decision order for a new workflow step:

1. Write the step's capability floor first (see section 5). This filters the tier list before any cost math.
2. Intersect with the governance-approved model list (section 6). Non-approved tiers are not candidates,
   regardless of price.
3. Pick the cheapest surviving tier.
4. Build the golden-set eval (covered in mod-105). Run it.
5. If the cheap tier passes the SLA, ship it. Instrument cost + latency + pass-rate.
6. If it fails, promote one tier. Re-run eval. Repeat.
7. Record the decision + evidence in the step's model card / ADR. No silent swaps later.

Pseudo-code for the selection loop:

```
candidates = approved_models \ models_below_capability_floor(step)
sort candidates by $/1M tokens ascending
for model in candidates:
    score = run_golden_eval(step, model)
    if score >= sla and p95_latency(model) <= latency_target:
        return model
raise "no approved model meets SLA — escalate to governance for exception or revise step design"
```

If the loop exhausts without a pass, do NOT quietly pick the frontier. Escalate: either widen the approved
list (governance change) or redesign the step (split prompt, add retrieval, add a cheap pre-classifier).

---

## Implementation — Worked Cost Table For Six Archetypes

Columns:

- archetype — the pattern the step belongs to
- default tier — starting point before eval
- tok_in / call — order-of-magnitude input tokens per call (verify with your traces)
- tok_out / call — order-of-magnitude output tokens per call
- calls / day — illustrative volume
- $/day shape — the formula, not a hardcoded number
- latency target — p95 envelope the UX needs
- capability floor — the minimum feature set the step requires

| Archetype             | Default tier | tok_in / call | tok_out / call | calls / day | $/day shape                                                         | Latency target (p95) | Capability floor                                      |
|-----------------------|--------------|---------------|----------------|-------------|---------------------------------------------------------------------|----------------------|-------------------------------------------------------|
| Classification        | Cheap        | 500           | 20             | 50,000      | `(500 * 50k / 1M) * $in + (20 * 50k / 1M) * $out`                   | < 1 s                | Structured output (enum / JSON schema)                |
| Extraction            | Cheap        | 2,000         | 300            | 10,000      | `(2k * 10k / 1M) * $in + (300 * 10k / 1M) * $out`                   | < 2 s                | Strict JSON schema, long-ish context                  |
| Summarization         | Cheap/Balanced | 6,000       | 400            | 5,000       | `(6k * 5k / 1M) * $in + (400 * 5k / 1M) * $out`                     | < 3 s                | Long context window, faithful summary                 |
| Drafting (email/memo) | Balanced     | 1,500         | 800            | 2,000       | `(1.5k * 2k / 1M) * $in + (800 * 2k / 1M) * $out`                   | < 4 s                | Tone control, moderate reasoning                      |
| Agent reasoning       | Frontier     | 4,000         | 1,000          | 500         | `(4k * 500 / 1M) * $in + (1k * 500 / 1M) * $out` per agent turn, x turns | < 10 s per turn      | Reliable tool use, multi-step planning, JSON tools    |
| Code generation       | Frontier     | 3,000         | 1,200          | 1,000       | `(3k * 1k / 1M) * $in + (1.2k * 1k / 1M) * $out`                    | < 8 s                | Strong code reasoning, instruction-following          |

General pricing formula (plug in numbers at research time):

```
cost_per_call = (tokens_in  / 1_000_000) * price_in_per_1M
              + (tokens_out / 1_000_000) * price_out_per_1M
daily_cost    = cost_per_call * calls_per_day
```

Pull current pricing from https://openai.com/api/pricing/ and
https://docs.anthropic.com/en/docs/about-claude/models at review time. Fill in
`price_in_per_1M` and `price_out_per_1M` for each tier used above. Pricing changes
frequently; do NOT hardcode a figure that will be stale next quarter.

### Illustrative worked scenario (one row, one tier)

Scenario: classification step, cheap tier (e.g. `claude-haiku-4-5` or `gpt-4o-mini`), 50k calls/day,
500 tokens in, 20 tokens out.

```
tokens_in_per_day  = 500 * 50,000 = 25,000,000  = 25 M
tokens_out_per_day = 20  * 50,000 =  1,000,000  = 1 M

daily_cost = 25 * $PRICE_IN_PER_1M + 1 * $PRICE_OUT_PER_1M
```

Substitute `$PRICE_IN_PER_1M` and `$PRICE_OUT_PER_1M` for the chosen cheap-tier model
from the official pricing page before using this number in a budget. The point here is
the SHAPE of the math, not a dollar figure.

Compare that against the same volume on a frontier tier — in practice the ratio is an order of magnitude
or more. For a 50k-call/day step, that is the difference between a rounding error and a line item that
shows up on the FinOps dashboard.

---

## 4. Promotion / Demotion Rules

These rules belong in the step's runbook and in CI, not in anyone's head.

### Promote one tier when

- Golden-set pass rate drops more than 5 points below the SLA for two consecutive eval runs.
- A new failure mode appears that the cheap tier cannot handle after prompt iteration (prompt
  changes must be tried first; promotion is not the first lever).
- Downstream human-review rework rate on the step crosses the agreed threshold.
- The step adds a new capability requirement (vision, longer context, tool use) that the current
  tier does not reliably support.

### Demote one tier (one-way door) when

- Pass rate on frontier is well above SLA (e.g. >> SLA by a comfortable margin) AND
- A shadow-eval against the next-cheaper tier passes SLA on the same golden set AND
- A dark-ship / canary period at low traffic shows no regression on production inputs AND
- Cost delta justifies the operational churn.

### Hard rules

- **Any tier change requires a re-eval before cutover. No silent model swaps.**
- Changes go through the same change-management path as code: PR, review, model card update, ADR.
- Rollback plan must be written before the swap, not after the incident.
- If the provider deprecates the current model, the replacement is a tier change — re-eval, don't
  trust vendor "drop-in" claims.

---

## 5. Capability Floors — Pick Before You Price

Pricing is pointless if the tier can't do the job. Document the floor first.

Per-step capability checklist:

- Structured output: does the tier reliably honor a strict JSON schema / tool call? Cheap tiers
  are usually fine for simple schemas; complex nested schemas may need balanced.
- Function / tool calling: does the tier support parallel tool calls, forced tool choice, and the
  tool-call accuracy your workflow needs?
- Vision / multimodal: not every tier in every family ships vision. Check per model.
- Context window: does the tier's context window cover your worst-case input (RAG chunks, long
  docs)? Watch for provider-specific caps and output-token limits.
- Reasoning depth: does the step need genuine multi-step planning? Classification does not.
  Agent orchestration does.
- Determinism knobs: temperature, top-p, seed support if you need reproducibility.
- Safety / refusal behavior: does the tier's refusal profile match your domain (e.g. medical,
  legal, financial language)?
- Language coverage: non-English quality can drop sharply at the cheap tier for some languages.

Floor-first filter:

```
tier_candidates = [t for t in approved_tiers if t.supports(step.required_capabilities)]
```

Only then run the cost rubric against the survivors.

Verify current capability support (structured outputs, vision, tool use, context window,
output cap) per model at https://platform.openai.com/docs/models and
https://docs.anthropic.com/en/docs/about-claude/models before locking the floor-first
filter for any production step.

---

## 6. Governance Overlay

Tier choice is always INTERSECTED with governance. The cheapest tier is irrelevant if the vendor
isn't approved for the data class.

Governance dimensions that gate model selection:

- **Approved-vendor list**: which providers and which specific models are cleared. Not
  "all of OpenAI"; usually a named model set.
- **Data residency**: EU-only, US-only, in-region endpoints. A tier may not be offered in
  every region.
- **Data-training opt-out**: enterprise/API tiers must have training-on-your-data disabled by
  contract. Confirm per provider.
- **PII / sensitive category constraints**: some data classes (PHI, payment data, regulated
  personal data) may only move through specific endpoints or specific tiers.
- **Logging / retention**: zero-retention variants may only be available on some tiers.
- **Red-team / safety sign-off**: new models often require a documented eval + sign-off before
  entering the approved list.
- **Audit trail**: every production call needs model name + version captured for later audit.

Governance intersect flow:

```
allowed = governance.approved_models(data_class = step.data_class,
                                     region     = step.region)
tier_candidates = tier_candidates ∩ allowed
```

Align this with NIST AI RMF functions (Govern, Map, Measure, Manage). The approved-model list is
the Govern artifact that makes Measure (evals) and Manage (promotion/demotion) possible. See the
References section.

---

## 7. When NOT To Use A Frontier Model — Checklist

Default these to the cheap tier unless eval proves otherwise:

- [ ] Batch extraction over a strict schema (invoice fields, form fields, entity extraction).
- [ ] Routing / intent classification with a bounded label set.
- [ ] Short-form summarization of well-structured inputs (tickets, logs, call transcripts).
- [ ] Deterministic transformation (translate, reformat, re-tag, redact).
- [ ] High-volume moderation / triage steps.
- [ ] Simple Q&A over a single retrieved chunk.
- [ ] Any step whose "correct" answer space is small and enumerable.

Signs you DO need the frontier tier (promote):

- [ ] Multi-hop reasoning across multiple retrieved sources.
- [ ] Open-ended drafting with high stylistic bar (exec comms, legal, medical).
- [ ] Agent loops with many tool calls where small reasoning errors compound.
- [ ] Code generation against a large unfamiliar codebase.
- [ ] Ambiguous inputs where the model must ask for clarification.

---

## 8. Batch APIs — The Overnight Cost Lever

For workflows that are NOT latency-sensitive, batch APIs are the biggest single cost lever after
tier choice.

- **OpenAI Batch API**: submit a JSONL of requests, results back within a provider-defined SLA
  window (e.g. up to ~24 hours), at a discounted rate versus synchronous calls.
- **Anthropic Message Batches**: analogous — submit many messages, get results back
  asynchronously, at a discount versus the sync endpoint.

When batch fits:

- Nightly extraction over a day's documents.
- Weekly summarization of all closed tickets.
- Backfills: re-processing historical data under a new prompt or schema.
- Offline eval sweeps.
- Any step whose consumer is a scheduled job, not a user request.

When batch does NOT fit:

- Interactive UI steps.
- Agent reasoning turns inside a running conversation.
- Any step on a human-wait path.

Design pattern:

- Split your workflow DAG into "online" steps (synchronous, latency-bound) and "offline" steps
  (batchable). Route offline steps through the batch endpoint. Keep the same prompt + eval
  harness so quality doesn't silently drift between sync and batch.
- Capture `batch_id`, submission time, completion time, and per-request status for observability.
- Build a fallback: if a batch job misses its window, fail over to sync at the same tier (not a
  higher tier — don't let a scheduling miss become a cost incident).

Pull current batch discount percentages, SLA windows, and request/file-size limits from
https://platform.openai.com/docs/guides/batch and
https://docs.anthropic.com/en/docs/build-with-claude/batch-processing at review time.
Discounts and queue SLAs change independently of the sync-tier pricing.

---

## Validation

A learner's deliverable passes if all of the following are true:

- [ ] Three tiers are defined with role, example models, and typical use.
- [ ] The selection rubric starts at the cheapest tier and promotes on eval failure, not vibes.
- [ ] The cost table covers at least the six archetypes (classification, extraction, drafting,
      summarization, agent reasoning, code generation).
- [ ] Each row has tok_in, tok_out, calls/day, a $/day formula (not a hardcoded figure), a latency
      target, and a capability floor.
- [ ] Pricing numbers are either absent or wrapped in a clearly marked placeholder that links to the provider pricing page.
- [ ] Promotion AND demotion rules are explicit, and demotion requires re-eval + shadow-eval.
- [ ] Capability floors are documented BEFORE tier selection, not after.
- [ ] Governance overlay names at least: approved-model list, residency, training opt-out, PII.
- [ ] "When NOT to use frontier" checklist is present and concrete.
- [ ] Batch API section distinguishes online vs offline steps and names both providers.
- [ ] No invented benchmark numbers, no hardcoded dollar figures presented as authoritative.

---

## Rubric

| Criterion                                              | Weight | What "good" looks like                                                                 |
|--------------------------------------------------------|--------|----------------------------------------------------------------------------------------|
| Tier model is clear and provider-agnostic              | 10%    | Three tiers defined generically, with illustrative model names                         |
| Selection rubric defaults to cheapest-that-passes      | 20%    | Loop is explicit; promotion on eval failure; no silent swaps                           |
| Cost table covers all six archetypes                   | 15%    | All rows present with tok counts, volume, formula, latency, capability floor           |
| Cost math is shape-first, not hardcoded prices         | 10%    | Uses placeholders linked to provider pricing pages; pricing shape is correct           |
| Promotion / demotion rules are operational             | 15%    | Thresholds, shadow-eval, re-eval before cutover, rollback plan                         |
| Capability floor precedes tier choice                  | 10%    | Documented filter step before cost comparison                                          |
| Governance overlay is concrete                         | 10%    | Approved list, residency, training opt-out, PII category, audit trail                  |
| Batch API guidance                                     | 5%     | Online vs offline split, fallback behavior, both providers named                       |
| No invented facts                                      | 5%     | References link to primary sources; no fabricated benchmarks or dollar figures         |

---

## Common Mistakes

1. **Defaulting every step to the frontier model.** The cost spread is an order of magnitude; this
   is the single biggest budget mistake in production workflow automation.
2. **Picking the tier before writing the capability floor.** You end up pricing a tier that can't
   ship structured output, or can't do vision, and then re-doing the whole analysis.
3. **Silent model swaps.** Changing the model without a re-eval invalidates every prior quality
   signal. Treat model version as part of the contract.
4. **Hardcoding dollar figures in docs.** Provider pricing changes. Stale numbers become
   authoritative-looking fiction. Use placeholders that link to the provider pricing page instead.
5. **Ignoring governance until late.** Picking the cheapest tier only to find it's not on the
   approved vendor list for your data class wastes the whole exercise.
6. **Treating demotion like promotion.** Downgrades need shadow-eval and canary. Promotions can
   be shipped faster because they're the safer direction on quality.
7. **Skipping batch for offline steps.** Running a nightly backfill through the synchronous
   endpoint at frontier prices is a classic FinOps finding.
8. **No audit trail of model version.** When a regression lands, you need to know which exact
   model + version produced which output. Log it on every call.

---

## References

Primary sources (verify at build time; pricing and model lists change frequently):

- OpenAI API pricing — https://openai.com/api/pricing/
- OpenAI models catalog — https://platform.openai.com/docs/models
- OpenAI Batch API guide — https://platform.openai.com/docs/guides/batch
- Anthropic models overview — https://docs.anthropic.com/en/docs/about-claude/models
- Anthropic Message Batches — https://docs.anthropic.com/en/docs/build-with-claude/batch-processing
- NIST AI Risk Management Framework — https://www.nist.gov/itl/ai-risk-management-framework

Related internal modules:

- mod-105 — Evaluation harness and golden sets (the gate that gives the rubric teeth).
- mod-106 — Observability and cost attribution (how you detect over-serving and regressions).
- mod-108 — Governance, approved-vendor process, and data-class policy.
