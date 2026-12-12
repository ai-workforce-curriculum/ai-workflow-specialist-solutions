# Exercise 05 — HR and L&D Coordination Handoff Drill (Solution)

> Reference solution: a **handoff package** the specialist delivers to HR and L&D partners so the enablement that makes an AI-assisted workflow stick does not live only in the specialist's head. The package pins the role changes, the training that is needed, the communication the workforce receives, and the measurement the two functions share.

## 1. Solution overview

AI-assisted workflows change how humans do work. That change has two dimensions HR and L&D own that the specialist alone cannot:

- **Role evolution.** Job descriptions, performance expectations, career-ladder language. When the AI drafts half the output, "quality of drafts reviewed" becomes a legitimate performance dimension; "words typed per ticket" stops being one.
- **Learning design.** Curriculum, sequencing, assessment, and the tracking system that records who completed what. The specialist authors a quick-start (exercise-02); L&D turns it into a program with attendance, prerequisites, and completion records.

The specialist's error mode is to do neither (adoption dies on the first tenure change) or to try to do both (unauthorized, out of scope, and a credibility fire). The correct move is a clean handoff: the specialist owns the system and its evidence; HR owns the role-change authority; L&D owns the curriculum and the records.

This solution produces a single handoff package for `support-copilot` and the processes that keep it live. It sits inside NIST AI RMF **GOVERN** (accountability, role definition, training as a control) and **MANAGE** (continuous improvement). It is also the place where any **reinvestment** promise from the business case (mod-111 ex-02) is honored: time saved only becomes value if it is put somewhere, and HR / L&D own that reallocation.

## 2. Worked answer or implementation

### 2.1 Clean handoff principles

1. **Right partner, right question.** The specialist does not draft HR policy. HR does not debug prompts. Each party owns the artifacts it has authority over.
2. **Written, not conversational.** The handoff is a document the three parties sign (or equivalent). Conversational handoffs break on vacation.
3. **Measurable success.** The handoff names shared metrics (completion rate, time to competence, sentiment) with owners. Shared metrics beat shared intentions.
4. **Review cadence.** Role descriptions and training programs are not one-shots. Quarterly review, with named triggers for off-cycle updates (e.g., workflow version bump that changes the SOP materially).
5. **Honest about scope.** The specialist does not promise displacement or non-displacement on behalf of the company; management does. The handoff is clear about which commitments live where.

### 2.2 RACI across the three functions

| Topic | Specialist | HR | L&D |
|---|---|---|---|
| Workflow design, SOP, runbook, playbook | R, A | I | I |
| Business case, ROI, metrics | R, A | I | I |
| Job description updates | C | R, A | I |
| Performance expectation updates | C | R, A | C |
| Curriculum design | C | I | R, A |
| Delivery (training sessions) | C (first cohort) | I | R, A |
| Attendance / completion records | I | I | R, A |
| Pulse survey (sentiment) | C | C | R, A |
| Headcount or displacement commitments | I | R, A (with exec) | I |
| L&D budget, program certification mapping | I | C | R, A |
| Office hours (practitioner support) | R, A | I | I |

R = responsible, A = accountable, C = consulted, I = informed. The matrix answers who signs and who merely reviews.

### 2.3 Handoff package — structure

