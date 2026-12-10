# Exercise 02 — Workflow Health Dashboard Drill (Solution)

> Reference solution: the **minimum viable health dashboard** for one production workflow — five signals, SLOs expressed as ranges, five alerts with burn-rate logic, and a 10-minute daily drill. The deliverable is the dashboard spec (panels + queries + alerts) that a specialist can hand to whoever owns Grafana / Datadog / LangSmith / Langfuse dashboards.

## Solution overview

A specialist does not need a 40-panel dashboard. They need five signals they can read in under two minutes, each with a defined SLO range (tuned per workflow class), alerts that fire on burn-rate (not single samples), and a weekly ritual that turns the dashboard into tickets. This solution gives the five signals, their queries in both a trace-backend flavor (LangSmith / Langfuse) and a metrics-backend flavor (PromQL-ish / SQL), a top-row dashboard layout, five alert rules, and the daily drill.

## Implementation

Build the dashboard in this order: (1) name the five signals; (2) pick the SLO row for your workflow class; (3) wire the top-row layout and drill-down rows; (4) implement the queries in whichever backend you ship on; (5) define the five alerts with windowed thresholds; (6) schedule the 10-minute daily drill. Sections 1–6 below walk through each step.

## 1. The five signals

These are the only panels on the top row. Everything else is a drill-down.

| # | Signal | Definition | Why it matters | NIST AI RMF tie |
|---|---|---|---|---|
| 1 | **Success rate per step** | `successes / total` per step, 15-min window | Points to *which* step is dying — retrieval empty, model refusal, tool timeout | MEASURE 2.5 — accuracy/reliability |
| 2 | **End-to-end latency p50 / p95** | Wall-clock from workflow trigger to final step emit | Tracks user-perceived slowness and silent timeout behaviour | MEASURE 2.3 — performance |
| 3 | **Token usage per run (p50 / p95)** | Sum input + output tokens per root run | Early-warning for prompt drift, context bloat, retrieval over-fetch | MEASURE 2.11 — resource usage |
| 4 | **Cost per run and cost per successful outcome** | `sum(cost_usd)/runs` and `sum(cost_usd)/successful_outcomes` | Pure `$/run` hides outcome quality; `$/outcome` is the honest number | MEASURE 2.11, GOVERN 1.6 |
| 5 | **Guardrail / human-review rate** | % runs flagged by guardrail OR routed to human review | Rising rate = quality drift or novel-input drift; falling = possibly weakened filter | MANAGE 2.1 — human oversight |

All five have to be visible without scrolling. If the specialist cannot glance at five tiles and answer "is it up, slow, expensive, drifting, swamping humans?" the dashboard failed.

## 2. SLOs — ranges, not single numbers

A single number lies because workflow classes differ. Record the SLO as a range per workflow *class*, and pick the right one for this specific workflow.

| Signal | Interactive chat workflow | Async batch workflow | High-stakes gated workflow |
|---|---|---|---|
| Success rate per step | ≥ 99.0% | ≥ 99.5% | ≥ 99.9% |
| e2e latency p95 | 3 – 12 s | 30 s – 5 min | 10 – 60 s |
| Token p95 (per run) | 2k – 8k | 5k – 30k | 5k – 20k |
| Cost / run (p95) | $0.005 – $0.05 | $0.02 – $0.20 | $0.05 – $0.50 |
| Guardrail+HITL rate | ≤ 5% baseline | ≤ 5% | 5 – 40% (by design) |

**How to use these ranges:** the token, cost, and latency numbers above are illustrative anchors for the three workflow classes, derived from typical production patterns at the time of writing. They are the *starting* row — before committing them to a production SLO document, measure two weeks of baseline p50 / p95 / p99 for your own workflow and pick the tightest range you can meet at the 95th-percentile good week. Document the empirical basis next to the SLO; do not copy these illustrative numbers directly into a prod SLO without that measurement step.

Pick the row, write down the exact SLO on the dashboard header. If you cannot pick a row, you have not scoped the workflow class yet — stop and do that first.

## 3. Dashboard layout (top-row wire)

