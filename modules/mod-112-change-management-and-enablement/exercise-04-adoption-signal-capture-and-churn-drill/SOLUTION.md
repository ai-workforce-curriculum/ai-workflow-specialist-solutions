# Exercise 04 — Adoption Signal Capture and Churn Drill (Solution)

> Reference solution: define the **adoption signals** worth capturing for one AI-assisted workflow, instrument them, set thresholds that trigger action, and connect the signals to the pause / scale / sunset decisions already defined in the playbook (exercise-01 P-sections).

## 1. Solution overview

Adoption is not "did we launch it." Adoption is "do the right users, using it for the right tasks, continue to use it, and are they better off." Churn is the inverse — users who tried it and stopped, or users who use it in ways we cannot trust. The specialist's job is to measure both honestly and act on them on a cadence.

This solution defines six signal categories, concrete metrics per category, where each signal lives (instrumented vs. self-report), threshold levels (green / yellow / red), and the action playbook that fires when a threshold is crossed. It uses `support-copilot` as the running example.

The exercise sits inside NIST AI RMF **MEASURE** (quantitative monitoring) and **MANAGE** (continuous improvement / sunset). Measurement is the enablement team's feedback loop — without it, adoption decisions are vibes.

## 2. Worked answer or implementation

### 2.1 Six categories of adoption signal

No single metric captures adoption. We use six:

1. **Reach** — who is using it at all.
2. **Depth** — how deeply it is used by those who use it.
3. **Quality of use** — are users operating the workflow the way the SOP intends.
4. **Outcome** — does it produce the value the business case promised (ties to mod-111).
5. **Sentiment** — do users want to keep using it.
6. **Churn** — who stopped, and why.

If a signal cannot be put in one of these six categories, it is probably not an adoption signal.

### 2.2 Signal catalog

Each row names the metric, the category, the source, the cadence, and the green / yellow / red thresholds.

| # | Signal | Category | Source | Cadence | Green | Yellow | Red |
|---|---|---|---|---|---|---|---|
| 1 | % of eligible users with ≥ 1 run / week | Reach | Instrumented | Weekly | ≥ 70% | 40–70% | < 40% |
| 2 | Weekly active users trend (4-week rolling) | Reach | Instrumented | Weekly | Flat or up | Down 5–15% | Down > 15% |
| 3 | Runs per active user per week (median) | Depth | Instrumented | Weekly | ≥ workflow design target | 50–100% of target | < 50% of target |
| 4 | % of in-scope tasks routed through the workflow (among eligible) | Depth | Instrumented or sampled | Weekly | ≥ 60% | 30–60% | < 30% |
| 5 | Agent edit-rate on drafts (% of drafts edited > 25%) | Quality of use | Instrumented | Weekly | 20–40% | 40–60% or <10% | > 60% |
| 6 | Citation-click-through rate | Quality of use | Instrumented | Weekly | ≥ 30% | 15–30% | < 15% |
| 7 | Skipped-workflow rate on eligible tasks | Churn (partial) | Instrumented | Weekly | < 15% | 15–30% | > 30% |
| 8 | Outcome delta vs. baseline (time per ticket) | Outcome | mod-111 ex-01 measurement | Monthly | Within 10% of business-case projection | 10–30% off | > 30% off or regressed |
| 9 | Quality-of-output index (golden eval pass rate) | Outcome | mod-108 ex-04 | Nightly | ≥ 0.92 | 0.85–0.92 | < 0.85 |
| 10 | NPS-style "would you miss this tool" score | Sentiment | Pulse survey | Quarterly | ≥ +30 | 0–+30 | < 0 |
| 11 | Open feedback theme concentration (one topic > 40% of complaints) | Sentiment | `copilot-feedback` queue | Weekly review | No single-theme > 25% | Single-theme 25–40% | > 40% |
| 12 | 30-day churn rate (users with ≥ 3 runs in month M-1 and 0 in month M) | Churn | Instrumented | Monthly | < 10% | 10–25% | > 25% |
| 13 | Complaint-rate (user-filed feedback / 1k runs) | Churn / Quality | Feedback queue | Weekly | At or below baseline | 1–2× baseline | > 2× baseline |
| 14 | Governance escape-rate (runs that fire a guardrail or an incident) | Quality of use / Safety | mod-109 ex-01 + SIEM | Weekly | ≤ baseline | 1–2× baseline | > 2× baseline |

