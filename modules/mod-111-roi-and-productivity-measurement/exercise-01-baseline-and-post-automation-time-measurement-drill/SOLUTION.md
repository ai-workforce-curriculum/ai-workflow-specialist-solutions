# Exercise 01 — Baseline and Post-Automation Time Measurement Drill (Solution)

> Reference solution: a measurement protocol that produces a **credible, defensible time-savings claim** for one AI-automated workflow. The specialist delivers a protocol doc, a paired baseline/post dataset, and a delta reported with uncertainty, not a point estimate.

## 1. Solution overview

Leadership will ask "how much time did this save?" and the honest answer is almost never a single percentage. This solution gives the specialist a repeatable protocol so the answer is *defensible* rather than *flattering*. The protocol is five parts: (a) **define the task boundary** so "start" and "stop" are not negotiable; (b) **choose the timing method** from a decision table; (c) **collect a paired sample** — same user, same task class, two time windows; (d) **report a delta with dispersion** (CI, IQR, or at minimum min/max); (e) **list the confounds** that still apply. Section 2 is the protocol plus a fully worked illustrative example; sections 3–5 are the review gates.

Framing anchor: NIST AI RMF **MEASURE** function — measurement must be rigorous enough to inform governance decisions. This protocol is the ground-level instance of that principle.

## 2. Worked answer or implementation

### 2.1 Define the task boundary before you measure anything

Write a one-paragraph **task definition** that pins:

- **Start event** — the moment the clock begins. e.g., "ticket arrives in queue and is claimed by a rep."
- **Stop event** — the moment the clock stops. e.g., "reply is sent AND internal note is written."
- **In scope** — reading, drafting, editing, review, sending, logging.
- **Out of scope** — unrelated context switches (lunch, other tickets), tool outages.
- **Rework rule** — if the output is rejected downstream (QA bounce, customer reopens same day), the clock restarts for the rework portion and is added back.

If two team members read the task definition and would stopwatch it differently, the definition is not tight enough. Revise.

### 2.2 Decision table — which timing method

| Task shape | Visible to the system? | Duration | Recommended method | Why |
|---|---|---|---|---|
| Interactive (human-driven, tool-assisted) | Partial (LLM calls logged, browser not) | 2–20 min | Self-report diary + spot-check stopwatch | System only sees LLM latency; human wrap-up is invisible |
| Batch (fully backgrounded) | Yes (start/stop timestamps in traces) | seconds–minutes | Instrumented (observability traces — see mod-108) | Timestamps are free and precise |
| Long-form knowledge work (write, research) | No | 20 min–hours | Diary at task close + calendar reconciliation | Stopwatching is intrusive; self-report after each task is cheaper |
| Short, high-frequency (triage, classify) | Partially | <2 min | Instrumented where possible; otherwise sampled stopwatch days | Diary overhead exceeds the task |

Rule of thumb: **never rely on a single method**. Pair instrumented timestamps with a diary field so you can reconcile when they disagree.

### 2.3 Sample selection and size

- **Paired design, always first choice.** Same user does the task both pre and post, in two comparable windows (e.g., two consecutive weeks, excluding holidays). Paired design removes between-user variance; between-user variance usually dominates.
- **Sample size target:** a minimum of **n = 20 paired observations per task class** for the headline number. Below that, report the delta with the raw min/max/median and label it "pilot, directional." Above n = 50, report a 90% CI.
- **Participant mix:** at least 3 users across at least 2 experience levels. One power user is not a sample.
- **Blind what you can.** Users should not know their individual times are being compared to the pre-period. Give them the aggregate protocol, not the aggregate stakes — otherwise the Hawthorne effect inflates the delta.
- **Control for workload.** Measure the same week-of-month in both periods (end-of-quarter weeks are atypical). If seasonality is severe, run the measurement twice.

### 2.4 Paired samples — why they beat independent samples here

Between-user variance in knowledge work is large: one rep answers a ticket in 3 minutes, another in 11. If baseline and post come from different users, the AI effect is swamped by that variance. Paired design subtracts each user from themselves — the only thing left is the AI-assisted-vs-not difference, plus within-user noise (usually smaller).

Operational consequence: aim the measurement at users, not at weeks. "User A, 10 pre, 10 post" is more defensible than "40 observations before, 40 observations after."

### 2.5 Reporting — delta WITH uncertainty, never a bare point estimate

Report three numbers at minimum:

- **Baseline summary** — median or mean, plus IQR (or 90% CI if n ≥ 50).
- **Post summary** — same statistic, same window length.
- **Paired delta** — mean difference and its 90% CI (or median difference and IQR).

Also report: **n pre**, **n post**, **n users**, **measurement window dates**.

If you only have a point estimate, the rubric below marks it "not credible for a business case."

### 2.6 Worked illustrative example — "Draft outbound sales email from a brief"

> All numbers in this subsection are **illustrative**. They demonstrate the format, not real results.

**Task definition.** Start: rep clicks "draft" on a lead's brief in the CRM. Stop: rep clicks "send" OR "save as draft for review." In scope: reading brief, drafting, editing, sending. Out of scope: lead research, calendar wrangling. Rework: if lead replies "wrong person" same-day, that time is added back.

**Method.** Instrumented start/stop from the CRM extension + 10-second diary field ("rework needed? Y/N").

**Design.** Paired. Six reps, each contributes 20 pre-period emails (week of 2026-10-06) and 20 post-period emails (week of 2026-10-20). Mid-month to avoid quarter-end spike.

**Illustrative results.**

| Statistic | Baseline | Post (AI-assisted) | Paired delta |
|---|---|---|---|
| Median time per email | 6.4 min | 3.1 min | −3.3 min |
| IQR | 4.8–8.9 min | 2.4–4.2 min | — |
| Mean time per email | 7.0 min | 3.5 min | −3.5 min |
| 90% CI of paired delta | — | — | [−4.1, −2.9] min |
| Rework rate | 11% | 14% | +3 pp |
| n observations | 120 | 120 | 120 paired |
| n users | 6 | 6 | 6 |

**Narrative.** The AI draft saves roughly 3–4 minutes of median time per email. The confidence interval excludes zero. Rework ticked up by ~3 percentage points (small sample, uncertain), which is a quality-regression signal worth monitoring; the review gate for *quality* belongs to a separate measurement (reference mod-108 exercise-04 golden-set eval).

**Caveats carried forward.** (1) Week-over-week workload differed; mid-month comparison partially controls it. (2) Early-adopter bias — the six volunteers may be above-average at using the tool. (3) Rework rate direction warrants a follow-up measurement at n = 60 users before scaling.

### 2.7 Minimum viable instrumentation recipe

**If no system timestamps are available** — set up a diary. One row per task close:

- `user_id` (anon or email)
- `task_class` (one of the pre-registered task classes)
- `start_timestamp` (user enters)
- `end_timestamp` (user enters)
- `used_ai` (Y/N)
- `rework_needed` (Y/N)
- `notes` (free text, optional)

Delivery vehicle: a Google Form or Notion template with a single-tap entry on task close. Entries aging more than two hours are discarded — people forget. Train users once; audit for completeness weekly.

**If system timestamps are available** — read them from observability (see mod-108 exercise-01 for trace instrumentation). Every workflow run emits `run_start` and `run_end`. The gap between them is the automated portion. Combine with a short post-run diary field ("did you need to edit the output? how many minutes?") so you capture human wrap-up that the trace misses. Human wrap-up is almost always where real time hides.

### 2.8 Variance and confounds checklist

Before publishing a delta, confirm each is addressed:

| Confound | How it inflates the delta | Control |
|---|---|---|
| Cherry-picking easy tasks | Post-period only measures the tasks the AI handled well | Stratify by pre-registered task difficulty tag; report by stratum |
| Mixed task difficulty | One rep got easy tickets in week 2 by chance | Random assignment within rep, or stratify |
| Forgetting review/rework | Only timing the LLM call | Stop event = done + reviewed; include rework additive |
| Reinvested-time double count | Saved time filled with more tasks; "savings" counted twice | Report per-task savings AND total throughput separately; never add them |
| Early-adopter selection bias | The six who volunteered are not the median user | Repeat with a mandatory-sample follow-up before scaling claims |
| Hawthorne effect | Users work faster when they know they're being timed | Measure both pre AND post the same way; blind the stakes |
| Model/version drift | Post-period model is not the model in production next quarter | Pin the model version in the protocol; re-measure on upgrade |
| Quality regression hidden by speed | Faster but wronger | Pair the time study with an output-quality eval (mod-108 ex-04) |

### 2.9 Where to store the protocol and the data