```
# Enablement handoff — <workflow name>

Version: ...
Specialist owner: ...
HR partner: ...
L&D partner: ...
Dates: handed off YYYY-MM-DD; first quarterly review YYYY-MM-DD.

## 1. Workflow summary (2 paragraphs)
   What the workflow does, who uses it, where it sits, what it is NOT for.

## 2. Role impact — proposed changes
   For each affected role:
   - Current job description extract
   - Proposed updates (what the AI changes about the job)
   - Performance dimensions affected
   - Open questions for HR

## 3. Training plan — proposed curriculum
   - Learner profiles (new hire, current practitioner, lead)
   - Modules per profile (title, duration, format)
   - Assessment: what "competent" means and how it is measured
   - First-cohort delivery plan (dates, instructor, who)
   - Steady-state delivery plan (cadence, who)

## 4. Communications plan
   - Pre-launch
   - Launch
   - Ongoing (adoption-signal threshold triggers, exercise-04)
   - Each row: audience / channel / message owner / SLA

## 5. Metrics — shared and owned
   | Metric | Owner | Cadence | Target |
   Reference adoption signals from exercise-04; reach, quality of use, sentiment, 30-day churn.

## 6. Reinvestment commitment (from business case)
   What is the time or capacity saved going toward? Who owns that reallocation?
   If management has not committed, say "no commitment" explicitly.

## 7. Do-not-use situations (authority boundary)
   Which commitments require HR authority before the specialist communicates (e.g., any headcount statement).
   Which curriculum changes require L&D authority before the specialist communicates (e.g., certification mappings).

## 8. Review cadence
   - Quarterly joint review
   - Triggers for off-cycle review (workflow version bump that changes the SOP materially; incident class; gate update)
   - Named attendees

## 9. Sign-off
   Specialist / HR / L&D signatures and dates.

Metadata header (same as exercise-01).
```

### 2.4 Worked role-impact section — `support-copilot`

```
## 2. Role impact — proposed changes

### Role: support agent (L1)

**Current job description extract (paraphrased).**
- Respond to customer tickets end-to-end within SLA.
- Compose replies that are accurate, on-brand, and policy-compliant.
- Log all interactions in CRM.
- Escalate per the escalation matrix.

**Proposed updates (effective after HR review).**
- Add: "Use AI drafting tools per the support-copilot SOP, including explicit review for grounding, scope, and tone, and explicit confirmation of every send / CRM update / ticket close."
- Add: "Flag quality issues in the copilot feedback queue."
- Remove: nothing — the AI is a tool, not a role replacement.

**Performance dimensions affected.**
- Throughput: expected to rise (business case target in mod-111 ex-02); SLA target may be tightened only after a quarter of green adoption signals.
- Quality: measured unchanged; agents remain accountable for every sent reply.
- Draft-review discipline: new competency, measured via edit-rate and sample-review (exercise-04 signal 5).

**Open questions for HR.**
- Should "appropriate use of AI drafting tools" appear in the next performance cycle's competency list?
- Does the career-ladder language between L1 and L2 need to reflect copilot-savvy practice as a differentiator, or is it a baseline?
- Any change in compensation or bonus tied to throughput gains? (Explicitly: the specialist has no view on this; HR owns.)

### Role: support team lead

**Proposed updates.**
- Add: "Review the adoption dashboard (exercise-04) weekly; coach team members on draft-review discipline."
- Add: "Conduct post-incident coaching when a copilot-adjacent incident involves team members."

**Open questions for HR.**
- Does lead responsibility for AI-adjacent coaching warrant a documented development track?

### Role: specialist (internal, self)

**Proposed updates.**
- Not an HR role change; captured for completeness.
- The specialist's responsibilities (SOP/runbook/playbook authoring, dashboards, gate reviews) exist regardless of whether HR formalizes the role; the career-ladder conversation lives at the next performance cycle.
```

### 2.5 Worked training plan — `support-copilot`