Edit-rate is **not monotonic**: too high means the draft is unreliable; too low means the agent is rubber-stamping (quality floor at risk). This is why both tails are flagged.

### 2.3 Where the signal lives (instrumentation)

- **Instrumented signals** (1–7, 9, 12, 14) are emitted by the workflow, retrieved from the observability stack (mod-108 ex-01), and rendered on a single **adoption dashboard** (one page, four quadrants: reach / depth / quality / outcome). The dashboard is linked from the quick-start, the SOP, the runbook, and the stakeholder recurring review.
- **Measurement signals** (8, the time-savings delta) use the protocol from mod-111 ex-01 (paired, with uncertainty). These are monthly, not continuous.
- **Self-report signals** (10, 11, 13) come from the pulse survey and the `copilot-feedback` queue.

All signals have an owner. Instrumented: the specialist. Measurement: the specialist with the business owner. Self-report: the enablement lead (shared with exercise-05's L&D partner where relevant).

### 2.4 Survey instrument (pulse, quarterly)

A short pulse survey keeps the sentiment line honest.

```
Quarterly pulse — support-copilot
(anonymous, 5 questions, 2 minutes)

1. How often did you use support-copilot in the last 30 days?
   [ Never / 1–3 times / Weekly / Daily ]

2. If we removed it tomorrow, how would you feel?
   [ Relieved / Indifferent / Disappointed / Very disappointed ]
   (The "would miss" signal is the share who answer Very disappointed; alternative to a raw NPS.)

3. In the last 30 days, which did you experience most often (choose one)?
   [ Drafts were useful / Drafts needed heavy edit / Drafts were off-topic / Didn't use enough to say ]

4. Pick up to two reasons you have NOT used it more.
   [ Didn't fit my ticket mix / Trust / Slow / Access / Policy / Habit / Other ]

5. One sentence: what would make this more useful to you?
   [ free text ]
```

The survey is the honest counterweight to "weekly active users trending up" — reach can be up while sentiment is down, and the survey catches that.

### 2.5 Action playbook — what fires at each threshold

Thresholds exist so adoption decisions are reproducible and not personality-driven. When a signal crosses a threshold, these actions fire.

**Signal 1 (reach %) and 2 (WAU trend)**

- **Yellow.** Specialist reviews with enablement lead within 7 days. Identify whether this is a segment issue (specific team dropped off) or a workflow issue.
- **Red.** Full adoption review. Options: (a) scope reduction (drop cold segments); (b) targeted re-enablement (exercise-02 refresher); (c) sunset path if the business case no longer closes.

**Signal 3, 4 (depth)**

- **Yellow.** Shadow 3 users; review the SOP for friction; update the quick-start.
- **Red.** Depth collapse is usually a trust problem — treat as a quality signal, re-open governance gates 5/6.

**Signal 5 (edit rate), both tails**

- **Too high (red).** Draft quality is failing — pin the model, re-measure golden eval, check for regression (runbook §C from exercise-01).
- **Too low (red).** Users are rubber-stamping. This is a safety problem. Re-train the three-gate review with reminders; consider adding a mandatory pause before the send tool; sample recent sends for a quality review.

**Signal 6 (citation CTR)**

- **Yellow.** Check that the citation UX is still working (regression test); confirm with a few users whether they are using citations silently.
- **Red.** Either users don't trust the citations enough to click, or the citations are off — review grounded-eval recent regressions.

**Signal 7 (skipped-workflow rate)**

- **Yellow.** Capture reasons via a one-click skip reason selector in the UI.
- **Red.** Honest conversation — the workflow may not fit the actual task mix. Consider scope reduction or sunset.

**Signal 8 (outcome)**

- **Yellow.** Re-measure using the protocol in mod-111 ex-01 at n ≥ 50 before taking action; the delta may be noise.
- **Red.** Business case does not close. Route to the playbook's P3 (cost) or to a sunset decision in the next quarterly review.

**Signal 9 (quality eval)**

- See exercise-01 runbook §C and playbook P2. Red = pause within 60 minutes for safety-adjacent regressions.

**Signal 10 (NPS-style)**

- **Yellow.** Qualitative review of free-text responses; look for themes.
- **Red.** Adoption cannot be force-fed. Decide whether to invest (targeted re-enablement) or retrench (narrow scope).

**Signal 11 (theme concentration)**

- **Yellow.** Fix the theme (KB update, prompt revision, UX). Communicate the fix in the enablement channel.
- **Red.** Same as yellow, faster, with explicit "we heard you" communication; theme-dominant complaints that don't get fixed poison sentiment.

**Signal 12 (30-day churn)**

- **Yellow.** Interview three churned users. Not a survey — a 15-minute call. Capture reasons.
- **Red.** Pattern search in interviews; if a cohort pattern emerges (role, tenure, task mix), decide whether it is in-scope for this workflow at all.

**Signal 13 (complaint rate)**

- See exercise-01 playbook P5; theme-dominant → scoped fix, diffuse → wider adoption review.

**Signal 14 (governance escape rate)**

- **Yellow.** Sample the escapes; file the categories as backlog items.
- **Red.** This is a Gate 5 / Gate 4 posture change — rate above baseline means the threat model is shifting or a guardrail regressed. Specialist opens gate review.

### 2.6 Churn definition and churn interviews

**Churn definition (used):** a user with ≥ 3 runs in month M−1 and 0 in month M. This is deliberately conservative — a tighter threshold would over-count holiday-style gaps.

**Churn interviews.** When red fires on signal 12, three interviews. One template question set:

```
1. Was there a specific moment you stopped using it?
2. If yes, what happened?
3. If no, how would you describe the drift?
4. What would bring you back (without naming features)?
5. Anything else you want me to know?
```

The interviews are not surveys. Interviews catch what surveys cannot. Three is enough to find the pattern or to confirm diffuse causes.

### 2.7 Review cadence

| Cadence | Who | What |
|---|---|---|
| Nightly | Automated | Signal 9 (quality eval); page on red |
| Weekly | Specialist + enablement lead | Signals 1–7, 11, 13, 14 on the adoption dashboard |
| Monthly | Specialist + business owner | Signals 8, 12 |
| Quarterly | Specialist + business owner + L&D lead (exercise-05) | Pulse survey (signal 10) + rollup |

The weekly review is 15 minutes. If it is longer than that, the dashboard is wrong, not the review.

### 2.8 Honest reporting

- Report signals as a trend plus a threshold, not a snapshot. "WAU 142, down from 158 two weeks ago, yellow" tells a story; "WAU 142" does not.
- Report mixed states clearly — "Reach green, depth yellow, sentiment yellow, outcome green" is a legitimate state and requires a specific response per signal.
- Never aggregate the six categories into a single adoption score. The aggregate hides the actionable details.
- Publish the dashboard where stakeholders can see it. A dashboard the specialist shares selectively is a credibility risk.
- Note data quality caveats on the dashboard: holiday weeks, instrumentation gaps, sample sizes below the pilot threshold.

### 2.9 Sunset decision

An adoption review that fires red on outcome (8) for two consecutive quarters, or that fires red on both reach (1) and sentiment (10), triggers a **sunset review**. The question is not "can we fix it" but "is the business case still open." Sunset is a legitimate outcome — it clears capacity, honors prior investment, and preserves the specialist's credibility for the next workflow. The sunset itself is a change-management artifact (announcement + reason + alternative + retention rules); the template lives next to the SOP.

## 3. Validation steps

A reviewer can call the adoption capture "ready" when:

1. All six categories are instrumented or self-reported, with named owners.
2. Every signal has a source, a cadence, and green / yellow / red thresholds — none left as "we'll see."
3. The adoption dashboard renders all instrumented signals on a single page, visible to stakeholders.
4. Edit-rate (or equivalent quality-of-use signal) has thresholds for **both** tails.
5. Action playbooks fire from thresholds, not from vibes, and route to the existing playbook sections from exercise-01.
6. Churn definition is written down (not implicit) and churn interviews are scheduled, not just planned.
7. A pulse survey instrument exists and is scheduled.
8. Dry-run: given a historical week where the workflow had a mixed state (one signal red, two yellow, three green), the actions from the playbook produce the right next step.
9. Weekly review happens weekly and takes ≤ 20 minutes. If it slips, instrument it or trim it.
10. Quarterly L&D touchpoint is scheduled (exercise-05).

## 4. Rubric or review checklist

| Criterion | Pass | Fail |
|---|---|---|
| Six-category coverage | Reach, depth, quality-of-use, outcome, sentiment, churn all present | One category missing |
| Threshold discipline | Green / yellow / red for every signal | "We'll know it when we see it" |
| Both tails flagged where relevant | Edit rate has too-high AND too-low thresholds | Only one tail |
| Instrumented vs. self-report mix | Both represented; dashboard shows both | Only instrumented, no sentiment |
| Churn defined | Tight, operational definition | "Users who left" |
| Action playbook complete | Each red/yellow fires a specific action | Red/yellow collect dust |
| Honest reporting | Trend + threshold shown; no fake composite score | Single "adoption" number |
| Dashboard public to stakeholders | Linked from all enablement docs | Dashboard is gated |
| Cadence realistic | Weekly ≤ 20 min; monthly, quarterly on calendar | Monthly becomes quarterly then dies |
| Sunset path exists | Explicit, templated | "We'll figure it out if it's bad" |
| Connected to playbooks | Signals route to exercise-01 P-sections | Parallel universe |
| Alignment with NIST AI RMF | MEASURE + MANAGE referenced | Not referenced |

**Minimum bar:** six categories, thresholds set, dashboard live, weekly review scheduled, churn definition written, pulse survey scheduled, sunset path exists.

## 5. Common mistakes

- **Reach-only reporting.** WAU up masks depth collapse, quality erosion, and silent churn.
- **Single composite adoption score.** Hides the exact signal that would have told you what to do.
- **Edit rate as a one-tailed metric.** Low edit rate is not a good signal — it is a safety risk (rubber-stamping) that masquerades as efficiency.
- **No action playbook.** Thresholds without actions become dashboard decoration.
- **Confusing survey data with interview data.** Surveys at scale, interviews for three real conversations; neither replaces the other.
- **Measuring outcome with a point estimate.** Use the protocol from mod-111 ex-01; the delta without uncertainty is not evidence.
- **No sunset path.** Workflows that cannot be sunset accumulate until the specialist's bandwidth collapses.
- **Treating complaint volume as the whole story.** Volume without theme analysis is noise; most useful information is in the themes.
- **Hiding the dashboard.** If stakeholders cannot see adoption, they will build their own picture from anecdotes.
- **Ignoring governance-escape rate.** Adoption without a safety counterweight invites a regression that destroys adoption anyway.
- **Running the quarterly L&D touchpoint without the L&D partner from exercise-05.** The sentiment and churn data only translate to action if the people who own learning design hear them.

## 6. References

- NIST AI Risk Management Framework (AI RMF 1.0), **MEASURE** and **MANAGE** functions — framing for monitoring and continuous improvement of deployed AI systems: <https://www.nist.gov/itl/ai-risk-management-framework>
- OWASP Machine Learning Security Top 10 — governance-escape signal (14) ties to the attacker-facing categories: <https://owasp.org/www-project-machine-learning-security-top-10/>
- MITRE ATLAS — context for the attacker-facing portion of signal 14: <https://atlas.mitre.org/>
- mod-108 exercise-01 — instrumentation for all event-driven signals.
- mod-108 exercise-04 — golden-set eval (signal 9).
- mod-109 exercise-01 — guardrail layers that produce signal 14's events.
- mod-109 exercise-04 — governance gates referenced by escalation rows in the action playbook.
- mod-109 exercise-05 — OWASP LLM Top 10 register that informs signal 14 responses.
- mod-110 exercise-04 — rollback path referenced from signal 8 and 9 red responses.
- mod-111 exercise-01 — baseline/post-automation measurement protocol used for signal 8.
- mod-111 exercise-02 — business case this exercise's outcome signal reports back to.
- mod-111 exercise-03 — OKR/KPI alignment the outcome signal maps to.
- mod-112 exercise-01 — SOP / runbook / playbook that the action column routes to.
- mod-112 exercise-02 — demo and quick-start that targeted re-enablement amplifies.
- mod-112 exercise-03 — objection playbook updated from the post-conversation loop that pairs with this one.
- mod-112 exercise-05 — HR / L&D coordination that owns quarterly sentiment follow-through.
