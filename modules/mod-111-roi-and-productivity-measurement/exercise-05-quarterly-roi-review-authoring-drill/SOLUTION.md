# Exercise 05 — Quarterly ROI Review Authoring Drill (Solution)

> Reference solution: a short memo (or slide deck) that reviews **every shipped AI workflow this quarter** — point estimate with CI, run cost, KR movement with owner co-sign, safety incidents, and one of four decisions: **scale / sustain / pivot / retire**. Leadership reads it in ten minutes.

## 1. Solution overview

A portfolio of AI workflows is managed the same way a portfolio of bets is managed: review each on a cadence, decide what scales, what pivots, what dies, and move on. This solution gives the specialist a one-page-per-workflow memo template (section 2.1), a scale / sustain / pivot / retire rubric (section 2.3), a portfolio view that treats retirements as evidence of honest experimentation (section 2.4), a three-sentence leadership-facing narrative (section 2.5), and governance crosslinks for who signs what and how retired workflows are archived (section 2.6). Two illustrative worked examples (section 2.2) — one "scale" and one "retire" — demonstrate the voice. Framing anchor: NIST AI RMF **GOVERN** and **MANAGE** functions — decisions have named owners, retirement is a first-class lifecycle step, and risk is documented across the life of the system.

## 2. Worked answer or implementation

### 2.1 The per-workflow memo template

One page per workflow at most. Fields in order:

```
# Quarterly ROI Review — <Workflow name> — Q<N> <YYYY>
Author: <specialist name>              Review date: <YYYY-MM-DD>
Owner: <workflow owner, name/role>     KR owner (if aligned): <name/role>

1. In scope for this quarter?
   Yes if shipped to production before QN start. Otherwise, pilot-in-progress.

2. Baseline vs post (reference mod-111 exercise-01)
   - Baseline: median X (IQR a-b), n pre, dates
   - Post:     median Y (IQR c-d), n post, dates
   - Paired delta: Δ with 90% CI (or IQR), n paired
   - Measurement method: instrumented / diary / stopwatch
   - Model/product version: named

3. Monthly run cost (reference mod-108 cost attribution)
   - Tokens:           $A
   - Retrieval:        $B
   - Observability:    $C
   - Platform:         $D
   - Human review:     $E (or "no delta vs baseline")
   - Total:            $A+B+C+D+E
   - % of forecast:    actual vs business-case forecast
   - Cost distribution: median vs p95 per run; one power user share

4. KR movement (reference mod-111 exercise-03)
   - KR: <id and statement>
   - Movement: attributable share of KR change, with assumptions
   - KR owner sign-off: <name> on <YYYY-MM-DD>

5. Quality / safety / guardrail incidents (reference mod-108 ex-04/06; mod-109)
   - Golden-set eval pass rate: X%
   - HITL sampling: n reviewed, k findings
   - Guardrail trips (blocked outputs): count by category
   - Open items: list

6. Decision
   One of: scale | sustain | pivot | retire
   Rationale: one paragraph.

7. Next quarter
   If scale: expansion plan and new success criteria.
   If sustain: continue as-is; next review date.
   If pivot: scoped change; new business case date (reference mod-111 ex-02).
   If retire: archive plan (mod-110 lifecycle); user comms plan (mod-112).
```

### 2.2 Two worked illustrative examples

> Both examples below use **illustrative numbers**. They are not real workflows.

#### 2.2.1 Example A — decision: **SCALE**

