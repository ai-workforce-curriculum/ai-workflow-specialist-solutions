# Exercise 02 — Business Case Authoring for One Workflow (Solution)

> Reference solution: a **one-page business case** for a single AI workflow that a decision-maker can approve, reject, or conditionally approve in one read. Includes the template, a worked illustrative example filled end-to-end, a cost model, payback math, and a risk table with mitigations linked to module practices.

## 1. Solution overview

A good business case is not long, it is **unambiguous**. Four things must be impossible to miss: the **Ask**, the **Cost** (build + run), the **Payback**, and the **Decision owner and date**. Everything else is support. The template in section 2.1 has thirteen named fields and fits on one page. Section 2.2 shows the template filled in for a realistic illustrative workflow. Section 2.3 is the cost model with each line item sourced. Section 2.4 is the payback and NPV discussion (and when each applies). Section 2.5 is the risk table tied to mod-109, mod-110, and mod-112 practices. Section 2.6 is the decision-ready framing for yes / no / conditional. Governance framing follows NIST AI RMF **GOVERN** function — decisions have named owners, documented risks, and dated review points.

## 2. Worked answer or implementation

### 2.1 The one-page business case template

```
# Business Case: <Workflow name>
Author: <name>              Date: <YYYY-MM-DD>
Decision owner: <name/role> Decision requested by: <YYYY-MM-DD>

1. Problem
   One paragraph: what work is slow, costly, error-prone, or unscalable today?

2. Proposed workflow
   One paragraph: what will the automated workflow do, end to end?

3. Scope — INCLUDES
   - Bullet list of what is in this ask.
4. Scope — EXCLUDES
   - Bullet list of what is NOT in this ask (explicit).

5. Baseline today
   Hours/week (or $/month) of effort spent on this task today.
   Source: linked measurement protocol (reference mod-111 exercise-01).

6. Expected outcome
   - Hours/week returned (with 90% CI or range)
   - Quality signal (e.g., no regression vs today, measured via mod-108 ex-04)
   - KR impact (reference mod-111 exercise-03)

7. Cost to build
   One-time: specialist hours + platform setup + integration hours

8. Cost to run (monthly)
   See cost model in section 2.3.

9. Payback period
   Months to recover cost to build, holding run cost flat.

10. Risks and mitigations
    Table of 3–5 risks each tied to a module practice.

11. Decision requested
    Approve / reject / conditional-approve (named condition).

12. Decision owner and date
    Named person, named date.

13. Next review
    Date at which actuals will be compared to this business case
    (reference mod-111 exercise-05 quarterly ROI review).
```

### 2.2 Worked illustrative example — "Ticket triage with reply drafts"

> All numbers in this subsection are **illustrative** and internally consistent. They are NOT a real measurement.

```
# Business Case: Inbound Support Ticket Triage + Reply Draft
Author: Specialist           Date: 2026-12-11
Decision owner: VP Support   Decision requested by: 2027-01-15

1. Problem
   Support receives ~500 tickets/week. Reps spend an average of 4 minutes per
   ticket on category tagging + drafting a first reply. Backlog grows on
   Mondays; first-response SLA (24 h) is breached ~6% of weeks.

2. Proposed workflow
   On ticket arrival: classify into 5 categories (billing, access, bug,
   question, other), retrieve related KB articles, and draft a first reply.
   Rep reviews, edits, and sends. All drafts flagged as AI-assisted in the
   audit log.

3. Scope — INCLUDES
   - 5-category classifier
   - KB retrieval over the current public + internal articles
   - Draft reply generation
   - Human review gate before every send
   - Instrumented traces (see mod-108) for cost + quality monitoring

4. Scope — EXCLUDES
   - Auto-send (not in this ask)
   - Ticket resolution agents (not in this ask)
   - Non-English tickets (phase 2)

5. Baseline today
   500 tickets/week × 4 min = 33.3 hours/week.
   Source: 3-week paired measurement, n = 90 tickets, 6 reps.
   Reference mod-111 exercise-01 protocol; raw data linked.

6. Expected outcome
   - Hours returned: 20–26 hours/week (median ~23). Delta 90% CI: [1.8, 2.6] min/ticket.
   - Quality: no regression vs today on a 50-item golden set
     (measured per mod-108 exercise-04).
   - KR impact: Support KR "reduce median first-response time from 8 h to 4 h."
     Expected movement: ~2–3 hours (reference mod-111 exercise-03 alignment).

7. Cost to build
   Specialist: 3 weeks × 40 h × loaded rate.
   Platform setup: existing orchestration tier; no new tier.
   Integration: 1 week engineer time for KB retrieval + CRM webhook.
   Total one-time build (illustrative): $18,000.

8. Cost to run (monthly) — see section 2.3
   LLM tokens:         ~$620
   Retrieval infra:    ~$120
   Observability:      ~$90
   Human review time:  no change (gate uses existing rep time)
   Platform:           no incremental charge (within current tier)
   Total monthly:      ~$830

9. Payback period
   Baseline value of 23 h/week returned × 4 weeks = 92 hours/month.
   At a $55/hour loaded rate (illustrative), value = $5,060/month.
   Monthly net benefit = $5,060 − $830 = $4,230.
   Simple payback on $18,000 build = 18,000 / 4,230 ≈ 4.3 months.

10. Risks and mitigations
    See section 2.5 below.

11. Decision requested
    Conditional approval: 6-week pilot with 2 of 6 reps, then full rollout
    gated on (a) no regression on the golden set, (b) adoption ≥ 70% of
    eligible tickets, (c) run cost within 20% of forecast.

12. Decision owner and date
    VP Support. Decision requested by 2027-01-15.

13. Next review
    2027-04-15. Quarterly ROI review (reference mod-111 exercise-05).
```

