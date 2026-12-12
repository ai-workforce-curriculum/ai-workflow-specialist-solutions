# Exercise 03 — Objection Handling Drill (Solution)

> Reference solution: build an **objection-handling playbook** for one AI-assisted workflow. For each common objection, name the underlying concern, the evidence that actually addresses it, the concession that is honest, and the response path if the objection becomes a block. The specialist delivers a doc they can hand to a lead or a peer, not a set of talking points.

## 1. Solution overview

Objections are almost never about the literal sentence the person said. The question "can we trust it?" is really "what happens when it's wrong and who pays?" The question "how is this different from the last three AI pilots?" is really "will I have to clean up after this too?" The specialist's job is to hear the concern under the objection and respond with evidence — not rhetoric.

This solution produces a **matrix of objections** encountered when rolling out an AI-assisted workflow (`support-copilot` is the running example), each with five fields:

1. The objection as stated.
2. The underlying concern.
3. The honest response, backed by a specific evidence artifact.
4. The concession — what we genuinely do not yet know or do not promise.
5. The escalation path if the objection becomes a block.

The exercise sits inside NIST AI RMF **GOVERN** (accountability, honest capability representation) and **MANAGE** (incident/response posture, residual risk).

The output is not a rebuttal deck. The output is a reference the specialist reads before a conversation and updates after.

## 2. Worked answer or implementation

### 2.1 Operating principles

1. **Address the underlying concern, not the literal sentence.** Rephrasing the concern back ("so your worry is X — is that right?") is almost always step one.
2. **Evidence beats rhetoric.** Every row in the matrix points to a specific artifact: a dashboard, an eval report, a risk register row, a gate approval, a contract clause.
3. **Concessions are mandatory.** Overclaiming to win a conversation loses the next one. For each objection, write what is honestly uncertain. If every row has a confident response and nothing conceded, the matrix is probably not honest.
4. **Escalation path is pre-wired.** If this objection blocks adoption, who owns the decision? When does it route to a gate review? Figuring this out at the stakeholder meeting is too late.
5. **Updates happen in both directions.** Good objections uncover real gaps; the matrix feeds backlog work. Bad arguments against those objections produce feedback to the specialist to update their own understanding.

### 2.2 Objection matrix — worked example for `support-copilot`

