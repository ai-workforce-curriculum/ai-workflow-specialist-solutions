# Exercise 04 — Industry Benchmark Critical Read Drill (Solution)

> Reference solution: a **seven-question critical-read checklist** every third-party productivity benchmark passes through before it is cited, a translation procedure for converting a surviving headline number into a local assumption with a labeled haircut, and a citations log that keeps benchmarks from becoming zombie numbers.

## 1. Solution overview

Vendor-funded and analyst reports routinely claim AI improves some task by Y%. The specialist's job is not to disbelieve them on principle — it is to **interrogate them** before they appear in a business case. This solution gives the specialist (a) a seven-question checklist (section 2.1) applied before any citation, (b) a translation procedure (section 2.2) that converts a surviving number into a usable local assumption, (c) a worked illustrative example (section 2.3) running a fictional vendor claim through the checklist, (d) a cite / cite-with-haircut / directional-only / do-not-cite decision table (section 2.4), and (e) a citations log convention (section 2.5) so numbers do not outlive the report they came from. Framing anchor: NIST AI RMF **MEASURE** function requires that measurements be rigorous and context-appropriate; third-party benchmarks are only usable if they clear that bar for *your* context.

## 2. Worked answer or implementation

### 2.1 The seven-question critical-read checklist

Every third-party benchmark cited in a business case must have all seven answered. Missing answers mean the benchmark is not usable yet.

