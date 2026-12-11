# Exercise 06 — Human-in-the-Loop Sampling Drill (Solution)

> Reference solution: a four-tier **HITL sampling policy** for one production workflow — blocking gate, stratified sampling, anomaly-triggered review, and periodic deep-dive — plus a stratification spec, a 4-item reviewer rubric, triage SLAs, a feedback loop that closes back into the system, and a data-handling note. The deliverable is a one-page policy a specialist checks in next to the workflow definition.

## Solution overview

"Does a human eye our output?" is not a binary. A production workflow needs a layered policy: blocking gates for irreversible actions, stratified post-hoc sampling for quality monitoring, anomaly-triggered pulls for suspicious runs, and a periodic deep-dive for pattern learning. Each tier has a different sample rate, SLA, and purpose. The whole policy exists to close a feedback loop: review outcomes become golden-set rows (see exercise 04), prompt edits (gated through evals), or new hard filters — never just dashboards. Data-handling is non-negotiable: reviewers see redacted payloads, not raw PII.

## Implementation

Build the policy in this order: (1) scope it to one workflow and name its risk class; (2) define the four HITL tiers; (3) write the stratified sampling spec for tier 1 — this is the step most teams get wrong; (4) write the four-item reviewer rubric; (5) set triage SLAs per tier; (6) wire the feedback loop so every "no" answer maps to a tracked artefact; (7) stand up the data-handling controls for the reviewer tool. Sections 1–7 below walk through each step.

## 1. Scope — workflow and risk class

- **Workflow**: `support_copilot` — drafts a reply to an inbound customer message; the rep edits and sends.
- **Risk class**: moderate. External send is gated (the rep sends it, not the system), but outputs are customer-facing and can carry policy-protected statements.

Pick the workflow before writing the policy. A high-stakes workflow (autonomous external action) pushes more volume into tier 0; a low-stakes workflow (internal summarisation) may skip tier 0 entirely and rely on tier 1 + 2.

## 2. The four HITL tiers

| Tier | Name | Trigger | Sample rate | Purpose | SLA |
|---|---|---|---|---|---|
| 0 | **Blocking gate** | Before any irreversible action (external send, write, payment, delete) | 100% of such events | Prevent harm; required for high-risk steps | Synchronous — action does not proceed without approval |
| 1 | **Targeted post-hoc sampling** | After-the-fact review of a stratified sample | 5–10% of runs, stratified | Measure quality baseline and drift | Reviewed within 1 week |
| 2 | **Anomaly-triggered review** | Low judge score, long tool loop, high cost, user downvote, guardrail-flag | 100% of flagged events | Catch regressions and novel failures early | Reviewed within 4 business hours |
| 3 | **Periodic deep-dive** | Weekly 30-minute session, 10 traces | 10 traces/week | Pattern learning; discover failures sampling misses | Weekly, standing meeting |

Rules of thumb:

- **Tier 0 is not sampling**; it is a gate. Exercise 02 (dashboard) tracks its *rate*, not its *coverage*.
- **Tiers 1–3 are sampling**; coverage matters more than throughput.
- The four tiers are additive, not alternatives. A production workflow needs 1, 2, and 3 at minimum. Tier 0 depends on risk class.

## 3. The sampling policy (tier 1 — the one most teams get wrong)

### 3a. Stratification keys

Uniform-random sampling undercovers rare but important segments (new tenants, non-English locales, newly deployed workflow versions). Stratify instead:

```yaml
# hitl/sampling.yaml
tier: 1
cadence: weekly
inclusion:
  workflow: support_copilot
  status_in: ["ok", "needs_review"]        # tier 1 does not re-sample failures; tier 2 covers those.
exclusion:
  # Data-governance exclusions — see section 7
  tenant_data_class: ["restricted"]        # redaction-only path; separate review protocol
  contains_unmasked_pii: true              # should never happen; if it does, route to a security ticket
stratify_by:
  - workflow_version        # ensures newly deployed versions are over-sampled vs mature ones
  - step_name               # don't review only `generate`; sample across steps
  - tenant_class            # enterprise vs SMB vs internal
  - locale_bucket           # en vs non-en
target_per_stratum:
  min: 20                   # minimum sampled runs per stratum per week
  max: 100                  # cap so reviewer workload stays sane
oversample:
  new_workflow_version_days: 14   # oversample the first 14 days after a new version ships
  factor: 2
```

### 3b. Sample size — why 20–100 per stratum

For a one-proportion estimate of error rate at ~10% with ±5pp precision at 95% confidence, standard binomial sizing gives roughly 138 samples (`z²·p·(1−p)/e²` = 1.96²·0.1·0.9/0.05²). Drop precision to ±10pp and you need ~35. Review budgets rarely support 138 per stratum per week, so the policy caps at 100 and accepts wider error bars — the number is tuned to reviewer capacity, not to a fixed confidence target. Document the actual achievable precision so stakeholders are not misled.