```
# Quarterly ROI Review — Ticket Triage + Reply Drafts — Q4 2026
Author: Specialist           Review date: 2026-12-11
Owner: VP Support            KR owner: VP Support

1. In scope: Yes. Shipped 2026-09-20.

2. Baseline vs post (mod-111 ex-01)
   - Baseline: median 6.4 min/ticket (IQR 4.8-8.9), n=120, 2026-08
   - Post:     median 3.1 min/ticket (IQR 2.4-4.2), n=180, 2026-10-11
   - Paired delta: -3.3 min/ticket, 90% CI [-4.1, -2.9], n=120 paired
   - Method: instrumented traces + rep diary rework field
   - Model/product version: workflow v1.2, model locked 2026-09-18

3. Monthly run cost (mod-108)
   - Tokens:           $620
   - Retrieval:        $120
   - Observability:    $90
   - Platform:         $0 (within tier)
   - Human review:     $0 (existing rep time)
   - Total:            $830/mo
   - % of forecast:    97% (forecast $850)
   - Distribution:     median $0.14/ticket, p95 $0.38/ticket, no single rep >12%

4. KR movement (mod-111 ex-03)
   - KR: "Reduce median first-response time from 8 h to 4 h"
   - Movement: median first-response dropped from 7.9 h to 5.1 h; estimated
     attribution of this workflow: ~60% of the move (rest attributable to a
     staffing increase, documented separately).
   - KR owner sign-off: VP Support, 2026-12-09

5. Quality / safety (mod-108/109)
   - Golden-set pass rate: 94% (target >=90%)
   - HITL sampling: 50 tickets/week reviewed; 2 minor findings, 0 incidents
   - Guardrail trips: 7 "PII blocked" (expected and correct); 0 unsafe
   - Open items: expand golden set to include refund workflow

6. Decision: SCALE
   Rationale: KR moved as projected, cost 16% of monthly value returned, no
   safety incidents, adoption at 82% of eligible tickets, owner requests
   rollout to all 6 reps and extension to refund workflow next quarter.

7. Next quarter
   - Expand to all 6 reps by 2027-01-31; refund workflow enters build.
   - New success criteria: maintain 90% golden-set pass rate and keep run
     cost <$1,400/mo at 2x volume.
```

#### 2.2.2 Example B — decision: **RETIRE**

```
# Quarterly ROI Review — Meeting-Minutes Auto-Summary — Q4 2026
Author: Specialist           Review date: 2026-12-11
Owner: Director of Engineering   KR owner: n/a (loosely coupled to productivity KR)

1. In scope: Yes. Shipped 2026-07-05.

2. Baseline vs post (mod-111 ex-01)
   - Baseline: median 11 min/meeting to write minutes, n=42
   - Post:     median 9 min/meeting (writer still reviews + edits), n=55
   - Paired delta: -2 min/meeting, 90% CI [-3.4, -0.4], n=38 paired
   - Method: diary (self-report)
   - Model/product version: workflow v1.0, model refreshed once

3. Monthly run cost (mod-108)
   - Tokens:           $240
   - Retrieval:        $0 (no retrieval)
   - Observability:    $35
   - Platform:         $0
   - Human review:     $0
   - Total:            $275/mo
   - % of forecast:    110%
   - Distribution:     median $0.09/meeting, p95 $0.22/meeting;
                       2 users account for 65% of runs

4. KR movement (mod-111 ex-03)
   - KR: none claimed (classified loosely coupled at intake)
   - Movement: n/a
   - KR owner sign-off: n/a

5. Quality / safety (mod-108/109)
   - Golden-set pass rate: 71% (target 85%); summaries omit action items
     in a recurring pattern.
   - HITL sampling: 20/week reviewed; 6 findings, 1 incident (summary
     attributed a decision to the wrong participant). Owner notified; no
     downstream impact.
   - Guardrail trips: 0
   - Open items: action-item extraction is the real need, and it is a
     different workflow.

6. Decision: RETIRE
   Rationale: Delta is positive but small (~2 min/meeting) and savings
   accrue to two users rather than the team. No KR tie. Quality is below
   target on action-item extraction, which is the only part users actually
   want. Reinvestment of specialist time into a focused action-item
   extraction workflow is expected to yield more value.

7. Next quarter
   - Archive v1.0 prompts, golden set, and runbook per mod-110 lifecycle.
   - Decommission trace retention after 90 days per data retention policy.
   - User comms: announcement via mod-112 change-management channel;
     two power users offered an interview to inform the next design.
   - Open a new business case (mod-111 ex-02) for action-item extraction;
     targeted KR: "reduce follow-through time on action items."
```

### 2.3 Decision rubric — scale / sustain / pivot / retire