- Protocol doc lives in the team repo next to the business case.
- Raw per-task observations live in a Google Sheet / Notion DB with explicit column types.
- Aggregated results are recomputed from raw data on demand; never store only the summary.
- Every result cited in a business case links back to the raw dataset. If the sheet is gone, the number is dead.

## 3. Validation steps

A measurement is ready to be cited when all of these are true:

1. **Task definition** fits one paragraph and would be stopwatched identically by two reviewers.
2. **Method** is chosen from the decision table (2.2) and justified in one line.
3. **Paired design** was used, OR a one-line explanation of why pairing was not feasible is on the protocol.
4. **Sample size** is at least n = 20 paired observations across at least 3 users at 2 experience levels. Smaller samples are labeled "pilot, directional."
5. **Confounds checklist** (2.8) is walked line by line with each confound marked `controlled` or `acknowledged`.
6. **Report** includes baseline, post, paired delta, 90% CI (n ≥ 50) or IQR (n < 50), n pre, n post, n users, dates.
7. **Raw dataset** is linked, not quoted.
8. **Model version** and **product version** are named.

If any line fails, the delta carries forward as *directional* only — it does not drive a business case or a quarterly scale decision.

## 4. Rubric or review checklist

| Criterion | Pass | Fail |
|---|---|---|
| Task boundary unambiguous | Start and stop events named; in/out of scope listed | "Measured time on tickets" |
| Timing method matched to task shape | Chosen from decision table with reason | Default to stopwatch for everything |
| Paired design | Same users across windows | Different users pre vs post, unacknowledged |
| Sample size defended | n stated, rationale stated, "pilot" label if small | Single-digit n reported as headline |
| Dispersion reported | 90% CI or IQR shown | Mean-only |
| Confounds walked | All 8 named, each addressed | "I accounted for noise" |
| Quality regression separately tracked | Rework rate OR mod-108 ex-04 eval cited | Time delta cited alone |
| Reproducible | Raw data + protocol linked | Only summary survives |

**Minimum bar to call the measurement "defensible":** Paired + n ≥ 20 + CI or IQR + confounds checklist walked + quality signal attached.

## 5. Common mistakes

- **Reporting mean savings with no distribution.** A 50% savings mean with a 10× IQR means half the time the tool doesn't help. Dispersion is the story.
- **Counting only the easy half of the task.** The AI drafts in 10 seconds; the human still spends 2 minutes on the review. If the stop event isn't "sent," the delta is fiction.
- **Ignoring quality regressions.** Faster outputs that get reopened downstream cost more, not less. Time deltas without quality deltas are incomplete claims.
- **Treating a one-week pilot as steady-state.** Novelty effect inflates the first weeks; measurement should include at least a two-week post window after the first two weeks of use.
- **Confusing saved time with returned time.** "We saved 3 min × 500 tasks = 25 hours/week" is only recoverable value if those 25 hours are spent on something that moves a KR. Otherwise it is slack, and slack is not money. Reference mod-111 exercise-02 for how to turn hours into a business case, and exercise-03 for how to bind the saved hours to a KR.
- **Forgetting the opportunity cost of the measurement itself.** A 6-week measurement that delays the rollout can cost more than the pilot would ever save. Pick the smallest credible n and stop.
- **Letting selection bias ride.** Early adopters are volunteers; their delta is not the organization's delta. Before a scale claim, run a mandatory-sample follow-up.
- **Hiding the model version.** The delta is tied to a specific model on a specific date. A model upgrade can erase or amplify the number; the protocol must re-run after upgrades.

## 6. References

- NIST AI Risk Management Framework (AI RMF 1.0), **MEASURE** function — framing for rigor in measuring AI system performance: <https://www.nist.gov/itl/ai-risk-management-framework>
- NIST AI RMF **MEASURE 2.1–2.3** — guidance on test sets, metrics, and context-appropriate evaluation.
- Classic time-and-motion study tradition (Frederick Taylor; later Hawthorne studies for the observer effect) — cited as general background on worker-level measurement design.
- Paired-samples statistical design — any standard introductory statistics text; the operational point here is that pairing removes between-subject variance.
- mod-108 exercise-01 (trace instrumentation) — for the instrumented path.
- mod-108 exercise-04 (golden-set eval) — for the quality-regression signal that pairs with the time delta.
- mod-111 exercise-02 — for turning the time delta into a business case.
- mod-111 exercise-03 — for binding the saved time to a KR.
