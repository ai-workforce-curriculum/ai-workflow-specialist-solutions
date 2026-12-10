# mod-102 / exercise-04-workflow-backlog-scoring-sheet — Solution

## Solution overview

This solution adapts **ICE** (Impact, Confidence, Ease) and extends it with a **Governance Readiness** factor so high-impact but ungovernable workflows cannot float to the top. ICE was chosen over RICE and WSJF because early AI backlogs usually lack the reliable "reach" numbers RICE assumes and the cost-of-delay estimates WSJF assumes; ICE applies consistently across heterogeneous candidates (internal ops, customer-facing, analyst copilots) while still producing a defensible ordering. The sheet defines four factors with 1–5 rubrics, a weighting scheme, a composite formula, a worked example across five candidates, and the ranked backlog.

Assumed scope: a single product/engineering org running quarterly intake; scoring is for **initial triage**, not final go/no-go. Top-ranked workflows still need a scoped design review before build.

## Worked answer or implementation

### Factor definitions

| Factor | What it measures | Weight |
|---|---|---|
| Impact (I) | Expected value per unit time once the workflow is live: hours saved, revenue unlocked, error reduction, or strategic enablement. | 0.35 |
| Confidence (C) | How sure we are that the AI approach will actually work, given data availability, task structure, and prior art. | 0.20 |
| Ease (E) | Inverse of build + rollout cost: engineering weeks, data prep, change management. Higher = easier. | 0.20 |
| Governance Readiness (G) | Whether the workflow can be deployed responsibly today given risk, oversight, data sensitivity, and auditability requirements. | 0.25 |

Composite: `Score = 0.35*I + 0.20*C + 0.20*E + 0.25*G`, range 1.00–5.00. Any workflow with **G = 1** is auto-deferred regardless of composite (hard gate).

The Governance Readiness factor prevents prioritization on impact alone when a workflow would fail a basic responsible-use review. Its structure (risk characterization, human oversight, measurability) is informed by the NIST AI Risk Management Framework's Govern/Map/Measure/Manage functions and OWASP ML Security Top 10 concerns such as input manipulation and data poisoning for workflows that touch untrusted inputs.

### 1–5 rubrics

**Impact (I)**

| Score | Definition |
|---|---|
| 5 | >2,000 hrs/yr saved OR >$1M/yr impact OR unlocks a strategic capability. |
| 4 | 500–2,000 hrs/yr OR $250K–$1M/yr OR >20% KPI move. |
| 3 | 100–500 hrs/yr OR $50K–$250K/yr OR 5–20% KPI move. |
| 2 | <100 hrs/yr OR <$50K/yr OR <5% KPI nudge. |
| 1 | No quantified benefit after good-faith estimate. |

**Confidence (C)**

| Score | Definition |
|---|---|
| 5 | Working internal prototype OR direct public reference on same task shape. |
| 4 | Well-covered in literature/vendor demos; our data looks representative. |
| 3 | Plausible but unproven for our data; one or two moderate risks. |
| 2 | Several unknowns; needs a spike to estimate feasibility. |
| 1 | Speculative; depends on capability with no evidence at required quality. |

**Ease (E)** (higher = easier)

| Score | Definition |
|---|---|
| 5 | <2 eng-weeks; existing pipeline; no new integrations; no retraining. |
| 4 | 2–6 eng-weeks; one new integration OR light data prep. |
| 3 | 6–12 eng-weeks; moderate data prep; one new system; targeted training. |
| 2 | 3–6 eng-months; new data sourcing; multi-team coordination. |
| 1 | >6 eng-months OR requires infra we don't have (e.g., unadopted vector store, unowned labeled dataset). |

**Governance Readiness (G)**

| Score | Definition |
|---|---|
| 5 | Internal-only, low-sensitivity data, non-binding output, easily audited. |
| 4 | Internal/trusted-partner; some sensitive data; human-in-the-loop on consequential actions; logging in place. |
| 3 | Customer-facing but advisory; standard PII handling; clear rollback; needs design review, no blockers expected. |
| 2 | High-stakes decisions (credit, hiring, safety, medical) OR regulated data without a current control story; feasible with controls built. |
| 1 | Automated decisions affecting legal/safety outcomes with no oversight, OR uses data we are not cleared to use. **Auto-defer.** |

### Candidate workflows (worked example)

Plausible invented candidates for a mid-size SaaS org; specifics are illustrative.

1. **SupportTriage** — classify inbound support tickets by product area and urgency before routing.
2. **ContractRedlineAssist** — suggest redlines on vendor contracts for legal review.
3. **AutoRefundBot** — auto-approve or deny customer refund requests up to $500 end-to-end.
4. **SalesCallSummarizer** — generate structured summaries and next steps from recorded sales calls.
5. **RoadmapForecaster** — predict feature ship dates from Jira history to publish externally.

