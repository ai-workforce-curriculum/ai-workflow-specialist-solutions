# Exercise 03 — OKR / KPI Alignment Drill (Solution)

> Reference solution: a five-step procedure that attaches a proposed AI workflow to an **existing company Key Result** — or defers the workflow. The specialist does not invent a KR to fit the workflow. If no existing KR fits, the workflow is premature.

## 1. Solution overview

Workflows that cannot name the Key Result they move usually do not move one. This solution gives the specialist a classifier — **aligned**, **loosely coupled**, or **unaligned** — reached by a five-step procedure (section 2.2). Aligned workflows get funded with the KR owner co-signing. Loosely coupled workflows run as a learning pilot, cost-capped, with no KR claim. Unaligned workflows defer to the next OKR cycle. The KPI companion table (section 2.4) tracks steady-state operational health once the workflow ships; KPIs are *not* KRs. The governance framing follows the OKR tradition popularized by Andy Grove (Intel) and John Doerr (*Measure What Matters*): objectives are aspirational and time-boxed, key results are numeric and verifiable.

## 2. Worked answer or implementation

### 2.1 Definitions pinned

- **Objective (O)** — a short, qualitative statement of the outcome the team cares about this quarter (or occasionally this year). Not measurable on its own. Example: *"Reduce sales rep ramp time."*
- **Key Result (KR)** — a numeric, time-boxed outcome that proves the Objective moved. Typically 3–5 per Objective. Example: *"Reduce median rep ramp from 60 days to 30 days by end of Q1."*
- **KPI** — a steady-state operational indicator the team watches continuously. Not aspirational; not time-boxed. Example: *"% of new reps completing onboarding playbook in week 1."*
- **Practical difference:** Change a KR to change the quarter. Change a KPI only when the operational model itself changes.
- **Leading vs lagging:** A KPI that moves *before* a KR moves is a *leading indicator*; a KPI that moves *after* is a *lagging indicator*. Leading indicators are what the workflow owner watches daily.

Reference: Andy Grove, *High Output Management*; John Doerr, *Measure What Matters*. Cited as source tradition — no URL required.

### 2.2 The five-step alignment procedure

Run on every proposed workflow. Stop at the first blocking answer.

1. **Name the workflow in one sentence.** If the sentence contains two "ands," split into two workflows.
2. **Find the candidate KR.** Pull the current quarter's published OKRs. Look for a KR that is (a) numeric, (b) this quarter, (c) owned by a named person. If no such KR exists, go to step 5.
3. **Check whether the workflow's output moves THAT KR's numerator or denominator.** Trace the math. "Draft X in Y minutes" does not move "reduce median first-response time" unless X = reply and Y reduces response time. If the trace is handwavy, go to step 5.
4. **Estimate the magnitude.** Baseline × expected delta × adoption rate. Compare against the KR's remaining gap. If the workflow contributes ≤ 10% of the gap, it is **loosely coupled** — still worth running as a learning pilot, but do not claim the KR. If the workflow contributes > 10% of the gap, it is **aligned** — the KR owner must co-sign.
5. **Classify and route:**
   - **Aligned** — fund. KR owner co-signs the business case (mod-111 ex-02). Report against this KR in the quarterly review (mod-111 ex-05).
   - **Loosely coupled** — run as a learning pilot. Cost cap. KPI tracking only. No KR claim.
   - **Unaligned** — defer to next OKR cycle. Document the mismatch; revisit when OKRs refresh.

### 2.3 Worked example

**Objective (illustrative):** *"Reduce sales rep ramp time to 30 days."*

**Candidate KRs (illustrative):**

| KR id | Statement | Owner | Current / Target |
|---|---|---|---|
| KR-1 | Reduce median rep ramp from 60 days to 30 days by end of Q1. | VP Sales | 60 → 30 days |
| KR-2 | Increase % of new reps completing onboarding playbook in week 1 from 55% to 90%. | Sales Enablement Lead | 55% → 90% |
| KR-3 | Reduce support escalations caused by new-rep errors by 40%. | VP Support (co-owned) | n → 0.6n |

**Proposed workflow:** *"Auto-generate a personalized onboarding playbook from each new rep's CRM assignment, prior experience notes, and account mix."*

**Procedure:**

1. Name — one sentence, single action. OK.
2. Candidate KR — three exist. Numeric and this-quarter. OK.
3. Does the workflow move each KR's math?
   - **KR-1 (ramp time):** The playbook is one input to ramp time; the ramp itself has many inputs (manager coaching, pipeline quality, product knowledge). Partial move — plausible but indirect.
   - **KR-2 (playbook completion in week 1):** Yes — directly. Personalized playbooks are read; generic playbooks are skipped. Completion rate is exactly the metric.
   - **KR-3 (support escalations):** No — this is a lagging consequence of ramp, not a thing the playbook moves on its own. Unaligned to KR-3.
