# mod-102 / exercise-01-process-discovery-intake-and-interview-drill — Solution

## Solution overview

This solution gives learners a reusable intake template and interview script for qualifying a candidate business process for AI-assisted automation. It teaches how to capture enough BPMN-adjacent structure (trigger, actors, inputs, outputs, variability, exceptions) to decide whether a process is worth automating, and how to probe stakeholders for the signals that distinguish a good candidate from a trap. Assumed scope: a 30-45 minute discovery intake plus one 45-minute stakeholder interview, producing a one-page qualification artifact — not a full process mining engagement. Use this at the top of the intake funnel, before any solution shaping or model selection. The worked example uses an invented but realistic process ("weekly sales-pipeline hygiene report") so learners can compare their answers to a concrete filled template.

## Worked answer or implementation

### a) Reusable intake template

| Field | Prompt | Notes |
|---|---|---|
| Process name | Short noun phrase | One line |
| Business owner | Name, role, org | Must be a single accountable person |
| Operators | Who executes the work today | Role + headcount |
| Trigger | Event or schedule that starts the process | Scheduled, event-driven, or ad-hoc |
| Frequency and volume | Runs per week; items per run | Drives ROI math |
| Cycle time | Wall-clock and hands-on minutes per run | Use Lean time-study split (value-add vs. wait) |
| Inputs | Systems, documents, data | Note format and authority of record |
| Outputs | Artifacts, downstream consumers | Who gets blocked if it is late or wrong |
| Decision points | Where humans currently judge | Rule-based vs. judgment-based |
| Variability | How often the "happy path" applies | Percent of runs that deviate |
| Exceptions and failure modes | What goes wrong and who notices | Include recovery path |
| Data sensitivity | PII, PHI, regulated, confidential | Drives data-handling constraints |
| Current pain | Why it is being raised now | Cost, latency, error rate, morale |
| Success metric | How we will measure improvement | Must be measurable pre/post |
| Constraints | SLAs, audit, residency, tooling | Hard limits on solution shape |
| AI risk flags | Autonomy, reversibility, blast radius | Map to NIST AI RMF Govern/Map functions |

### b) Filled example — "Weekly sales-pipeline hygiene report"

| Field | Value |
|---|---|
| Process name | Weekly sales-pipeline hygiene report |
| Business owner | Director of RevOps |
| Operators | Two RevOps analysts, ~6 hours each per week |
| Trigger | Scheduled: every Friday 09:00 local |
| Frequency and volume | 1 run/week; ~1,800 open opportunities reviewed |
| Cycle time | 12 hours wall-clock, ~10 hours hands-on |
| Inputs | CRM opportunity export (CSV), sales-rep notes field, prior-week report |
| Outputs | Slide deck + exception list emailed to sales leadership before Monday forecast call |
| Decision points | Flag stale deals, flag deals with missing close date, flag amount anomalies |
| Variability | ~85% of opportunities follow fixed rules; ~15% need judgment (e.g., renewal vs. new logo) |
| Exceptions | CRM export fails (~monthly); reps dispute flags (~5 per week) |
| Data sensitivity | Confidential commercial data; no PII beyond rep names; not regulated |
| Current pain | Analysts miss their Friday deadline ~1 in 4 weeks; forecast call starts cold |
| Success metric | On-time delivery rate from 75% to 98%; analyst hours from 12 to <4 per week |
| Constraints | Must keep auditable record of every flag; CRM is system of record |
| AI risk flags | Low autonomy (human reviews before send); reversible; small blast radius |

### c) Interview script

Grouped by theme. Ask open-ended first, then probe.

1. Trigger — "What makes this work start? Is it a clock, an event, or someone asking?"
2. Trigger — "What happens if the trigger is missed by a day?"
3. Actors — "Walk me through everyone who touches this between start and finish."
4. Inputs — "Where does each input come from, and which system is the authority of record?"
5. Inputs — "How often is an input missing, late, or in the wrong format?"
6. Variability — "Out of the last ten runs, how many followed the happy path end-to-end?"
7. Failure modes — "Tell me about the last time this process produced a wrong answer. How was it caught?"
8. Downstream impact — "Who is blocked or embarrassed if this is late or wrong?"
9. Data sensitivity — "Is any of the data here regulated, contractual, or customer-identifying?"
10. Feasibility — "If a junior hire shadowed you for a week, could they do 80% of this unaided?"
11. Success metric — "What number, measurable today, would move if we fixed this?"
12. Constraints — "What would make you veto any solution regardless of ROI?"

### d) Sample answers — good vs. red-flag

- Q3 Actors — Good: "Analyst A pulls the export, Analyst B reviews exceptions, Director approves, Ops sends." Red-flag: "It depends; whoever is around."
- Q6 Variability — Good: "Eight of ten; the two exceptions were a renewal and a channel deal." Red-flag: "Every run is different." (High variability often means the process is not yet stable enough to automate.)
- Q7 Failure modes — Good: "Two weeks ago we double-counted a deal; the rep flagged it Monday and we issued a correction." Red-flag: "We would not know if it was wrong." (No feedback loop means no safe rollout path.)
- Q9 Data sensitivity — Good: "Commercial-confidential, no PII, retained 7 years per finance policy." Red-flag: "I am not sure, probably fine."
- Q11 Success metric — Good: "On-time delivery rate, tracked in our ops dashboard." Red-flag: "It will just feel better."

## Validation steps

1. Confirm every field in your intake template is filled or explicitly marked "unknown — follow-up."
2. Confirm the trigger, frequency, and cycle time are quantified, not adjectives.
3. Confirm at least one measurable success metric exists with a current baseline.
4. Confirm data sensitivity is classified against your org's data policy.
5. Confirm AI risk flags cover autonomy, reversibility, and blast radius (NIST AI RMF Map function).
6. Confirm your interview script has at least one question per theme listed in the rubric.
7. Dry-run the script against your filled example and verify every intake field could be sourced from an answer.

## Rubric or review checklist

Total: 25 points. Pass threshold: 18.

| Criterion | Points |
|---|---|
| Intake template covers all 16 fields listed above | 5 |
| Filled example is internally consistent (volumes, cycle time, and success metric align) | 4 |
| Trigger, frequency, and cycle time are quantified | 3 |
| Data sensitivity is classified, not hand-waved | 2 |
| AI risk flags address autonomy, reversibility, and blast radius | 3 |
| Interview script covers all 8 themes with 8-12 questions | 4 |
| At least 3 questions include worked good vs. red-flag answers | 2 |
| Success metric is measurable with a stated baseline | 2 |

## Common mistakes

- Picking a process the interviewee does not actually own, so answers are second-hand.
- Quantifying volume but not variability, hiding the 15% that will break automation.
- Treating "save time" as a success metric with no baseline.
- Skipping data sensitivity because the process "feels internal."
- Conflating trigger (what starts it) with input (what feeds it).
- Accepting "every run is different" without probing — usually the speaker means 20%, not 100%.
- Omitting the downstream-consumer question, so blast radius is unknown.
- Writing leading interview questions that confirm the automation hypothesis.

## References

- NIST AI Risk Management Framework — https://www.nist.gov/itl/ai-risk-management-framework (used for the Govern/Map framing of autonomy, reversibility, and blast radius)
- OMG BPMN 2.0 (Business Process Model and Notation, Object Management Group) — used for trigger/actor/decision-point vocabulary
- Lean / Six Sigma time-study conventions — used for the value-add vs. wait split in cycle-time capture
- ICE and RICE prioritization frameworks — referenced by name for downstream qualification after intake