| # | Question | Why it matters | Red flag |
|---|---|---|---|
| 1 | **Who funded or published the report, and what is their commercial interest?** | Funding source correlates with headline direction. Independent academic work is rare. | Vendor self-publication with no methodology section |
| 2 | **What is the N, and how were subjects selected?** | Small N or convenience samples (vendor's customers, volunteers) do not generalize. | N not stated; selection unspecified |
| 3 | **What is the task mix, and does it resemble our task mix?** | A 55% speedup on a benchmarked task does not transfer to a different task. | "Knowledge work" as the task description |
| 4 | **What is the comparator (baseline)?** | Comparison against a strawman baseline (humans with no tooling, or an unrealistically slow baseline) inflates the delta. | Baseline = "manual, from scratch, no copy-paste" |
| 5 | **Is the headline number a mean, median, or best-of-cohort? Is dispersion reported?** | Means are inflated by outliers. Cohort headlines hide the bottom half. | Mean-only; no CI, IQR, or histogram |
| 6 | **Was the measurement self-reported, system-captured, or expert-graded?** | Self-report overstates perceived productivity. System-captured measures only what the system sees. | "Users reported feeling ~X% faster" |
| 7 | **What time window and what version of the model/product?** | AI capabilities shift in months. A 2024 benchmark on an older model may not apply to the current one. | Model/product version not named; study date not stated |

If any one of 1, 2, 3, or 4 is unanswered, the benchmark is **not citable**. If 5, 6, or 7 is unanswered, the benchmark is citable only as *directional, not quantitative*.

### 2.2 Translation procedure — headline to local assumption

Once a benchmark survives the checklist, decide how much of its number to carry forward.

1. **Prefer the reported lower bound.** If the report gives a CI or IQR, carry the lower bound of the interval into the local business case, not the point estimate. This is the single highest-leverage discipline.
2. **If only a point estimate is reported,** apply a **labeled haircut**. Default haircut: **50%**. Label it as *"haircut: assumed 50% of reported headline; no CI available"* so reviewers see the assumption.
3. **Adjust for task match.** If the benchmark's task mix is *close but not identical* to your task mix, apply an additional 20–40% haircut. Label the reason: *"benchmark task mix is adjacent, not identical."*
4. **Adjust for model/product version.** If the report used a model older than 12 months and you are deploying on a current model, note the direction of effect but do not quantitatively adjust — run your own measurement (mod-111 ex-01). If the report used a *newer* model than you are deploying, discount further; you may not reach the headline.
5. **Record the carried number, the reasoning, and the haircut.** The business case says *"we assume X% improvement (from report Y; headline Z; haircut applied: 50% for point estimate + 25% for adjacent task mix)."* No hidden numbers.
6. **Validate with a local pilot.** Any claim carried into a business case from a benchmark must have a planned local measurement (mod-111 ex-01) in the first quarter after rollout. The benchmark is the prior; your pilot is the posterior.

### 2.3 Worked illustrative example

> The report described below is **fictional** and used here for illustration only. It is NOT a real vendor claim. Do not cite it anywhere.

**Report (illustrative):** *"Vendor X reports 47% faster code review when developers use the Vendor X IDE copilot."*

Run the seven questions:

| # | Question | Finding on the illustrative report | Pass / flag |
|---|---|---|---|
| 1 | Funder / publisher | Vendor X self-published; no third-party review | FLAG — vendor funded |
| 2 | N and selection | Stated: "150 developers across 12 companies" who opted into a beta program | FLAG — volunteer selection |
| 3 | Task mix | Stated: "pull requests ranging from 50 to 500 lines" in "web applications" | PARTIAL — matches our frontend repos; does not match our backend infra repos |
| 4 | Comparator | Stated: "same developers one week prior, without the tool" | PASS — within-subject |
| 5 | Mean / median / dispersion | Headline is a mean; no CI, no histogram | FLAG — no dispersion |
| 6 | Measurement method | "IDE-captured timestamps for PR-open to PR-approve" | PASS — system-captured |
| 7 | Model / product version | "Vendor X IDE copilot v2.3, study conducted March 2025" | PARTIAL — current product is v2.5; capability likely similar but not identical |

**Classification.** Questions 1, 2, and 5 are flagged but answered; the report is **citable as directional with a haircut**, not verbatim.

**Translation:**

- Point estimate only → default 50% haircut.
- Adjacent-task adjustment (web vs backend) for backend workflows → additional 25% haircut on those.
- For frontend workflows: `local assumption = 0.47 × 0.5 = ~23%` improvement.
- For backend workflows: `local assumption = 0.47 × 0.5 × 0.75 ≈ 18%` improvement.
- Both labeled as *"directional, pending local pilot."*

**Recorded in the business case:**

```
Benchmark source:    Vendor X white paper (illustrative), March 2025 report.
Headline:            47% faster PR review (mean; no CI; v2.3).
Carried assumption:  23% (frontend) / 18% (backend) improvement, directional only.
Haircuts applied:    50% (point estimate, no CI) + 25% (task match, backend only).
Validation plan:     Local 6-week pilot measuring PR-open to PR-approve
                     per mod-111 exercise-01 before any scale decision.
```

### 2.4 Cite / haircut / directional / do-not-cite decision table

| Report characteristics | Decision | How to cite |
|---|---|---|
| Independent, methodology clear, N ≥ 100, CI reported, task match ≥ 80%, current product version | **Cite verbatim** (lower bound of CI) | "Lower bound of reported 90% CI" |
| Vendor-funded OR N small OR point estimate only OR task match 50–80% OR version off by 6–12 months | **Cite with haircut** | Carried number + labeled haircut + reasoning |
| Any one of questions 5, 6, or 7 unanswered; vendor-funded without methodology | **Directional, not quantitative** | "Report suggests improvement; directional only; no number carried" |
| Any one of questions 1, 2, 3, or 4 unanswered OR N not stated OR comparator is a strawman OR task mix is unrelated | **Do not cite** | — |

### 2.5 Do-not-cite list — automatic rejection

- Anonymous surveys with no stated N or recruitment method.
- "Case studies" with no numbers.
- Reports with no methodology section.
- Reports that compare an AI product to a baseline of "humans doing the job with no tooling at all."
- Reports whose task mix is unrelated to the local task mix (e.g., coding benchmark to argue about contact-center productivity).
- Reports older than 24 months citing a specific model name, with no update.
- Reports with glossy infographics replacing numbers.

### 2.6 The citations log — write it down or the number dies with the report

Every external benchmark carried into a team business case is logged in a shared doc with the columns below. Pilots that disagree with the benchmark get logged as a correction so future reviewers see the discrepancy.

| Column | Example |
|---|---|
| Source URL | `https://...` |
| Publication date | 2025-03 |
| Publisher / funder | Vendor X |
| Headline claim | 47% faster PR review |
| N | 150 |
| Model / product version | v2.3 |
| Our carried number | 23% (frontend) / 18% (backend) |
| Haircut applied | 50% (CI absent) + 25% (task match, backend only) |
| Reasoning (one sentence) | "Vendor-funded, point estimate only, adjacent task mix on backend" |
| Linked business case(s) | /biz/pr-review-copilot-2026-11 |
| Local pilot result (added later) | TBD by 2027-03 |
| Status | Carried / Superseded / Retired |

**Why a log matters:** without it, numbers outlive the reports they came from and drift into fact. A citation log makes stale or disproven benchmarks visible and retractable. Reference NIST AI RMF **MEASURE 2.11** (documentation of measurements and assumptions) as the governance analog.

## 3. Validation steps

A benchmark citation is ready to appear in a business case or quarterly review when:

1. All seven checklist questions (2.1) are answered on the record.
2. The decision — cite verbatim / haircut / directional / do-not-cite — is explicit.
3. If a number is carried: it is either the reported CI lower bound, or a labeled haircut with reasoning.
4. The log entry (2.6) exists and the business case links to it.
5. A planned local pilot (mod-111 ex-01) exists for any number carried verbatim or with haircut.
6. No single claim relies on exactly one external benchmark; at least one of {local pilot, second benchmark, qualitative evidence} corroborates.

## 4. Rubric or review checklist

| Criterion | Pass | Fail |
|---|---|---|
| Seven-question checklist walked | All seven answered on the record | "It looked reasonable" |
| Decision explicit | One of four categories chosen | Soft "we think this applies" |
| Lower-bound preferred | Carried number is CI lower bound where available | Headline cited |
| Haircut labeled | Reasoning in writing, not implied | "We adjusted a little" |
| Task match assessed | Adjacent / unrelated flagged with adjustment | Task match not considered |
| Model / product version pinned | Named in the log | Unspecified |
| Citation logged | Row added with all columns filled | Number lives only in business case body |
| Local pilot planned | Date and method noted | Carried claim with no follow-through |

**Minimum bar to cite in a business case:** Questions 1–4 answered + decision explicit + haircut labeled + logged.

## 5. Common mistakes

- **Quoting the headline percentage without checking N.** A "60% improvement" on 12 subjects is not a benchmark; it is a case study.
- **Conflating "faster at the benchmarked task" with "faster at your task."** Task mix match is usually the weakest link in the citation. If the report's tasks are not yours, do not carry the number.
- **Forgetting to log the citation.** Zombie numbers — a percentage someone quoted in a deck two years ago whose source is lost. The log kills zombies.
- **Citing vendor-funded research as if it were independent.** Funding source is not disqualifying, but it must be disclosed on every use. Headline inflation is real.
- **Ignoring model/product version drift.** AI benchmarks age in months. A 2023 study on an older model may understate or overstate the current capability. Note the direction; re-validate locally.
- **Averaging two benchmarks to feel safer.** Two unverified reports averaged together are still two unverified reports. Pick the better one or do not cite.
- **Using a benchmark to replace a local pilot.** Benchmarks are priors; local pilots are posteriors. Never ship a workflow with only a benchmark citation and no local measurement plan.
- **Treating "directional, not quantitative" as "still usable for a number."** Once a benchmark is downgraded to directional, no percentage is carried. It supports the hypothesis, not the forecast.
- **Leaving the decision implicit.** "This benchmark looks good" is not a decision. Pick one of cite verbatim / haircut / directional / do-not-cite.

## 6. References

- NIST AI Risk Management Framework (AI RMF 1.0), **MEASURE** function — framing for context-appropriate rigor; MEASURE 2.11 for documentation of measurements and assumptions: <https://www.nist.gov/itl/ai-risk-management-framework>
- NIST AI RMF **MANAGE** function — connects the carried assumption to lifecycle risk management.
- Publication-bias and funding-bias literature (general background from meta-analytic methodology) — cited as the conceptual reason for Q1 of the checklist. No URL required.
- mod-108 exercise-04 (golden-set eval) — the local-measurement companion for output quality claims.
- mod-111 exercise-01 — the local pilot that validates a carried benchmark claim.
- mod-111 exercise-02 — where the carried number appears in a business case.
- mod-111 exercise-05 — where the local pilot result is compared back to the carried benchmark.