```
## 3. Training plan — proposed curriculum

### Learner profiles

- P1: new-hire support agent. No prior copilot exposure.
- P2: current agent transitioning to copilot adoption.
- P3: team lead.

### Modules

| Profile | Module | Duration | Format | Prerequisite |
|---|---|---|---|---|
| P1 | Copilot quick-start walkthrough (exercise-02) | 30 min | Self-serve + office hours | Access granted |
| P1 | Three-gate review discipline | 30 min | Live or recorded | Quick-start complete |
| P1 | Do-not-use situations | 20 min | Live or recorded | Quick-start complete |
| P1 | First supervised live ticket | 30 min | Pair with experienced agent | Three modules above |
| P2 | Transition walkthrough (same as P1 modules compressed) | 45 min | Live | None |
| P2 | Incident awareness (what to flag, what to escalate) | 20 min | Recorded | Transition walkthrough |
| P3 | Adoption dashboard tour | 20 min | Live | — |
| P3 | Coaching on draft-review discipline | 30 min | Live, cohort | Dashboard tour |
| P3 | Post-incident coaching playbook | 30 min | Live | Dashboard tour |

### Assessment — "competent" definition

- P1 competent = quick-start completed + two live tickets reviewed by an experienced agent with no "unsafe" findings. "Unsafe" = send without a required citation, or tool-call without review.
- P2 competent = transition walkthrough attended + one sampled ticket this week passes the three-gate review.
- P3 competent = dashboard-tour attended + has coached one team member in the past 30 days.

### First-cohort delivery

- Dates: within two weeks of workflow launch.
- Instructor: specialist delivers module 1; experienced agent delivers module 4 pairing.
- Attendance: L&D records.

### Steady-state delivery

- P1 modules: on-demand, self-serve where possible, with office hours once per week (host: specialist or senior agent on rotation).
- P2 modules: quarterly refresher for any agent whose edit-rate signal (exercise-04 signal 5) is in the "too high" or "too low" tail.
- P3 modules: annual for new leads; refresher after any workflow version bump that changes the SOP materially.

### Who owns what

- Curriculum design: L&D with specialist as advisor.
- Delivery: L&D standard delivery path; specialist delivers only the first cohort and the quarterly refresher on module 2.
- Records: L&D (LMS or equivalent). The specialist does not keep attendance.

### Materials

- Quick-start (exercise-02) → P1 module 1.
- SOP (exercise-01) → referenced throughout.
- Runbook (exercise-01) → P3 modules.
- Playbook (exercise-01) → P3 modules.
- Adoption dashboard (exercise-04) → P3.
- Objection matrix (exercise-03) → P3 (leads field questions from their teams).
```

### 2.6 Worked communications plan

```
## 4. Communications plan

### Pre-launch (T−2 weeks)

| Audience | Channel | Owner | Message | SLA |
|---|---|---|---|---|
| All agents | Team all-hands | Support ops lead + specialist | We are rolling out support-copilot. Here is what it does, here is what it does NOT do, here are the dates, here is who to ask. | 2 weeks before launch |
| Team leads | Lead sync | Support ops lead | What leads are expected to do (coach, review dashboard). Pointers to P3 training. | 2 weeks before launch |
| HR / L&D | Working group | Specialist | Handoff package walkthrough, questions resolved. | 2 weeks before launch |

### Launch (T0)

| Audience | Channel | Owner | Message | SLA |
|---|---|---|---|---|
| All agents | Email + Slack | Specialist | Access instructions; quick-start link; office hours schedule. | Day of |
| Customer-facing comms (if any) | External | Marketing / brand | External brand team owns. Specialist does not freelance. | — |

### Ongoing (adoption-signal driven; thresholds from exercise-04)

| Trigger | Audience | Channel | Owner | Message | SLA |
|---|---|---|---|---|---|
| Golden-eval red | All agents | Status page + Slack | Specialist | Tool is in degraded mode; manual flow preferred | within 60 min |
| New tenant onboarded | Affected agents | Enablement channel | Enablement lead | Scope expansion | 5 business days ahead |
| Model variant swap | All agents | Email + Slack | Specialist | Draft style may feel subtly different; refresher offered | 24h ahead |
| Quarterly adoption readout | All agents + leads | Team all-hands | Enablement lead | Reach, depth, quality, outcome, sentiment | Each quarter |
| SOP revision | All agents | Email + Slack | Specialist | What changed, why, when it takes effect, link to diff | 3 business days ahead |
| Sunset decision | All agents + leads | All-hands + email | Specialist + HR | Why, what replaces it, timeline, retention rules for records | 2 weeks ahead |

Nothing about **headcount or compensation** is on this list because the specialist does not own those communications. If such a message is needed, HR owns it.
```

