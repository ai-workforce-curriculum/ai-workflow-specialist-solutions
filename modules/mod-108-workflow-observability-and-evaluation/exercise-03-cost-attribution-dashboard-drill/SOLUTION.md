# Exercise 03 — Cost Attribution Dashboard Drill (Solution)

> Reference solution: a focused **LLM cost-attribution dashboard** — the record schema, eight canonical slices, a unit-economics panel, three budget alerts, and a short set of cost controls the dashboard should drive. The deliverable is a dashboard spec a specialist hands to the owner of Grafana / Datadog / a BI tool, plus a `prices.yaml` sitting next to the workflow code.

## Solution overview

Observability is not the same thing as cost accountability. A health dashboard answers "is it up and sane?" (see exercise 02); a cost-attribution dashboard answers "who, what, why, and is it worth it?" per workflow, per step, per model, per tenant. This solution defines the cost record, specifies the eight canonical panels that make spend legible, adds a unit-economics view that compares `$/successful outcome` to the manual baseline, and names the three budget alerts that matter. Pricing itself lives in a code-adjacent `prices.yaml` — never hard-coded in SQL.

## Implementation

Build the dashboard in this order: (1) stand up the cost record schema and the ingest path that feeds it; (2) pick the data source (OTel GenAI preferred, vendor-native fallback, provider usage API as last resort); (3) build the eight canonical panels in your BI tool or trace backend; (4) wire the three budget alerts; (5) write the cost-controls review doc so each red panel has a named lever. Sections 1–5 below cover each step.

## 1. The cost record (schema)

Every workflow run emits one cost record per LLM call (and one rollup per root run). This table lives in the warehouse; its rows come from trace-backend export (LangSmith, Langfuse) or an OTel GenAI collector pipeline.

| Column | Type | Notes |
|---|---|---|
| `ts` | timestamp | run end time |
| `trace_id` | string | links back to LangSmith / Langfuse |
| `workflow_name` | string | e.g. `support_copilot` |
| `workflow_version` | string | e.g. `v2025-12-10` |
| `step_name` | string | `retrieve`, `rerank`, `generate`, `verify`, ... |
| `model_provider` | string | `openai`, `anthropic`, `bedrock:anthropic`, ... |
| `model_name` | string | exact model string returned by the API |
| `input_tokens` | int | billable input tokens |
| `output_tokens` | int | billable output tokens |
| `cached_input_tokens` | int | 0 if provider does not support cached reads |
| `cost_usd` | numeric(12,6) | computed from `prices.yaml` at call time |
| `tenant_id` | string | business unit or tenant (hashed if sensitive) |
| `user_id_hashed` | string | SHA-256(user_id + env salt) |
| `trigger_source` | enum | `scheduled`, `user`, `api`, `replay` |
| `status` | enum | `ok`, `needs_review`, `failed` |
| `latency_ms` | int | per LLM call |
| `verdict` | enum | root-run outcome (joined from the root row) |

**Computed at ingest**, not in the dashboard:

- `cost_usd` is computed in the workflow process before the span is exported. Pulls from `prices.yaml`:

```yaml
# prices.yaml — lives next to the workflow code, version-controlled
# All prices in USD per 1,000,000 tokens unless noted. KEEP IN SYNC with vendor pages.
# The zeros below are deliberate placeholders — fill from the vendor pricing pages
# linked in References, and re-verify at each quarter's finance review (prices
# shift quietly, and cached-input rates in particular get added or re-tiered).
providers:
  anthropic:
    "claude-haiku-4-5-20251001":
      input_per_mtok: 0.0           # replace from pricing page
      output_per_mtok: 0.0
      cached_input_per_mtok: 0.0
  openai:
    "gpt-4o-mini":
      input_per_mtok: 0.0
      output_per_mtok: 0.0
      cached_input_per_mtok: 0.0
```

```python
# cost.py
import yaml

with open("prices.yaml") as f:
    PRICES = yaml.safe_load(f)["providers"]

def compute_cost_usd(provider: str, model: str,
                     input_tokens: int, output_tokens: int,
                     cached_input_tokens: int = 0) -> float:
    p = PRICES[provider][model]
    billable_in = max(0, input_tokens - cached_input_tokens)
    return (
        billable_in       * p["input_per_mtok"]        / 1_000_000
      + cached_input_tokens * p["cached_input_per_mtok"] / 1_000_000
      + output_tokens     * p["output_per_mtok"]       / 1_000_000
    )
```

Do **not** hard-code unit prices in SQL. Prices drift; the dashboard must stay honest without a schema change. (Point readers to the OpenAI and Anthropic pricing pages in References.)

## 2. Where the data comes from