| Decision | KR movement | Cost | Safety | Owner intent | Signal to leadership |
|---|---|---|---|---|---|
| **Scale** | Moved as projected (or better) AND KR owner co-signed | Run cost < 30% of returned value | No recurring incidents; golden-set pass rate ≥ target | Owner wants to extend | Expand scope with new success criteria |
| **Sustain** | Moved, but less than projected OR non-KR productivity gain | Cost reasonable vs value | No acute issues | Owner wants to maintain; no new investment ask | Continue; review next quarter |
| **Pivot** | KR did not move, but adoption or a leading KPI did | Any | No chronic incidents | Owner sees a sharper problem the current design misses | Scope a new business case; re-baseline |
| **Retire** | KR did not move AND leading KPIs flat or regressing; OR cost not justified; OR chronic safety incidents | — | — | Owner prepared to decommission | Archive; capture lessons; redirect spend |

**Default when evidence is ambiguous:** pivot rather than sustain. A workflow that cannot defend its existence this quarter will not defend it next quarter without a design change.

### 2.4 Portfolio view

One table, one row per workflow. Keeps leadership oriented.

| Workflow | Owner | Shipped | KR tie | Delta (90% CI) | Monthly cost | KR movement | Decision |
|---|---|---|---|---|---|---|---|
| Ticket triage + reply drafts | VP Support | 2026-09-20 | KR-FR1 | −3.3 min/ticket [−4.1, −2.9] | $830 | On track (60% attribution) | **Scale** |
| Meeting-minutes auto-summary | Dir. Eng. | 2026-07-05 | none | −2 min/mtg [−3.4, −0.4] | $275 | n/a | **Retire** |
| Weekly sales digest | VP Sales | 2026-11-08 | KR-S2 | pilot, n too small | $190 | too early | Pilot — carry forward |
| ... | ... | ... | ... | ... | ... | ... | ... |

**Why 15–25% of the portfolio getting a "retire" tag is healthy.** A program that retires nothing is either rubber-stamping or avoiding hard decisions. Retirement is evidence the team is running honest experiments, not that it is failing. Call this out explicitly in the leadership narrative so the retirement count is not read as a program problem.

### 2.5 Leadership-facing narrative — three sentences at the top

Put these three sentences above the portfolio table so an executive reader orients in ten seconds:

1. **What scaled:** "`<count>` workflows scaled this quarter; headline: `<one-sentence outcome>`."
2. **What was learned by retiring:** "`<count>` workflows retired; the pattern across them was `<e.g., "no KR tie at intake"; "quality below target on the only part users wanted"; "value concentrated on two users">`."
3. **What is queued next:** "`<count>` business cases enter next quarter targeting `<named KR or problem>`."

Avoid filler. The three sentences should fit above the fold of the memo and let the rest of the review be optional reading.

### 2.6 Governance crosslinks

| Decision | Who signs | Archive / handoff | User-facing communication |
|---|---|---|---|
| Scale | KR owner + specialist + VP of consuming org | Business case updated with new success criteria (mod-111 ex-02); runbook updated (mod-110 ex-04) | Enablement update + demo (mod-112 ex-02) |
| Sustain | Owner only | No change | Status quo |
| Pivot | KR owner + specialist | New business case filed; prior workflow kept in maintenance mode until replacement ships | Enablement note that a new version is in build |
| Retire | Owner + specialist + data governance | Prompts, golden set, traces, runbook archived per mod-110 lifecycle and mod-109 data retention | Announcement + offered interview for power users (mod-112 adoption capture) |

**Named retire-decision authority.** The retire decision requires the workflow owner and a data-governance representative because retirement triggers data lifecycle actions: trace retention end, prompt archive, redactions of any stored outputs that contained regulated data. This mapping is an instance of NIST AI RMF **MANAGE** function: the end-of-life of an AI system is a governed event.

**Safety-sampling caveat on "no incidents."** "No incidents this quarter" is only credible if the sampling plan was adequate. Low HITL sample rates (reference mod-108 exercise-06) can hide incident classes. Report both *incidents observed* and *sampling rate* so the "no incidents" claim is bounded by how hard you looked.

## 3. Validation steps

A quarterly review is ready to present when:

1. **Every shipped workflow has a row** in the portfolio table. Hidden workflows (quietly running but excluded from review) are a governance failure.
2. **Pilots are not counted as shipped.** They appear in a separate section of the portfolio with a pilot-gate date.
3. **Per-workflow memo** has all seven fields filled in. No "TBD" for decisions.
4. **Delta is a point estimate with CI or IQR** (reference mod-111 ex-01).
5. **Run cost is sourced from observability** with distribution, not a single average.
6. **KR movement** is co-signed by the KR owner by name and date, OR explicitly marked "no KR claim" with the reason.
7. **Safety section** reports incidents AND sampling rate.
8. **Decision** is exactly one of scale / sustain / pivot / retire.
9. **Next-quarter action** is scoped and dated. Retire and pivot decisions name an archive or new-business-case owner and date.
10. **Three-sentence narrative** is at the top.