| # | Objection as stated | Underlying concern | Honest response with evidence | Concession | Escalation path if blocking |
|---|---|---|---|---|---|
| O1 | "I don't trust it. It'll hallucinate and we'll ship a wrong answer." | Who owns a wrong answer, and what controls catch it. | The workflow requires a human send. The agent reviews against the three gates (grounding, scope, tone) in the SOP. Groundedness is measured nightly on a golden eval and visible on the dashboard. Recent pass rate is linked. | We cannot prove zero hallucination; we can prove that no model output reaches a customer without an agent click and a citation-required contract. Fabrications that pass agent review are a residual risk. | Gate 6 review of the eval data; Gate 7 review of the HITL contract. |
| O2 | "We tried the last AI pilot and it was a mess. How is this different?" | Prior-failure trauma; fear of cleanup. | Name the last pilot specifically. Name what was missing (observability, HITL, gate review). Name which of those gaps this workflow has closed, with artifacts. | We do not promise this one works forever; we promise a review cadence and a kill switch. If the signals from exercise-04 go bad, we pause. | The specialist, with the owner of the prior failed pilot in the room; this one is social, not technical. |
| O3 | "Our agents will become dependent and lose skill." | Long-horizon capability degradation. | The SOP requires the agent to review the draft; the workflow is draft-assist, not auto-send. The quick-start includes the three gates specifically to keep the review habit explicit. Independent adoption-signal tracking (exercise-04) reports per-user edit rate. | We do not have multi-year data on skill retention under AI-assist. The honest answer is "we are measuring." | L&D partnership (exercise-05); include skill retention in the quarterly review. |
| O4 | "Customers will know it's AI and be upset." | Reputational / brand risk. | Our policy is agent-sent, agent-reviewed — the customer receives a human reply, not a bot reply. The copilot does not identify itself in content. | We do not dictate to the customer what to think about AI-assist in the abstract. If a customer asks directly whether their reply was drafted by AI, we have an approved honest response (linked). | T&S / brand owner. |
| O5 | "What about data privacy? You're sending our customer data to a model." | Regulatory, residency, provider-leak exposure. | Reference the mod-109 ex-02 data-minimisation controls and the data processing agreement with the provider. Named regions are enforced at infra. PII categories outside the cleared list are blocked by redactor and schema (mod-109 ex-01). | The provider is a third party. Residual risk is in the Gate 1 and Gate 4 artifacts. | Data governance owner; Gate 1 (data map) if scope changes. |
| O6 | "The eval numbers are marketing." | Suspicion that the measurement is gamed. | Golden eval set is (a) version-controlled, (b) reviewed by two humans at every change, (c) independent of the model's training. Dashboard shows nightly pass rate with a trend; you can click into any item and see the model's response and the grader's rationale. | If the eval set drifts from real distributions, the number drifts with it. We re-sample the eval set from production every quarter — the change log is linked. | Gate 6 owner; invite the skeptic to co-author the next quarter's eval re-sample. |
| O7 | "Why not just use <competing tool / approach>?" | Fit for purpose; opportunity cost. | Named comparison with two or three dimensions (fit, cost, governance posture). This is a real comparison with real numbers, or we don't make the claim. | A competing tool may be better at a dimension we haven't measured; we commit to re-visiting after the first quarter. | Procurement / architecture review; the specialist is not the sole owner of the tooling decision. |
| O8 | "This will displace headcount." | Job security / morale. | The business case (mod-111 ex-02) names the intended productivity delta and the stated reinvestment. If management has made a commitment on no displacement, name it; if it has not, say so. | We cannot promise individual outcomes. We can commit to transparent measurement and to L&D support for role evolution (exercise-05). | HR / L&D partnership; this is above the specialist's grade, do not freelance. |
| O9 | "It costs too much per ticket." | Unit economics vs. value. | Present the cost dashboard side-by-side with the time-savings measurement (mod-111 ex-01). Net value per ticket and the break-even point. | Cost estimates assume the current model variant; a swap would move the number — the playbook for that swap (exercise-01 §P3) is linked. | Business owner; Gate 8 (cost) if cap discussion opens. |
| O10 | "What if the provider has an outage?" | Availability / continuity. | The workflow degrades to the manual flow when the provider is down. The SOP has the fallback path. The runbook has the alert. | We do not promise provider availability. We do promise a fallback that does not block the business. | Platform owner; the degradation path is a Gate 4 concern. |
| O11 | "This is a security incident waiting to happen (prompt injection, jailbreak)." | Attacker-facing surface. | Reference mod-109 ex-05: the LLM01/02/06 rows, the specific mitigations in place, and the incident counts from the last 90 days. | Sophisticated attackers may still succeed; we measure injection-detector hits and keep the human in the loop as the final gate. | Gate 5 (T&S); offer a red-team window if the skeptic can resource one. |
| O12 | "Who owns this when it breaks?" | Accountability gap. | The runbook (exercise-01) names the on-call. The playbook names the specialist as the owner of pause/restart decisions. The gate owners are listed in mod-109 ex-04. | If the ownership graph has a gap in a specific scenario, name the gap honestly; adoption decisions should not paper over it. | The accountable executive; this is a GOVERN-layer question. |

### 2.3 Response structure the specialist uses in the moment

For each live conversation, use the same four-beat structure:

1. **Rephrase the concern.** "So the thing underneath is — is that right?"
2. **Point to the artifact.** The dashboard, the eval, the gate memo, the risk register row. Not a slogan.
3. **Concede honestly.** State what we do not yet know. A truthful concession buys more credit than three rhetorical wins.
4. **Name the next step.** "If this matters more than I'm showing you, we route it to Gate X with these inputs."

### 2.4 Pre-conversation prep checklist

Before any adoption conversation with a non-technical stakeholder or a skeptic:

- [ ] Read the latest eval dashboard; have the current pass rate and the 30-day trend in your head.
- [ ] Read the most recent 3 incident reports; be ready to name the top outstanding risks.
- [ ] Read the business case from mod-111 ex-02; be ready to quote the productivity delta with a CI.
- [ ] Re-read the gate approvals; know which gates have signed off and which are pending.
- [ ] Know the kill switch command and the pause SLA.
- [ ] Know the HR / L&D coordination state (exercise-05).
- [ ] Walk the five highest-probability objections from the matrix above mentally; rehearse the four-beat response.

### 2.5 Post-conversation update loop

Within 24 hours after a conversation:

- Add any new objection to the matrix.
- Note whether any existing row's evidence or concession needs an update.
- File a backlog item for any gap the conversation uncovered (missing evidence, missing dashboard panel, missing gate).
- If the objection escalated to a gate, open the gate ticket.

A matrix that doesn't update after conversations is a static deck; a matrix that updates quarterly from real conversations is a living artifact.

### 2.6 Anti-patterns