### 2.7 Worked metrics section — shared accountability

```
## 5. Metrics — shared and owned

| Metric | Owner | Cadence | Target |
|---|---|---|---|
| P1 completion rate (new hires through module 4) | L&D | Monthly | ≥ 95% within 30 days of start |
| Time to competence (P1) | L&D | Monthly | Median ≤ 10 business days |
| Edit-rate (adoption signal 5, exercise-04) | Specialist | Weekly | Green band (20–40%) |
| Pulse survey "would miss" (signal 10) | L&D (with specialist) | Quarterly | ≥ +30 |
| 30-day churn (signal 12) | Specialist | Monthly | < 10% |
| Incident coaching touchpoints logged | Lead with L&D | Monthly | ≥ 1 per SEV-2+ incident |
| HR open-question resolution rate from §2 | HR | Quarterly | 100% within the quarter they were raised |

No metric is owned by all three. Shared ownership is a code smell.
```

### 2.8 Pre-handoff checklist

Before the specialist schedules the handoff session:

- [ ] Workflow has shipped through at least Gates 1, 4, 5 (mod-109 ex-04).
- [ ] SOP, runbook, playbook (exercise-01) exist and have been dry-run.
- [ ] Demo and quick-start (exercise-02) exist and have been timed.
- [ ] Adoption signal catalog (exercise-04) exists; the dashboard is live.
- [ ] Business case (mod-111 ex-02) is current; reinvestment commitment is captured honestly (including "none committed yet" if that is true).
- [ ] HR and L&D partner names are known and the invite is accepted.
- [ ] A one-page summary (sections 1, 2, 3 of the handoff template) is circulated 3 business days before the session.

### 2.9 In-session agenda (90 min)

```
0:00  Workflow summary (specialist, 10 min)
0:10  Role-impact walkthrough (specialist + HR, 25 min)
0:35  Training plan walkthrough (specialist + L&D, 25 min)
1:00  Communications plan + metrics (specialist, 15 min)
1:15  Sign-offs, review cadence agreement (all, 10 min)
1:25  Open items and owners (all, 5 min)
```

Three participants minimum; add the executive sponsor for role changes that touch compensation or headcount.

### 2.10 Post-handoff loop

- Within 5 business days: the specialist publishes the signed handoff package and the first quarterly review date.
- Within 10 business days: any open HR question has a target resolution date.
- Within 20 business days: L&D first-cohort delivery plan has instructor, dates, and venue.
- Quarterly: the three parties meet; the package is updated; the metrics are reviewed.

### 2.11 When the handoff cannot complete

Not all handoffs succeed on the first pass. Honest failure modes and the specialist's response:

- **HR has no capacity.** Narrow scope: role-change items go on a parked list; the specialist does NOT change job descriptions unilaterally. Training can still proceed with L&D.
- **L&D requires formal program approval that will take months.** Short-term: specialist delivers via office hours for the first cohort. Long-term: L&D program approval is on the quarterly agenda.
- **Management has not committed to reinvestment.** Document this honestly in section 6. Do not fabricate commitments; adoption suffers more from broken promises than from delayed ones.
- **A stakeholder (HR or L&D) disagrees with the training approach.** Route via the objection matrix (exercise-03); if it is a policy objection, HR owns, not the specialist.

## 3. Validation steps

A reviewer can call the handoff "ready" when:

1. The RACI is filled; no cell is "we'll figure it out."
2. Each handoff section is populated for a specific workflow with a specific set of roles.
3. Role-impact changes are proposed by the specialist and signed by HR, not rewritten by the specialist unilaterally.
4. Training plan has learner profiles, modules, prerequisites, duration, format, instructor, and assessment criteria.
5. Communications plan has an audience, channel, owner, and SLA for every row — no "someone will send something."
6. Metrics are owned by one named function each.
7. Reinvestment commitment is captured honestly (even if "no commitment").
8. Office hours are scheduled on a calendar.
9. The handoff package is signed and stored where all three parties can find it.
10. Quarterly review date is on three calendars.