```
┌──────────────────────── Workflow: <name>  version: <v>  owner: <name> ────────────────────────┐
│ [1] Success rate / step │ [2] e2e latency p50/p95 │ [3] Tokens / run p95 │ [4] $/run · $/outcome │ [5] Guardrail+HITL % │
│   stacked by step       │   two lines, SLO shaded  │   one line, SLO line │   two bars side-by-side│   one line, SLO line │
└─────────────────────────┴──────────────────────────┴──────────────────────┴───────────────────────┴──────────────────────┘
┌───────── Row 2 — drill: per-step latency table ─────────┬───────── Row 3 — top failed traces (last 24h, 10) ──────────┐
│ step | p50 | p95 | success% | err examples (links)      │ trace_id | step_failed | model | cost | user_hash | link    │
└──────────────────────────────────────────────────────────┴──────────────────────────────────────────────────────────┘
┌─────────── Row 4 — recent version comparison (v1 vs v2) ──────────────────────────────────────────────────────────────┐
│ metric | v1 | v2 | Δ | signal (▲/▼)   — covers signals 1,2,3,4 side-by-side so promotions are visible                 │
└──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

Rules for row 2+:

- Every table row links to a trace in LangSmith / Langfuse. If you cannot click through, the panel is a report, not a tool.
- Version comparison row is non-negotiable the week after any prompt or model change.

## 4. Queries

### 4a. Vendor-neutral sketches

```
# [1] success rate per step, 15-min bucket
success_rate{step} = count(step.status="ok") / count(step)  by (step, 15m)

# [2] end-to-end latency
e2e_latency_p95 = quantile(0.95, root_span.duration_ms) by (workflow, workflow_version, 15m)

# [3] tokens per run p95
tokens_per_run_p95 = quantile(0.95, sum(input_tokens + output_tokens) by trace_id) by (workflow, 1h)

# [4] cost per run & per successful outcome
cost_per_run = sum(cost_usd) / count(root_runs)
cost_per_outcome = sum(cost_usd) / count(root_runs where verdict="ok")

# [5] guardrail + HITL rate
flag_rate = count(root_runs where (guardrail_blocked OR verdict="needs_review")) / count(root_runs)
```

### 4b. Trace-backend (LangSmith / Langfuse) flavor

- In LangSmith: use the Dashboard builder, filter on project + tag `wf_v=<version>`, group by `extra.metadata.step` for signal 1, and by model for signal 4. See LangSmith's monitoring docs.
- In Langfuse: use the built-in **Metrics** view, group by `trace.tags` for version comparison and `observation.model` for cost breakdown.

### 4c. Metrics-backend (Prometheus / SQL) flavor

```promql
# Signal 1 — step success rate
sum by (step) (rate(workflow_step_total{status="ok"}[15m]))
  / sum by (step) (rate(workflow_step_total[15m]))

# Signal 2 — e2e p95
histogram_quantile(0.95, sum by (le) (rate(workflow_e2e_duration_seconds_bucket[15m])))

# Signal 3 — tokens per run p95
histogram_quantile(0.95, sum by (le) (rate(workflow_tokens_per_run_bucket[1h])))
```

```sql
-- Signal 4 — cost per run and per successful outcome (last 24h)
SELECT
  workflow_version,
  COUNT(*)                              AS runs,
  SUM(cost_usd) / COUNT(*)              AS cost_per_run,
  SUM(cost_usd) FILTER (WHERE verdict='ok') / NULLIF(COUNT(*) FILTER (WHERE verdict='ok'), 0)
                                        AS cost_per_outcome