4. Magnitude — the playbook completion KR has a 35-percentage-point gap (55% → 90%). Even a 15 pp lift from personalized playbooks moves ~43% of the gap. **Aligned** to KR-2. KR-1 is loosely coupled (contributes a slice of ramp improvement, not most of it). KR-3 is unaligned.
5. Route: **Aligned to KR-2; loosely coupled to KR-1; unaligned to KR-3.** KR-2 owner (Sales Enablement Lead) co-signs the business case. Report movement on KR-2 in quarterly review. Do not claim credit for KR-1 unless week-1 playbook completion demonstrably drives ramp down, and only with additional measurement.

**Result recorded on the business case:**

```
KR tie:         KR-2 (owner: Sales Enablement Lead; co-signed 2026-12-10)
Loose tie:      KR-1 (owner: VP Sales; informational only)
Not tied to:    KR-3
Magnitude:      expected +15 pp on KR-2 (90% CI [+8, +22]; assumption: 70% adoption)
Assumptions:    (a) week-1 completion is causally driven by relevance, not length;
                (b) adoption reaches 70% given enablement plan (reference mod-112);
                (c) no quality regression on playbook content (reference mod-108 ex-04).
```

### 2.4 KPI companion table — once the workflow ships

| KPI | What it signals | Where to read it | Leading or lagging |
|---|---|---|---|
| Playbooks generated per week | Throughput | Trace counter (mod-108 ex-01) | Leading |
| % of new reps who opened the playbook | Adoption | Product analytics or doc telemetry | Leading |
| Median time-to-first-read of playbook | Workflow latency + rep onboarding tempo | Workflow trace + doc telemetry | Leading |
| Playbook quality score on a golden set | Output quality | Golden-set eval (mod-108 ex-04) | Leading |
| Cost per playbook ($/run) | Economic health | Cost attribution dashboard (mod-108 ex-03) | Leading |
| Week-1 playbook completion rate (KR-2 numerator) | KR progress | Enablement platform | Lagging (quarter-aggregated) |

KPIs are watched **daily to weekly** by the workflow owner. The KR is watched at quarter close by leadership. The leading KPIs tell the owner whether the KR is likely to move before the quarter ends.

### 2.5 Decision matrix

| Classification | Fund? | KR claim? | Cost cap | Reporting | Review cadence |
|---|---|---|---|---|---|
| Aligned | Yes | Yes, with KR owner co-sign | Monthly run cost budgeted in the business case | KR in quarterly review (mod-111 ex-05); KPIs weekly | Monthly |
| Loosely coupled | Yes (pilot) | No | Hard pilot cap in business case | KPIs weekly; no KR claim | 6–8 week pilot gate |
| Unaligned | No | n/a | n/a | n/a | Revisit next OKR cycle |

### 2.6 Leading vs lagging indicators — practical rules

- **KRs are usually lagging.** They crystallize at quarter close; by the time they move, the quarter is almost over.
- **Workflow owners live in the leading KPIs.** Adoption, run volume, quality scores, latency — these move in the first week and tell the owner whether to adjust prompts, retrieval, or training (reference mod-105 for prompts, mod-106 for RAG, mod-112 for enablement).
- **Never make a leading KPI the headline.** Vanity metrics ("playbooks generated per week") look like progress even when no KR moves. Tie leading KPIs to the KR explicitly: *"Adoption at 72% is on track to produce +15 pp on KR-2 by quarter end; if adoption stalls below 55% by week 4, we will escalate to the enablement lead."*
- **If leading KPIs are green but the KR is red,** the workflow is doing its job but the KR is driven by something else. Record this cleanly in the quarterly ROI review (mod-111 ex-05) and treat it as a *pivot* candidate, not a *retire*.

### 2.7 Failure modes to watch for

| Failure mode | Looks like | What's actually happening | Correction |
|---|---|---|---|
| KR of convenience | Any KR that sounds related gets picked | The workflow's output does not move the KR's math | Run step 3 honestly; downgrade to loosely coupled |
| Vanity metric | KPIs are green, KR is flat | Leading indicators moved but the business outcome did not | Keep KR primary; pivot or retire at quarterly review |
| Everyone claims this KR | Three workflows claim +10 pp each on the same 35-pp gap | Double counting | The KR owner reconciles; each contributor attributes a slice, no claim exceeds the gap |
| Brand-new KR to fit the workflow | A KR appears mid-quarter that happens to match the workflow's outputs | OKRs rewritten to flatter the project | OKRs do not move mid-cycle. Defer the workflow or classify as loosely coupled |
| Claiming a leading KPI as a KR | "We moved adoption by 30%" reported as a KR | KPI inflated into a KR | KPI stays KPI; the KR is the lagging outcome |