### Scoring matrix

| Workflow | I | C | E | G | Composite | Notes |
|---|---|---|---|---|---|---|
| SupportTriage | 4 | 4 | 4 | 5 | **4.25** | Routing is advisory to agents. |
| ContractRedlineAssist | 4 | 3 | 3 | 4 | **3.60** | Legal reviews every output. |
| AutoRefundBot | 5 | 3 | 3 | 2 | **3.55** | Automated financial decisions; needs controls. |
| SalesCallSummarizer | 3 | 5 | 5 | 4 | **4.05** | Well-trodden task; recordings stored with consent. |
| RoadmapForecaster | 2 | 2 | 3 | 1 | **auto-defer** | External commitments with no oversight; G=1 gate fires. |

SupportTriage math: `0.35*4 + 0.20*4 + 0.20*4 + 0.25*5 = 1.40 + 0.80 + 0.80 + 1.25 = 4.25`.

### Ranked backlog

| Rank | Workflow | Composite | Next step |
|---|---|---|---|
| 1 | SupportTriage | 4.25 | Scope 4-week build; define routing accuracy target. |
| 2 | SalesCallSummarizer | 4.05 | Pilot with one sales pod; measure rep adoption. |
| 3 | ContractRedlineAssist | 3.60 | Spike on redline quality against 20 historical contracts. |
| 4 | AutoRefundBot | 3.55 | **Hold for governance design**: thresholds, appeal path, monitoring. |
| — | RoadmapForecaster | auto-defer | Revisit only after oversight/approval layer added. |

**Tie-breaking:** if composites are within 0.10, prefer higher **G**, then higher **C**, then higher **E**. Biases toward safer, more certain wins at effective ties.

### How to run the scoring meeting

Score with a small cross-functional group: a product owner (Impact), an engineer on the AI stack (Confidence, Ease), and a risk/legal rep (Governance). Each scorer rates every workflow independently against the rubric before the group meets to reduce anchoring. In the meeting, surface only cells where scores differ by two or more points; the owner of that dimension (e.g., legal for G) has the final call after discussion. Record the reasoning for any score below 3 in a one-line note so the backlog stays auditable.

## Validation steps

1. **Factor independence** — for each pair of factors, write one sentence describing a workflow that scores high on one and low on the other. If you cannot, the factors overlap and should be merged.
2. **Rubric specificity** — show the rubric (without the factor name) to someone off the team and ask them to score one workflow. If their score is within 1 point of yours, the rubric is specific enough.
3. **Scoring repeatability** — score the same five workflows twice, one week apart, blind to the first result. Agreement within 1 point on 80%+ of cells means the sheet is stable.
4. **Governance gate** — confirm at least one candidate triggers the G=1 auto-defer, or manufacture one. A gate that never fires is not a gate.
5. **Tie-breaking** — confirm the rule produces a unique ordering on the worked example.

## Rubric or review checklist

| Dimension | Pass criterion |
|---|---|
| Factor coverage | At least 4 factors including one governance/risk factor. |
| Rubric specificity | Every 1–5 level has a concrete, measurable definition — no bare "high/medium/low" labels. |
| Weighting transparency | Weights are stated in the sheet itself, not hidden in a spreadsheet formula. |
| Example completeness | 4–6 scored candidates with composite math shown for at least one. |
| Tie-breaking logic | Explicit rule documented and demonstrated. |
| Governance factor presence | Governance factor exists AND has a hard-gate level (auto-defer at score 1). |
| Meeting protocol | At least one paragraph on who scores and how disagreement is resolved. |

Pass = all seven rows pass. Any failure sends the sheet back for revision before it is used on a real backlog.

## Common mistakes

- Rubric labels as "high/medium/low" with no numeric or behavioral anchor.
- Weights buried in a spreadsheet formula instead of stated in the sheet.
- No governance/risk factor, so an auto-decision workflow with ugly failure modes tops the list.
- Impact scored on gut feel with no units (hours, dollars, KPI deltas).
- Confidence and Ease conflated — collapses into one number and hides the real blocker.
- No tie-breaking rule, so a 0.02-point gap drives product decisions.
- One person scores alone; no legal/risk input on Governance.
- Sheet used once and never revisited; scores not updated after a spike invalidates Confidence.

## References

- ICE (Impact, Confidence, Ease) — named convention.
- RICE (Reach, Impact, Confidence, Effort) — named convention.
- WSJF (Weighted Shortest Job First) — named convention.
- NIST AI Risk Management Framework — https://www.nist.gov/itl/ai-risk-management-framework (rationale for Governance Readiness).
- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/ (risk considerations for workflows ingesting untrusted inputs).