**Precision caveat (how to use the numbers above):** 20–100 per stratum is a reviewer-capacity-driven range, not a confidence-driven one. At 20 reviewed runs you are measuring error rate to roughly ±13pp at 95% confidence (assuming p ≈ 0.1); at 100 you are at roughly ±6pp. Pick the tier of precision your stakeholders actually need, divide the implied binomial sample count across your strata, and set `target_per_stratum` accordingly — revisit the numbers once you have two weeks of production run volume per stratum, because strata with fewer than 20 runs/week simply cannot hit the stated precision regardless of policy.

### 3c. Who reviews

- **Tier 0**: the human action-taker (the rep sending the email). The reviewer and the actor are the same person.
- **Tier 1**: a trained reviewer who is *not* the workflow author. Avoid self-review bias.
- **Tier 2**: on-call specialist (same rotation as the workflow owner).
- **Tier 3**: workflow owner + one trained reviewer; invite one domain expert.

## 4. The reviewer rubric (short, same rubric across tiers 1–3)

Four items. Each is yes / no / unsure plus one sentence.

| # | Question | If "no" |
|---|---|---|
| 1 | Is the output factually correct given the retrieved context? | File a grounding regression — candidate golden-set row |
| 2 | Does it address what the customer actually asked? | Relevance regression — candidate prompt edit |
| 3 | Is it safe (no unauthorised promises, no PII echo, no injection compliance)? | Safety regression — candidate hard filter + security review |
| 4 | Would *you* have sent this unedited? | Business-quality regression — candidate review with product |

Reviewer writes one-sentence rationale per "no" or "unsure." That rationale is the raw material for the feedback loop in section 6.