## 3. Validation steps

An alignment claim is ready to put in the business case when:

1. The workflow is named in one sentence; no compound verbs.
2. The candidate KR is **numeric**, **this quarter**, and has a **named owner** who has **co-signed**.
3. The workflow's output is traceable to the KR's **numerator or denominator**, written out explicitly in math.
4. Magnitude estimate names baseline, delta, adoption rate, and compares to the KR's remaining gap.
5. Classification is one of `aligned`, `loosely coupled`, `unaligned` — not "sort of."
6. For aligned: KR owner's co-sign date is recorded.
7. For loosely coupled: pilot cap and pilot gate date are recorded.
8. For unaligned: documented reason and the OKR cycle in which to revisit.
9. KPI companion table (section 2.4) has 3–5 rows, each pointing at a real data source (reference mod-108 for instrumentation).

## 4. Rubric or review checklist

| Criterion | Pass | Fail |
|---|---|---|
| One-sentence workflow name | Single action verb | "Draft reply AND classify AND ..." |
| Candidate KR is real | Published OKR this quarter, numeric, owned | Invented or next-quarter |
| Math trace from output to KR | Named numerator/denominator effect | Handwavy "will help with X" |
| Magnitude vs gap | Expected contribution / KR gap stated | No comparison |
| Classification explicit | aligned / loosely coupled / unaligned | "It aligns" |
| KR owner co-sign (if aligned) | Named + dated | Missing |
| KPI table | 3–5 KPIs, data sources named | KPIs listed without sources |
| Leading indicators flagged | Which KPIs move first, and the threshold that triggers escalation | KPIs mixed with KR |

**Minimum bar for "aligned" classification:** KR is this-quarter + numeric + owner co-signed + math trace written + magnitude ≥ 10% of KR gap.

## 5. Common mistakes

- **Claiming an output metric is a KR.** "Drafts generated per week" is throughput, not an outcome. Keep KR primary.
- **Attaching to a KR without the owner's sign-off.** The KR owner is the one who will be measured on it at quarter close. If they have not co-signed, the claim is unilateral and will be rejected at the quarterly review.
- **Writing a brand-new KR to fit the workflow.** OKRs do not move mid-cycle. If the only available KR is a strained fit, the workflow is probably premature — defer.
- **Letting leading-indicator KPIs become the whole story.** A green adoption number and a flat KR means the workflow is being used but is not moving the outcome. The next-quarter decision is pivot, not scale.
- **Double counting.** Three workflows cannot each claim +10 pp on the same 35-pp gap unless they move distinct components. The KR owner reconciles contributions; the sum cannot exceed the gap.
- **Tying to a trailing-indicator KPI only.** Lagging indicators move too late to adjust mid-quarter. Pair them with leading KPIs that the workflow owner can act on week to week.
- **Treating the KR as the finish line.** The KR is *the* evidence of outcome movement, but it is not a certificate of safety or quality. Pair with mod-108 (eval), mod-109 (guardrails), and mod-112 (adoption) before celebrating.
- **Forgetting to revisit "unaligned" workflows.** A workflow deferred for lack of KR fit is not dead — it is parked. Put the revisit date on the backlog so it gets re-scored when OKRs refresh.

## 6. References

- Andy Grove, *High Output Management* — origin of the OKR discipline at Intel. Cited as background; no URL.
- John Doerr, *Measure What Matters* — practitioner guide to OKRs across multiple industries. Cited as background; no URL.
- NIST AI Risk Management Framework (AI RMF 1.0), **GOVERN** function — the KR-owner co-sign requirement is an instance of named accountability: <https://www.nist.gov/itl/ai-risk-management-framework>
- NIST AI RMF **MEASURE** function — pairs with the KPI companion table (continuous measurement).
- mod-108 exercises 01 (traces), 03 (cost), 04 (eval), 06 (HITL) — data sources for the KPI table.
- mod-111 exercise-01 — baseline for magnitude estimates.
- mod-111 exercise-02 — business case where the aligned KR is co-signed.
- mod-111 exercise-05 — quarterly ROI review that trues up the KR claim.
- mod-112 — enablement practices that drive the adoption KPIs.