## 4. Rubric or review checklist

| Criterion | Pass | Fail |
|---|---|---|
| All shipped workflows reviewed | Portfolio table complete | Workflow missing |
| Pilots separated from shipped | Clear distinction | "Shipped" includes pilots |
| Point estimate + CI or IQR | Reported per workflow | Point estimate only |
| Cost with distribution | Median + p95 + power-user share | Single average |
| KR movement co-signed | Named owner + dated | Unsupported claim |
| Safety sampling disclosed | Rate reported alongside incident count | "No incidents" alone |
| Decision explicit | One of four | "Continue" |
| Next-quarter action scoped and dated | Archive owner / new business case / expansion plan | "Figure out later" |
| Three-sentence narrative | Scaled / learned / queued | Buried in prose |
| Retire decisions carry data-governance sign-off | Co-signer named | Owner alone |

**Minimum bar for review completeness:** every shipped workflow has a decision, a cost, a safety summary, and a next-quarter action. Missing any is a governance gap, not a documentation gap.

## 5. Common mistakes

- **Hiding retired workflows.** Omitting what you killed makes the program look better and poisons future decisions. List them; the pattern across retirements is the most valuable paragraph in the review.
- **Counting pilots as shipped.** A pilot is a time-boxed experiment; shipping has operational gates (adoption, support runbook, HITL sampling). Keep them separate.
- **Reporting cost without distribution.** One power user running 80% of volume hides in the mean. Report median, p95, and power-user share so the story is honest.
- **Claiming KR movement without the KR owner's co-sign.** The specialist does not own the KR; the KR owner does. Unsigned movement claims get rejected at the next review.
- **Treating "no incidents" as proof of safety when sampling was inadequate.** Low HITL rates (reference mod-108 exercise-06) can make dangerous workflows look clean. Report sampling rate next to incident count.
- **Soft-decisioning.** "Continue monitoring" is not a decision. Pick one of scale / sustain / pivot / retire and accept the consequences.
- **Blame-shifting on retire.** A retire write-up that blames users or vendors is a worse post-mortem than one that names the design mistake. The point is organizational learning, not comfort.
- **Overclaiming attribution.** When multiple initiatives move the same KR, divide the credit and say so. Full attribution to the workflow when a staffing change also moved the KR is dishonest and will be spotted.
- **Forgetting user communication on retirement.** A retired workflow has users who built habits around it. Announce (mod-112) and offer interviews to the power users — they are your next design input.
- **Skipping the three-sentence narrative.** If an executive cannot read the first ten seconds and know what scaled, what was learned, and what is queued, the memo failed its only real job.

## 6. References

- NIST AI Risk Management Framework (AI RMF 1.0), **GOVERN** function — named decision authorities for scale / retire actions: <https://www.nist.gov/itl/ai-risk-management-framework>
- NIST AI RMF **MANAGE** function — lifecycle-stage management, including end-of-life and retirement as a first-class governance event.
- NIST AI RMF **MEASURE** function — context-appropriate rigor for the baseline-vs-post evidence.
- mod-108 exercise-01 — instrumented traces that source the run cost and deltas.
- mod-108 exercise-03 — cost attribution dashboard.
- mod-108 exercise-04 — golden-set eval, source of the quality pass rate.
- mod-108 exercise-06 — HITL sampling, which bounds the "no incidents" claim.
- mod-109 — guardrails and data governance; informs the retire archival plan.
- mod-110 exercise-04 — runbook authoring, referenced for scale decisions.
- mod-110 — workflow deployment and lifecycle; informs archival and decommissioning of retired workflows.
- mod-111 exercise-01 — baseline measurement protocol; sources per-workflow delta.
- mod-111 exercise-02 — business case; pivot decisions open a new one.
- mod-111 exercise-03 — OKR/KPI alignment; KR owner co-sign comes from here.
- mod-112 — change management; informs user communication on scale, pivot, and retire decisions.
