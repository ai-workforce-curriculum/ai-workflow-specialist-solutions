# mod-102 / exercise-03-baseline-manual-time-measurement-drill — Solution

## Solution overview

Assumed scope: the process being baselined is **manual invoice-to-GL coding by an Accounts Payable (AP) analyst** — the analyst opens a vendor invoice in the ERP inbox, validates vendor and PO, assigns GL account and cost center, and submits for approval. This is a canonical "AI candidate" process: high volume, structured inputs, judgement-light coding decisions, and visible wait states.

Baselining matters because every ROI number later quoted for an AI intervention is anchored to the pre-intervention measurement. If the baseline is sloppy (n=1, cherry-picked instances, touch time confused with wall-clock), the ROI is indefensible under audit. The drill below produces a protocol, a dataset, and summary statistics a finance partner would accept as a starting point.

## Worked answer or implementation

### Measurement protocol

- **Unit of analysis.** One invoice processed end-to-end, from the moment it lands in the AP shared mailbox to the moment it is submitted for approver routing. Partial re-work loops count as the same observation (not a new one).
- **Data collection method.** Timestamped ticket events from the ERP workflow log, plus a stopwatch for the analyst's screen time during a 2-hour ride-along. Self-report alone is excluded — it drifts: Robinson and Bostrom's comparison of self-reported workweeks against time-diary records (BLS *Monthly Labor Review*, December 1998, "Measuring time at work: are self-reports accurate?") found average overestimates of roughly 5–10%, with the gap widening sharply for workers who claim long hours.
- **Sample size reasoning.** Minimum n=10 for this drill (power is not the point yet — we want an order-of-magnitude anchor and visible variance). For a production baseline that will underwrite an ROI claim, escalate to n>=30 so the central limit theorem gives a defensible mean, and stratify by invoice type (PO-backed vs. non-PO, domestic vs. international). The exercise dataset uses n=10.
- **Inclusion rules.** Only invoices processed under the current standard operating procedure (SOP) on normal business days; analyst must be trained and off-probation.
- **Exclusion rules.** First-of-month close spikes, system outages, invoices that triggered a fraud hold, and training instances. These are logged separately as "exception stream" so they are not silently dropped.
- **Touch vs. wait time.** **Touch time** is active analyst keystroke/mouse time on the invoice (Lean definition — value-adding or rework activity performed by the operator). **Wait time** is wall-clock elapsed time while the invoice sits idle waiting on a queue, an approver, a vendor reply, or a system batch. **Total cycle time = touch + wait**, measured per instance. Process cycle efficiency (PCE) = touch / cycle.
- **Outlier policy.** Flag any observation beyond median + 1.5 * IQR on cycle time. Do not delete — annotate the cause (e.g., "vendor master missing") and report both the raw mean and the trimmed mean. Silent trimming is the single fastest way to lose finance's trust.

### Sample dataset (n=10, synthetic)

| Obs | Invoice ID | Touch (min) | Wait (min) | Cycle (min) | Notes / exceptions |
|-----|------------|-------------|------------|-------------|--------------------|
| 1   | INV-00412  | 6.0         | 24.0       | 30.0        | PO-backed, clean match |
| 2   | INV-00413  | 7.5         | 18.0       | 25.5        | PO-backed |
| 3   | INV-00414  | 11.0        | 55.0       | 66.0        | Non-PO, cost-center lookup |
| 4   | INV-00415  | 5.5         | 15.0       | 20.5        | PO-backed, repeat vendor |
| 5   | INV-00416  | 9.0         | 40.0       | 49.0        | Split GL across two cost centers |
| 6   | INV-00417  | 8.0         | 22.0       | 30.0        | PO-backed |
| 7   | INV-00418  | 14.0        | 120.0      | 134.0       | Vendor clarification email required (flagged outlier) |
| 8   | INV-00419  | 6.5         | 20.0       | 26.5        | PO-backed |
| 9   | INV-00420  | 10.0        | 35.0       | 45.0        | Non-PO, FX conversion |
| 10  | INV-00421  | 7.0         | 28.0       | 35.0        | PO-backed |

### Summary statistics

Computed over all 10 observations (raw, no trimming):