- **Preferred**: OTel GenAI spans with `gen_ai.usage.input_tokens` / `gen_ai.usage.output_tokens` → OTel collector → warehouse.
- **Vendor-native fallback**: LangSmith run metadata (`extra.metadata.cost_usd`, `input_tokens`, `output_tokens`) or Langfuse observations (`usage.input`, `usage.output`, `cost_details.total`), exported nightly to the warehouse.
- **Last resort**: provider usage API (e.g. OpenAI usage export) joined to app logs on `trace_id`. Fragile — join keys often break.

## 3. The eight canonical slices

Every panel answers a specific question, has a sketch query, and has a chart type.

### 3a. Spend over time, stacked by workflow
- **Q**: Where did this week's spend go?
- **SQL**:
```sql
SELECT date_trunc('day', ts) AS day, workflow_name, SUM(cost_usd) AS spend
FROM workflow_costs
WHERE ts > now() - interval '30 days'
GROUP BY 1, 2;
```
- **Chart**: stacked bar, daily.

### 3b. Cost per run (p50 / p95) by workflow
- **Q**: Which workflow has runaway per-run cost?
- **SQL**: percentile_cont(0.5) and (0.95) of `sum(cost_usd) group by trace_id`, outer-grouped by workflow.
- **Chart**: two-line chart per workflow.

### 3c. Cost per *successful* outcome by workflow
- **Q**: What does one shipped unit of value cost?
- **SQL**:
```sql
WITH runs AS (
  SELECT trace_id, workflow_name, SUM(cost_usd) AS run_cost, MAX(verdict) AS verdict
  FROM workflow_costs GROUP BY 1, 2
)
SELECT workflow_name,
       SUM(run_cost) / NULLIF(COUNT(*) FILTER (WHERE verdict='ok'), 0) AS cost_per_outcome
FROM runs GROUP BY 1;
```
- **Chart**: bar chart. If a workflow has a high `$/run` but low `$/outcome`, it is fine. The opposite is a red flag.

### 3d. Token mix (input vs output vs cached) per model
- **Q**: Are we paying full freight when we could be caching?
- **SQL**: `sum(input_tokens), sum(output_tokens), sum(cached_input_tokens) group by model_name`.
- **Chart**: stacked bar per model.
- **Signal**: output-token share > 40% for retrieval-heavy workflows = possible prompt bloat.

### 3e. Top 10 most expensive traces (last 24h / 7d)
- **Q**: Which single runs burn the most and why?
- **SQL**: `order by sum(cost_usd) desc limit 10`, join to trace link.
- **Chart**: table with click-through to LangSmith / Langfuse.

### 3f. Cost by tenant / business unit
- **Q**: Who is paying for this, and is the split what we told finance?
- **SQL**: `sum(cost_usd) group by tenant_id, workflow_name`.
- **Chart**: stacked bar.

### 3g. Model-mix shift over time
- **Q**: Did we silently upgrade to a pricier model?
- **SQL**: `sum(cost_usd), count(*) group by model_name, date_trunc('day', ts)`.
- **Chart**: 100% stacked area.
- **Signal**: a provider auto-upgraded the alias (e.g. `claude-3-haiku` → `claude-3-5-haiku`) and $/run jumped 40% overnight — this panel is how you spot it.

### 3h. Unit economics — cost per successful outcome vs. baseline
- **Q**: Is this workflow actually cheaper than the thing it replaced?
- **SQL**: `cost_per_outcome` from 3c, joined against a manual-baseline constant pulled from a `baselines.yaml`:

```yaml
# baselines.yaml — human-assisted baseline cost of the task the workflow replaces
baselines:
  support_copilot:
    manual_cost_per_resolution_usd: 0.0  # fill from avg handle time × loaded wage for a support rep
  rfp_summarizer:
    manual_cost_per_summary_usd: 0.0     # fill from avg summary hours × loaded wage for an analyst
```

- **Chart**: two bars per workflow — automated vs manual — side by side, with ratio called out.

## 4. Budget alerts

Three alerts. More than three is noise.

| # | Alert | Condition | Severity |
|---|---|---|---|
| B1 | Daily spend over budget | `sum(cost_usd) today > daily_budget` | page owner, ticket finance |
| B2 | Trend creep | `avg($/run, 7d) > avg($/run, prior 7d) × 1.2` | ticket |
| B3 | Model-mix shift | share of spend attributable to a model class rises > 20pp in 24h | ticket |

B3 is the one most teams miss. It catches the silent-upgrade case.

## 5. Cost controls the dashboard should drive

A cost dashboard that only reports is a receipt. The point is to drive changes. Each panel has a lever:

| Panel | Lever when red |
|---|---|
| 3b Cost per run | Lower `max_tokens`; shorten prompts; cut retrieval top-k |
| 3c Cost per outcome | Improve quality upstream; cut retries; add deterministic validator before LLM |
| 3d Token mix | Enable prompt caching (Anthropic cached reads / OpenAI cached input); move system prompt to cached prefix |
| 3f Tenant split | Charge-back / per-tenant quota |
| 3g Model mix | Pin model names (no aliases); downgrade drafting to cheaper tier |
| 3h Unit economics | If `$/outcome` > manual baseline, kill or de-scope the workflow |

The specialist's monthly review walks the eight slices once and files at most three cost-reduction tickets. No speculative optimisations — only panels that are actually red drive work.

## Validation steps

You are done when:

1. **Attribution query**: given a random Monday morning, the dashboard answers "where did $X of last week's spend go?" in under five minutes with a tenant, workflow, model, and step breakdown.
2. **Price-change simulation**: changing one price in `prices.yaml` and redeploying moves every historical row forward correctly in the next ingest cycle (or, if prices are recorded at write time, a note on the dashboard shows the as-of price).
3. **Silent-upgrade detection**: a test scenario where model alias flips mid-week (same name, different underlying model, different price) fires B3 within 24 hours.
4. **Unit economics present**: panel 3h renders a ratio against the manual baseline for every workflow with a baseline recorded. Missing baselines are flagged, not hidden.
5. **One lever per red panel**: for every panel currently red, the specialist can point to the cost control row (section 5) they would try first.

## Rubric or review checklist

| # | Item | Level |
|---|---|---|
| 1 | Cost record schema includes `workflow_name`, `workflow_version`, `step_name`, provider, model, tokens, cost, tenant, status | MUST |
| 2 | `cost_usd` computed from a versioned price table next to code, not hard-coded in SQL | MUST |
| 3 | `cached_input_tokens` captured when the provider supports it | SHOULD |
| 4 | Dashboard has cost-per-run AND cost-per-outcome panels | MUST |
| 5 | Dashboard has a model-mix-over-time panel | MUST |
| 6 | Dashboard has a tenant/business-unit slice | MUST |
| 7 | Top-10 expensive traces are clickable to the trace UI | SHOULD |
| 8 | Unit-economics panel (automated vs manual) present for every covered workflow | MUST |
| 9 | Three budget alerts: daily budget, trend creep, model-mix shift | MUST |
| 10 | Each panel has a named cost-control lever in the review doc | SHOULD |

## Common mistakes

- **Reporting total spend only.** "We spent $X" is not attribution. Without workflow, model, and tenant splits, nothing gets fixed.
- **Treating cost as `flat $/token`.** Pricing varies by 10–100× across model tiers and between input, cached-input, and output tokens. One rate = one wrong number.
- **Ignoring cached-input credits.** Anthropic prompt caching and OpenAI cached-input discounts can move $/run by >50% on retrieval-heavy workflows. If `cached_input_tokens` is always 0, you are leaving money on the table and the dashboard is lying.
- **No `$/successful outcome` view.** `$/run` × high failure rate hides the real unit cost. Cost per successful outcome is the honest number.
- **Hard-coding prices in SQL.** Every price change requires a dashboard edit, nobody updates them, finance reconciles against vendor invoices and finds a gap.
- **No model-mix-over-time panel.** Silent model upgrades (alias drift, provider-side default changes, A/B rollouts) only show up in a time-series of model share, nowhere else.
- **Reporting without a lever.** If a red panel does not map to a cost control the specialist actually owns, the dashboard is a complaint form.
- **Alerting on absolute daily spend only.** Catches blowouts, misses creep. Add the week-over-week ratio alert (B2) and the mix-shift alert (B3).

## References

- OpenAI — *Pricing* (authoritative for model unit prices): <https://openai.com/api/pricing/>
- Anthropic — *Pricing*: <https://www.anthropic.com/pricing>
- Anthropic — *Prompt caching*: <https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching>
- OpenAI — *Prompt caching*: <https://platform.openai.com/docs/guides/prompt-caching>
- LangSmith — *Cost tracking and token usage*: <https://docs.smith.langchain.com/observability/how_to_guides/log_llm_trace>
- Langfuse — *Model usage & cost*: <https://langfuse.com/docs/model-usage-and-cost>
- OpenTelemetry — *Semantic conventions for Generative AI*: <https://opentelemetry.io/docs/specs/semconv/gen-ai/>
- NIST — *AI Risk Management Framework*, GOVERN 1.6 (resource allocation), MEASURE 2.11 (resource usage): <https://www.nist.gov/itl/ai-risk-management-framework>
- OWASP — *Machine Learning Security Top 10*: <https://owasp.org/www-project-machine-learning-security-top-10/>