## 4. Rubric or review checklist

| Criterion | Pass | Fail |
|---|---|---|
| RACI complete | Every cell has a letter | Blank cells |
| Scope respected | Specialist does not freelance on HR or L&D authority | Unauthorized commitments |
| Role-impact proposed, not imposed | HR signs off before publication | Specialist publishes job-description text |
| Training plan complete | Profiles × modules × assessment | Only quick-start, no curriculum |
| Assessment honest | "Competent" is observable, not a checkbox | "Attended training" counted as competent |
| Communications with SLAs | Audience + channel + owner + SLA | Vague "we'll communicate" |
| Metrics with single owners | One function owns each metric | Shared ownership |
| Reinvestment honesty | Commitment named or absence named | Vague allusion to reinvestment |
| Office hours scheduled | On a calendar with a host | "We'll do office hours" |
| Quarterly review scheduled | On three calendars | One-time handoff, never revisited |
| Handoff signed | Three signatures | Verbal agreement |
| Alignment with GOVERN | Accountability and training framed as controls | Training as nice-to-have |

**Minimum bar:** RACI complete, role-impact routed through HR, training plan with learner profiles and assessment, communications with SLAs, metrics with single owners, package signed, quarterly review on calendars.

## 5. Common mistakes

- **Specialist drafts and ships job-description language.** Unauthorized; HR owns. Draft and route.
- **Training plan is a single quick-start.** The quick-start is for practitioners; L&D wants prerequisites, assessment, and records.
- **Communications without an SLA.** "We'll tell them" is not a commitment.
- **Shared metric ownership.** When two functions own a metric, no one owns it.
- **Promising reinvestment commitments on behalf of management.** Almost always backfires within a quarter; stick to what has been committed.
- **Ignoring the lead layer.** Leads are the daily channel between the team and the system; their training (P3) is often what separates adoption from drift.
- **Treating the handoff as a one-time event.** Quarterly review is what keeps it true as workflow versions and org structure change.
- **Skipping the HR open-question list.** Open questions do not resolve themselves; they need named owners and target dates.
- **Freelancing on policy answers to objections (ties to exercise-03).** HR, legal, and brand own those; route.
- **Letting sunset communications be an accident.** When a workflow sunsets, how it is announced is part of the trust the specialist is rebuilding with the next workflow.

## 6. References

- NIST AI Risk Management Framework (AI RMF 1.0), **GOVERN** function — organizational accountability, training as a control, role definition: <https://www.nist.gov/itl/ai-risk-management-framework>
- NIST AI RMF **MANAGE** function — continuous improvement and role-level responsibilities around deployed AI systems.
- OWASP Machine Learning Security Top 10 — practitioner training materials should reference the attacker-facing categories mapped in mod-109 ex-05: <https://owasp.org/www-project-machine-learning-security-top-10/>
- MITRE ATLAS — background for the incident-coaching portion of the P3 curriculum: <https://atlas.mitre.org/>
- mod-108 exercise-04 — golden-set eval cited by the dashboard tour module.
- mod-109 exercise-02 — data minimisation cited in the do-not-use training module.
- mod-109 exercise-04 — governance gate taxonomy referenced in the lead's coaching module.
- mod-109 exercise-05 — risk register from which incident-coaching exercises are drawn.
- mod-110 exercise-04 — rollback procedure the lead's module covers at a high level.
- mod-111 exercise-02 — business case used to populate the reinvestment commitment section.
- mod-111 exercise-03 — OKR/KPI alignment feeding the performance-dimension section.
- mod-112 exercise-01 — SOP / runbook / playbook that modules reference.
- mod-112 exercise-02 — quick-start used as the P1 module 1 material.
- mod-112 exercise-03 — objection matrix used in the P3 curriculum.
- mod-112 exercise-04 — adoption signals the training plan uses as targets.
- mod-112 exercise-06 — certifications and credentials portfolio that informs L&D's long-horizon curriculum choices.