```
touch_times = [6.0, 7.5, 11.0, 5.5, 9.0, 8.0, 14.0, 6.5, 10.0, 7.0]
wait_times  = [24.0, 18.0, 55.0, 15.0, 40.0, 22.0, 120.0, 20.0, 35.0, 28.0]
cycle_times = [t + w for t, w in zip(touch_times, wait_times)]

mean(cycle)   = 46.15 min
median(cycle) = 32.50 min
p90(cycle)    = 72.80 min   # linear interpolation, k = 0.9 * (n-1) = 8.1
p95(cycle)    = 103.40 min  # linear interpolation, k = 0.95 * (n-1) = 8.55
sum(cycle)    = 461.5 min   # total baseline effort across sample
sum(touch)    = 84.5 min
sum(wait)     = 377.0 min
touch_share   = 84.5 / 461.5  = 18.3%   # == process cycle efficiency
wait_share    = 377.0 / 461.5 = 81.7%
```

Two observations about variance: (a) the **mean (46.2 min) sits well above the median (32.5 min)** — a classic right-skew driven by Obs 7, and reporting mean alone would overstate the typical case. (b) **Touch time is remarkably stable (5.5–14 min)** while wait time swings 15–120 min; this tells us an AI intervention aimed only at shrinking touch time caps its own ROI at ~18% of cycle. Attacking wait time (auto-routing, vendor-master prefill) has a larger addressable pool.

### Roll-up: linking baseline to ROI

Carry three numbers forward to the ROI model: **median cycle (32.5 min)** as the "typical instance," **p90 (72.8 min)** as the SLA-relevant tail, and **touch share / PCE (18.3%)** as the ceiling on any touch-time-only intervention. ROI = (baseline cost per instance − post-AI cost per instance) * annual volume − AI run cost. "Cost per instance" is derived by multiplying cycle time (or touch time, depending on whether the analyst can genuinely be redeployed during wait) by fully loaded labor rate. Lean's process cycle efficiency framing makes it explicit why wait-time reduction is often the larger prize even when the AI headline is about touch-time automation.

## Validation steps

1. Re-derive the mean and median from the dataset yourself; confirm they match 46.15 and 32.50 min.
2. Recompute p90 using your tool's percentile method (linear vs. nearest-rank differ) and record which method you used — ROI reviewers will ask.
3. Confirm that touch time and wait time are recorded in separate columns and that `touch + wait = cycle` for every row.
4. Confirm the sample-size rule was stated *before* collection, not retrofitted after seeing the numbers.
5. Confirm the outlier (Obs 7) is annotated, not deleted, and that you can show both raw and trimmed means on request.
6. Confirm exclusion criteria (close spikes, outages, training instances) were applied consistently and logged.
7. Sanity-check PCE against intuition: 18% is in the typical knowledge-work range; a reported PCE above ~60% in a manual AP process should prompt you to re-check whether you captured wait time at all.

## Rubric or review checklist

| Dimension | Pass criteria | Points |
|-----------|---------------|--------|
| Protocol completeness | Unit of analysis, collection method, inclusion/exclusion, sample-size rule all stated | 20 |
| Sample-size reasoning | Explicit n chosen with justification; acknowledges n=10 is drill-only | 10 |
| Touch vs. wait separation | Columns separate; definitions match Lean conventions; cycle = touch + wait verified | 20 |
| Outlier handling | Policy stated before analysis; outlier flagged and annotated, not deleted | 15 |
| Summary-stats correctness | Mean, median, p90, p95, touch/wait share all computed correctly from the given data | 20 |
| Roll-up to ROI | Clearly connects at least one baseline statistic to a downstream ROI input | 15 |

Pass threshold: 80/100. Any single dimension scoring zero (e.g., no wait-time column at all) is an automatic fail regardless of total.

## Common mistakes

- Measuring only the fastest instance and calling it the baseline.
- Using n=1 or n=2 and reporting a single number with no variance.
- Confusing wall-clock cycle time for touch time, which inflates projected AI savings.
- Silently deleting outliers instead of annotating them.
- Self-reported stopwatch only, with no system-log cross-check; drift inflates the baseline.
- Reporting mean on a right-skewed distribution without also reporting median and p90.
- Forgetting to stratify by invoice type (PO vs. non-PO) when the AI intervention only targets one stratum.
- Baselining during month-end close and generalizing to steady-state.

## References

- Lean / Six Sigma time-study conventions: touch time, wait time, cycle time, lead time, and process cycle efficiency (PCE = value-add time / total lead time). Standard practitioner vocabulary; no single canonical URL.
- NIST AI Risk Management Framework — https://www.nist.gov/itl/ai-risk-management-framework — relevant when the baseline will underwrite a formal measurement/measure-manage claim about an AI system's performance.
- VeriSwarm (practitioner example): uses manual-time baselines as a pre-condition for ROI-bearing workflow engagements.