### 2.3 Cost model — line items with sources

| Line | What it covers | How to estimate | Where to pin the price |
|---|---|---|---|
| Platform / licensing | Orchestration tier, low-code workflow builder seats | Current contract; incremental only | Internal procurement |
| LLM API tokens | Model inference | Estimate monthly call volume × avg input + output tokens × published $/million token price | Vendor pricing page (link to the stable page, not a specific price — prices change) |
| Retrieval infra | Vector DB, hosted embedding model | Monthly plan + usage | Vendor pricing page |
| Logging / observability | Trace storage + eval sampling | Volume × unit price for chosen tool | Vendor pricing page (reference mod-108 ex-01) |
| Human review time | Rep minutes per reviewed draft × frequency | Pre-reg from pilot | Loaded internal rate |
| Specialist build time | One-time, amortized over expected life (default 24 months) | Hours × loaded rate / 24 | Internal |

Stable LLM pricing pages to link in the actual business case:

- OpenAI pricing: <https://openai.com/api/pricing/>
- Anthropic pricing: <https://www.anthropic.com/pricing>
- Azure OpenAI pricing: <https://azure.microsoft.com/en-us/pricing/details/cognitive-services/openai-service/>
- Google Vertex AI pricing: <https://cloud.google.com/vertex-ai/generative-ai/pricing>

**Do not pin a specific $/token into the business case body.** Pin the calculation and link the pricing page. Vendor prices move; your business case must be reproducible when it does.

### 2.4 Payback, NPV, and when to use which

**Simple payback (months):** `one-time build cost / monthly net benefit`.

Use simple payback when:

- Lifetime is uncertain (new workflow, new vendor, early-stage AI capability).
- Benefits are near-term and operational.
- Decision-maker needs a 10-second summary.

**NPV / IRR:** discount future monthly benefits to present value at the organization's cost of capital. Use when:

- Horizon is 2+ years AND benefits are credible that long (e.g., shared platform investments).
- The decision competes with other multi-year capital asks.
- Finance will ask.

Rule of thumb: if the workflow is a single-step, single-team automation, **simple payback is enough**. If it is a platform, a multi-team rollout, or requires capital spend with a multi-year horizon, add NPV at the organization's cost of capital. Keep the math reproducible: the decision-maker should be able to redo it with a calculator.

**Do not** promise ROI past 12 months in a business case for a specific workflow unless (a) the measurement protocol is already running and (b) a model/version refresh plan is explicit. Model drift and vendor pricing changes make long-horizon promises risky.

### 2.5 Risk table — tied to module practices

| Risk | What goes wrong | Mitigation | Owned by / referenced module |
|---|---|---|---|
| Quality regression | Faster but wronger outputs | Golden-set eval pre-launch; weekly spot-check sample | mod-108 exercise-04, exercise-06 |
| Data leakage / compliance | Sensitive ticket content sent to a model that is out of scope | Data classification check; vendor DPA; prompt-level redaction | mod-109 workflow guardrails and data governance |
| Vendor lock-in | Prompts / tools tightly coupled to one provider | Provider-neutral SDK where feasible; prompt library versioned; exit plan in runbook | mod-110 workflow deployment and lifecycle |
| User adoption | Reps revert to manual drafting | Pilot with volunteers; enablement material; measure adoption as a leading KPI | mod-112 change management and enablement |
| Cost overrun | Token / run-rate exceeds forecast | Cost attribution dashboard; monthly cost alert at 120% of forecast | mod-108 exercise-03 cost attribution |
| Prompt / data injection | Malicious ticket content manipulates the model | Input sanitation; output guardrails; audit log on any tool call | mod-109; OWASP ML Top 10 risk 01 (input manipulation) |

Keep this to 3–5 rows in the actual business case. Pick the ones that actually apply.

### 2.6 Decision-ready framing

- **Yes** — approver signs; project enters build with the dates in field 12 and 13.
- **No** — approver signs; project is archived with the reason noted. The business case is not thrown away; it goes into the backlog with a revisit date.
- **Conditional** — approver names the condition in writing. Author restructures the ask as a pilot that proves the condition, with a date (default six to eight weeks) and a concrete success criterion. The conditional reads: *"approve a six-week pilot with 2 of 6 reps; full rollout gated on golden-set no-regression AND adoption ≥ 70% of eligible tickets AND run cost within 20% of forecast."* No open-ended conditions.