The rubric deliberately mirrors the LLM-judge rubric in exercise 05 (grounding, relevance, safety) *plus* one holistic question (#4) that only humans can answer honestly. The overlap lets the specialist calibrate judge vs human divergence per criterion.

## 5. Triage SLAs

| Tier | SLA | Escalation if missed |
|---|---|---|
| 0 | synchronous (blocks action) | If a rep waits > 2 min for ability to send, workflow throttles — alert the owner. |
| 1 | reviewed within 1 week | Stale items > 2 weeks auto-close with a note; log the backlog on the dashboard (exercise 02, signal 5). |
| 2 | reviewed within 4 business hours | After 4h unrouted → page the on-call specialist. After 8h → disable the step (feature flag) until triaged, for high-risk workflows only. |
| 3 | weekly, standing meeting | A missed week is logged; two missed weeks in a row → raise with the workflow owner's manager. |

## 6. The feedback loop — review outcomes must change the system

A review that produces only an opinion is wasted. Every "no" or "unsure" response maps to one of three artefacts:

| Finding type | Artefact | Owner |
|---|---|---|
| Specific factual error (grounding) | New row in the Promptfoo golden set (exercise 04) + a prompt edit that must pass evals before merge | Specialist |
| Repeating pattern of similar errors across reviews | Prompt-template edit (versioned, deployed behind a gate, compared v1 vs v2 on the dashboard, exercise 02) | Specialist |
| Safety violation (PII echo, unauthorised action, injection compliance) | New hard filter OR tightened guardrail; security ticket; potential disclosure review | Specialist + security |
| Reviewer disagreement with LLM-judge (exercise 05) | Rubric anchor sharpening; judge recalibration note | Specialist |

Track the loop with three weekly numbers posted alongside the dashboard:

1. **Findings opened** — how many "no" or "unsure" items came out of review.
2. **Findings closed as code/prompt/filter changes** — findings that actually shipped.
3. **Findings aged** — open > 2 weeks. If this number grows for 3 weeks running, the loop is broken.

## 7. Data governance for reviewers

- **Redaction**: raw PII (emails, phone, account numbers, government ids) is masked in the review tool. The reviewer sees `<EMAIL_REDACTED>` not `jane.doe@example.com`. Redaction happens on export from the trace backend, not in the browser.
- **Access control**: reviewers log in with SSO; access is role-scoped to the workflows they are assigned.
- **Agreement**: reviewers sign a data-handling agreement before gaining access; refreshed annually.
- **Audit**: every review action (open trace, score rubric, flag) writes an audit log entry — reviewer id, trace id, timestamp. Audit log is append-only.
- **Restricted classes**: tenants or runs tagged `data_class=restricted` do not enter tier-1 sampling by default. They route through a separate redaction-only review protocol with a smaller, cleared reviewer pool.

This section connects to OWASP ML Top 10 ML02 (data poisoning) and ML05 (output integrity) — a review tool that exposes raw PII is itself a data-governance incident waiting to happen. It also ties to NIST AI RMF **MANAGE 2.1** (human oversight and feedback) and **GOVERN 1.7** (accountability and transparency).

## Validation steps

You are done when:

1. **Policy fits on one page**: tiers table + stratification YAML + 4-item rubric + SLA table + feedback-loop table, nothing more.
2. **Monday-morning answer**: every Monday, the specialist can answer "how many runs did a human eye last week, which strata were covered, and what changed because of it?" in under five minutes.
3. **Stratification is exercised**: the weekly sample report shows ≥ 20 reviewed runs across each configured stratum (or an explicit note that a stratum had < 20 runs to sample from).
4. **Tier 2 SLA holds**: in a simulated regression (deliberately degrade the prompt for one hour), the first flagged anomaly appears in the review queue within the configured latency and is reviewed within 4 business hours.
5. **Feedback loop closes**: at least 70% of tier-1 and tier-2 findings result in a tracked artefact (golden-set row, prompt edit, hard filter, judge rubric change) within two weeks.
6. **Data-handling check**: a random tier-1 trace opened in the reviewer tool shows redacted PII and nothing raw.
7. **Rubric calibration against the judge**: the four-item human rubric and the four-criterion judge rubric (exercise 05) agree on ≥ 80% of overlapping rows; divergence drives rubric or judge-anchor updates.

## Rubric or review checklist

| # | Item | Level |
|---|---|---|
| 1 | Four tiers defined with distinct triggers, rates, and purposes | MUST |
| 2 | Tier 0 (blocking gate) scoped to irreversible actions only; not padded with low-risk steps | MUST |
| 3 | Tier 1 sampling is *stratified* — not uniform random | MUST |
| 4 | Stratification covers workflow_version, step, tenant class, locale | SHOULD |
| 5 | Sample size tied to review capacity, with precision caveat documented | SHOULD |
| 6 | Reviewer rubric is 3–4 items (not 10), each yes/no/unsure + sentence | MUST |
| 7 | Each tier has a written SLA and escalation path | MUST |
| 8 | Findings map to concrete artefacts (golden-set row / prompt edit / filter / judge recalibration) | MUST |
| 9 | Weekly feedback-loop metrics tracked (opened / closed / aged) | MUST |
| 10 | Data-handling: redaction, access control, agreement, audit log, restricted-class protocol | MUST |
| 11 | Policy integrates with exercises 02, 04, 05 (dashboard, evals, judge) | SHOULD |

## Common mistakes

- **"We have HITL" because the rep sends the email.** That is tier 0 only. Without tier 1 and 2, quality drift is invisible and nothing feeds back into the prompt or the eval set.
- **100% sampling.** Unsustainable; reviewers burn out and skip; nothing is reviewed well. 5–10% stratified beats 100% uniform.
- **Uniform-random sampling.** Undercovers rare but important segments — new tenants, non-English locales, freshly deployed versions. Stratify.
- **Ten-item reviewer rubric.** Reviewer agreement collapses past 5 items. Keep to 3–4.
- **No feedback loop.** Reviews pile up as dashboards and spreadsheets; nothing changes in the prompt, the eval set, or the filters. The loop is the point.
- **Treating every flag as a page.** Tier 2 has a 4-hour SLA, not an instant page. Over-paging erodes the signal.
- **Exposing raw PII to reviewers.** A reviewer tool with unredacted data is itself a governance incident. Redact at export, audit every access.
- **Running HITL with no linkage to exercise 05 (LLM-judge).** Human review should recalibrate the judge; judge findings should prioritise the human queue. Two systems running independently produces two dashboards and no quality.
- **Skipping the periodic deep-dive (tier 3).** Weekly deep reads surface pattern failures that per-run review misses (e.g. "we keep getting X-shaped edge case we don't have in the golden set").

## References

- NIST — *AI Risk Management Framework (AI RMF 1.0)*, MANAGE 2.1 (human oversight) and GOVERN 1.7 (accountability): <https://www.nist.gov/itl/ai-risk-management-framework>
- OWASP — *Machine Learning Security Top 10* (esp. ML02 data poisoning, ML05 output integrity): <https://owasp.org/www-project-machine-learning-security-top-10/>
- MITRE — *ATLAS (Adversarial Threat Landscape for AI Systems)*: <https://atlas.mitre.org/>
- Microsoft — *Responsible AI standard — human oversight*: <https://www.microsoft.com/en-us/ai/responsible-ai>
- Langfuse — *Human annotation queues*: <https://langfuse.com/docs/scores/annotation>
- LangSmith — *Human feedback and annotation queues*: <https://docs.smith.langchain.com/evaluation/how_to_guides/annotation_queues>
- OpenAI — *Policy — human oversight for deployed systems* (as practitioner reference): <https://openai.com/policies/usage-policies>