FROM workflow_runs
WHERE ts > now() - interval '24 hours'
GROUP BY workflow_version;
```

## 5. Alert policy (five alerts — no single-sample alerts)

| # | Alert | Condition | Window | Severity |
|---|---|---|---|---|
| A1 | Step success-rate SLO burn | `success_rate{step=*} < SLO` for 15 of last 30 min | rolling 30 min | page (prod) / ticket (non-prod) |
| A2 | e2e latency regression | p95 latency > upper SLO bound for 30 min AND > 2× last-7d median | 30 min | ticket |
| A3 | Token bloat | p95 tokens-per-run > 1.5× rolling-7d p95 for 2 h | 2 h | ticket |
| A4 | Cost anomaly | daily spend > budget OR 7-day moving avg > prior-week avg × 1.2 | 24 h | ticket |
| A5 | Guardrail/HITL surge | flag rate > baseline + 2× stddev for 1 h | 1 h | ticket |

Rules:

- **No alert fires on a single sample.** All thresholds require a sustained window or burn ratio. One slow request is not a page.
- **Severity ladder, not single-tier.** Only A1 pages by default; the rest open a ticket or Slack ping. Over-paging erodes signal.
- **Alerts know the workflow version.** Every alert includes `workflow_version` in its grouping key so a bad deploy pages against the new version, not the aggregate.

## 6. The 10-minute daily drill

Run this every morning (workflow owner) + every Monday for the whole week:

1. **Minute 0–1: Top row scan.** Any of the five signals outside SLO? Note which.
2. **Minute 1–4: Row 2 drill.** For the offending signal, open row 2 or row 3 — which step and which trace? Open two example traces in LangSmith / Langfuse.
3. **Minute 4–6: Compare v1 vs v2.** Open row 4. Did this signal change at the last deploy? Is it a regression or a new baseline?
4. **Minute 6–8: Triage.**
   - If SLO breach caused by a known change → file a revert/mitigation ticket.
   - If unknown cause → file an investigation ticket referencing the two trace links.
   - If signal looks fine but noisy → tune the alert window, not the SLO.
5. **Minute 8–10: Close the loop.** If the issue repeats a prior failure, add a row to the golden-set (see exercise 04) or an item to the HITL queue (see exercise 06).

## Validation steps

You are done when the dashboard answers all five canonical questions in under two minutes:

1. **Is it up?** Signal 1 ≥ SLO across all steps.
2. **Is it getting slower?** Signal 2 p95 inside SLO range; row 4 shows no regression vs previous version.
3. **Is it getting more expensive?** Signal 4 cost-per-run AND cost-per-outcome both inside budget.
4. **Is quality drifting?** Signal 5 at or below baseline; linked to today's HITL queue size.
5. **Is the human workload sane?** Signal 5 HITL% × run count = reviewer hours < reviewer capacity.

Plus:

- **Alert dry-run**: deliberately introduce a regression in staging. The right alert (and only that alert) fires within its stated window.
- **Drill cadence**: at least one drill log entry per weekday for two weeks, each ending in either "no action" or a linked ticket.

## Rubric or review checklist

| # | Item | Level |
|---|---|---|
| 1 | Top row covers all five signals, no more, no less | MUST |
| 2 | SLO is a range chosen by workflow class, written on the header | MUST |
| 3 | Signal 4 shows both $/run and $/successful outcome | MUST |
| 4 | Signal 5 is on the top row (not hidden) | MUST |
| 5 | Panels link through to individual traces | MUST |
| 6 | Five alerts, all windowed or burn-rate, none single-sample | MUST |
| 7 | Alerts grouped by `workflow_version` | MUST |
| 8 | Row 4 version-comparison present and reviewed after every deploy | SHOULD |
| 9 | A documented daily/weekly drill with a cadence | MUST |
| 10 | Dashboard answers the five canonical questions in under two minutes | MUST |
| 11 | NIST AI RMF MEASURE / MANAGE functions mapped per signal | SHOULD |

## Common mistakes

- **Measuring only latency and error rate.** That is a web-app dashboard, not a workflow dashboard. Missing tokens, cost, and quality means prompt drift and silent degradation go unseen for weeks.
- **Treating cost as a finance concern.** Cost per outcome is a product quality metric. If it's not on the top row, the specialist isn't looking at it.
- **Alerting on single samples.** One slow run or one error ≠ a problem. Use windows or burn rates. The dashboard is not an exception tracker.
- **40-panel dashboard with no story.** More panels ≠ more insight. Five on top, drill-downs below.
- **No version grouping.** Without `workflow_version` as a grouping key, you cannot tell whether yesterday's deploy improved or broke anything.
- **Dashboard without a drill cadence.** A dashboard nobody reads is not an observability investment, it is a sunk cost. Schedule the drill.
- **Guardrail/HITL rate hidden below the fold.** This signal is the first to move on prompt-injection waves and content drift. Put it on the top row.
- **One SLO fits all workflows.** A chat copilot and a nightly batch workflow have different latency budgets. Pick ranges by class.

## References

- NIST — *AI Risk Management Framework (AI RMF 1.0)*, MEASURE and MANAGE functions: <https://www.nist.gov/itl/ai-risk-management-framework>
- Google SRE — *Service Level Objectives* (burn-rate alerting pattern): <https://sre.google/workbook/alerting-on-slos/>
- Google SRE — *The Four Golden Signals* (as a comparison baseline): <https://sre.google/sre-book/monitoring-distributed-systems/>
- LangSmith — *Monitoring and dashboards*: <https://docs.smith.langchain.com/observability/how_to_guides/dashboards>
- Langfuse — *Metrics & analytics*: <https://langfuse.com/docs/analytics/overview>
- OpenTelemetry — *Semantic conventions for Generative AI*: <https://opentelemetry.io/docs/specs/semconv/gen-ai/>
- OWASP — *Machine Learning Security Top 10*: <https://owasp.org/www-project-machine-learning-security-top-10/>
- MITRE — *ATLAS*: <https://atlas.mitre.org/>