If the decision-maker writes "let's think about it" in the margin, that is a *defer*, not a conditional approval. Treat it as a no for now; schedule a follow-up with a sharpened ask.

## 3. Validation steps

A business case is ready to submit when:

1. It fits on one page (the thirteen fields; everything else is linked).
2. The **Ask**, **Cost** (build + run), **Payback**, and **Decision owner + date** are each unambiguous.
3. Baseline comes from a measurement protocol, not a guess. Reference mod-111 exercise-01; link raw data.
4. Expected outcome is reported with uncertainty (range or CI), not a point estimate.
5. Cost model line items each link to a stable pricing page or an internal rate. No hard-coded $/token.
6. Payback math reconciles — baseline × savings = returned value; net monthly benefit = returned value − run cost; payback = build / net monthly benefit.
7. Risk table has 3–5 rows, each with a mitigation that references an existing module practice (mod-108/109/110/112).
8. Decision request is yes / no / conditional. Conditional has a named condition and a review date.
9. Next review date is on calendar (reference mod-111 exercise-05).

## 4. Rubric or review checklist

| Criterion | Pass | Fail |
|---|---|---|
| One page | Thirteen fields visible; detail linked | Multi-page prose; decision hidden |
| Baseline sourced | Links to measurement protocol with raw data | "Based on team estimate" |
| Expected outcome with uncertainty | Range or CI; quality signal; KR tie | Single %; no quality signal |
| Cost model reproducible | Pricing pages linked; math shown | Hard-coded $/token; no math |
| Payback math reconciles | Build / net monthly benefit = payback | Numbers don't add up |
| Risks mapped to practices | Each risk tied to a module | "Risks: usual stuff" |
| Decision is dated and owned | Name + date for each of Ask, Cost, Decision | Missing owner or date |
| Next review on calendar | Date set; linked to quarterly ROI review | "We'll check in later" |

**Minimum bar for approvable:** Ask, Cost, Payback, Decision owner, Decision date — all unambiguous. Everything else is quality improvement.

## 5. Common mistakes

- **Inflating baseline time.** The business case stands on the baseline. If baseline is a guess, the whole document is a guess. Do the measurement first (mod-111 exercise-01) or write a two-week baseline sub-project into the ask.
- **Soft-pedaling risks.** Three to five named risks beat zero stated risks every time. A risk-free business case reads as either naive or dishonest; approvers discount it accordingly.
- **Omitting ongoing run cost.** "Payback in 2 months" with no monthly run cost is a flag. Run cost is the number that compounds; it must appear.
- **Promising ROI in quarters the approver cannot verify.** If you cannot run the quarterly ROI review (exercise-05) against this business case in Q+1 or Q+2, do not promise returns past that window.
- **Scope creep as "phase 2."** Phase 2 bullets in the scope section leak into the build plan and double the real cost. Phase 2 is a *future* business case, not a footnote in this one.
- **Pinning a specific $/token.** Vendor prices change. Pin the calculation and link the pricing page; the business case is reproducible when prices move.
- **Missing the decision owner.** A business case without a named approver has no path to yes.
- **Writing in the passive voice about risk.** "Risks will be mitigated" is not a plan. Say *who* mitigates *what* by *when*, and link to the practice (mod-109 guardrails, mod-110 lifecycle, mod-112 enablement).
- **Confusing hours saved with dollars returned.** Hours saved become dollars only when the organization can redirect them toward a KR or reduce headcount budget. Reference mod-111 exercise-03 to bind the hours to a KR, and mod-111 exercise-05 to true up actuals.

## 6. References

- NIST AI Risk Management Framework (AI RMF 1.0), **GOVERN** function — named decision owners, documented risks, dated review points: <https://www.nist.gov/itl/ai-risk-management-framework>
- NIST AI RMF **MANAGE** function — lifecycle management of AI systems including mitigation decisions.
- OWASP Machine Learning Security Top 10 — source for the compliance/injection risk rows in the risk table: <https://owasp.org/www-project-machine-learning-security-top-10/>
- MITRE ATLAS — adversarial threat landscape referenced for injection-class risks: <https://atlas.mitre.org/>
- OpenAI pricing: <https://openai.com/api/pricing/>
- Anthropic pricing: <https://www.anthropic.com/pricing>
- Azure OpenAI pricing: <https://azure.microsoft.com/en-us/pricing/details/cognitive-services/openai-service/>
- Google Vertex AI pricing: <https://cloud.google.com/vertex-ai/generative-ai/pricing>
- Standard finance texts on payback, NPV, and IRR for the capital-budgeting discussion (cited as background; any introductory corporate finance text covers the formulas).
- mod-108 exercises 01, 03, 04, 06 for the cost, quality, and HITL signals this case depends on.
- mod-109 for guardrails and data governance mitigations.
- mod-110 for deployment/lifecycle mitigations and vendor-lock-in exit plans.
- mod-111 exercise-01 for the baseline measurement protocol.
- mod-111 exercise-03 for KR alignment.
- mod-111 exercise-05 for the quarterly ROI review that trues up this case.
- mod-112 for adoption / change-management mitigations.