- **Over-engineered rebuttals.** "Here are 12 reasons you're wrong" always loses to "here is the dashboard."
- **Dismissing the prior-failure objection (O2).** The person asking has memory the specialist should listen to; cleanup labor is real.
- **Overpromising on jobs (O8).** Nothing earns distrust faster than a promise the specialist cannot deliver.
- **Hiding concessions.** A matrix without honest concessions looks like marketing.
- **Freelancing on policy answers.** Anything touching HR, legal, or brand goes through the owner. The specialist drafts, but does not commit on others' behalf.

## 3. Validation steps

A reviewer can call the objection playbook "ready" when:

1. The matrix has at least the 12 canonical objections above (or a documented reason some are not applicable for this workflow).
2. Every row has all five columns filled.
3. Every "honest response" column points to a specific artifact that exists (dashboard panel, eval report, gate memo, risk register row, contract clause). Dangling references are failures.
4. Every row has a concession that is real — not "there is always some risk."
5. Every row has an escalation path that names a role, not just a function.
6. The pre-conversation checklist is followed before stakeholder conversations and the post-conversation update loop is actually run (sampled once per quarter).
7. The matrix is version-controlled with an owner and last-reviewed date (same metadata header as exercise-01).
8. Dry-run: a peer can pass the four-beat response for the top five objections without reading the matrix.

## 4. Rubric or review checklist

| Criterion | Pass | Fail |
|---|---|---|
| Underlying concern surfaced | Each row rephrases concern under the literal objection | Row restates the objection |
| Evidence specific | Links to dashboard/eval/gate/contract | "We have controls" |
| Honest concession | Every row names what is not promised | Every row sounds like a win |
| Escalation named | Role + routing to gate when applicable | "We escalate as needed" |
| Four-beat in the moment | Specialist can run the beats cold | Ad-hoc argumentation |
| Pre/post-conversation loop | Checklist used; matrix updates | Matrix is frozen |
| Policy humility | HR, legal, brand items routed to owners | Specialist freelances on policy |
| Alignment with gates | Rows route to the same gates as mod-109 ex-04 | Divergent / parallel taxonomy |
| Metadata complete | Owner, version, last-reviewed, cadence | Missing |
| Honest about residual | Named residual risks present | "No risk remains" |

**Minimum bar:** 12 canonical objections, five columns each, three sampled artifacts resolve to real pages, three sampled concessions are honest.

## 5. Common mistakes

- **Treating objections as attacks.** Most objections are either prior-trauma memory or honest risk-radar. Treat them as inputs.
- **Memorizing talking points.** A rehearsed rebuttal under pressure sounds canned; the four-beat structure plus the matrix is faster and more credible.
- **Hiding the concession.** Stakeholders remember the single honest "here's what we don't know" more than the three rhetorical wins.
- **Overclaiming on HR, legal, brand.** The specialist is not the authority for any of these. Draft; route; let the owners commit.
- **Letting the matrix go stale.** A matrix that hasn't been updated after the last three conversations is a library book, not a working doc.
- **Missing the evidence link.** "We have an eval" is not evidence; the current pass rate with a URL is.
- **Not pre-wiring the escalation.** Figuring out the escalation path at the meeting is the single most common failure mode and makes the specialist look unprepared.
- **Treating O2 (prior-failure trauma) as rational-only.** It is partly social. Bring the prior-pilot owner into the room.
- **Collapsing cost, privacy, and security into one "trust" answer.** They have different owners, different artifacts, and different escalations. Keep them separate.

## 6. References

- NIST AI Risk Management Framework (AI RMF 1.0), **GOVERN** function — accountability, honest capability representation, and documentation: <https://www.nist.gov/itl/ai-risk-management-framework>
- NIST AI RMF **MANAGE** function — residual-risk communication and incident posture.
- OWASP Machine Learning Security Top 10 — informs the security-shaped objections (O11): <https://owasp.org/www-project-machine-learning-security-top-10/>
- MITRE ATLAS — underlying risk framing for attacker-facing objections: <https://atlas.mitre.org/>
- mod-108 exercise-01 — observability dashboard that evidences several rows.
- mod-108 exercise-04 — golden-set eval cited in O1, O3, O6.
- mod-109 exercise-01 — guardrail layers cited in O5.
- mod-109 exercise-02 — data minimisation cited in O5.
- mod-109 exercise-04 — governance gate routing underlying the escalation column.
- mod-109 exercise-05 — OWASP LLM Top 10 register cited in O11.
- mod-110 exercise-04 — rollback / degradation referenced in O10.
- mod-111 exercise-01 — time-savings measurement cited in O9.
- mod-111 exercise-02 — business case cited in O8, O9.
- mod-112 exercise-01 — SOP/runbook/playbook cited across rows.
- mod-112 exercise-04 — adoption signal capture that feeds the post-conversation update loop.
- mod-112 exercise-05 — HR/L&D coordination referenced in O3, O8.
