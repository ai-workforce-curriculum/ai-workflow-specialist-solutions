# mod-102 / exercise-05-assist-vs-automate-vs-agent-boundary-drill — Solution

## Solution overview

The words "assist," "automate," and "agent" are used interchangeably in product
marketing, which is dangerous when you are designing a workflow that touches
money, customers, or regulated data. The drill forces a specialist to pick one
of the three modes for a given process step and justify the choice against
concrete axes: reversibility, input variance, cost of error, governance
exposure, task structure, and success measurability. Getting the boundary
right matters because each mode implies a different control surface: assist
depends on reviewer attention, automate depends on upfront policy, and agent
depends on runtime guardrails and decision provenance. This solution supplies
working definitions, a scoring rubric, and six worked classifications so a
learner can cross-check their own answers.

Assumed scope: the rubric is applied per *process step*, not per end-to-end
workflow. A single workflow can mix modes (e.g., assist for drafting + automate
for sending within policy + agent only for exception handling).

## Worked answer or implementation

### Definitions (locked for this exercise)

| Mode     | Decision authority on the hot path                  | Characteristic signal                                    |
| -------- | --------------------------------------------------- | -------------------------------------------------------- |
| Assist   | Human. AI produces a suggestion or draft.           | Every instance has a human commit step.                  |
| Automate | System, inside a pre-approved deterministic policy. | AI step (if any) feeds rules; no per-instance human.     |
| Agent    | AI, inside runtime guardrails.                      | AI chooses the next tool call; path is not pre-enumerated. |

### Scoring rubric

Score each axis 0 to 2. Sum, then map to a band. Any axis marked "hard stop"
overrides the sum.

| Axis                           | 0 (favors assist)                 | 1 (favors automate)               | 2 (favors agent)                   | Hard stop                                             |
| ------------------------------ | --------------------------------- | --------------------------------- | ---------------------------------- | ----------------------------------------------------- |
| Reversibility of the action    | Irreversible, external            | Reversible within policy          | Reversible or sandboxed            | Irreversible + unbounded impact -> never agent        |
| Input variance                 | Low, templated                    | Medium, schema-bounded            | High, open-ended                   | None                                                  |
| Cost of a wrong action         | High (legal, safety, cash > cap)  | Medium (rework, small refund)     | Low (draft text, internal note)    | High cost + no approval step -> not automate, not agent |
| Governance / regulatory load   | Heavy (PHI, PII, financial, SOX)  | Moderate (internal policy)        | Light (internal productivity)      | Regulated decision -> assist or automate-with-audit   |
| Task structure                 | Single deterministic step         | Multi-step but pre-enumerable     | Open-ended, tool choice required   | None                                                  |
| Measurability of success       | Subjective, needs human judgment  | Objective, rule-checkable         | Objective + online eval available  | No measurable success -> not agent                    |

Score bands: 0 to 3 -> assist. 4 to 7 -> automate. 8 to 12 -> agent, provided
no hard stop applies. If a hard stop applies, downgrade one level and add the
missing control.

### Decision tree (equivalent view)

```mermaid
flowchart TD
    A[Process step] --> B{Irreversible AND over policy cap?}
    B -- yes --> ASSIST[Assist: require human commit]
    B -- no --> C{Input variance and next-step choice open-ended?}
    C -- no --> D{Regulated or audited decision?}
    D -- yes --> AUTO1[Automate with audit log + rule gate]
    D -- no --> AUTO2[Automate]
    C -- yes --> E{Success measurable + guardrails enforceable?}
    E -- no --> ASSIST2[Assist: human stays on hot path]
    E -- yes --> AGENT[Agent: scoped tools, budget, approval for high-impact calls]
```

### Worked classifications

| # | Process step                                                                 | Classification | Score (R / V / C / G / S / M) | Deciding factors                                                                                    | Required guardrails                                                                                                           |
| - | ---------------------------------------------------------------------------- | -------------- | ----------------------------- | --------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| 1 | Summarize a Slack thread on demand for a user                                | Assist         | 2 / 2 / 2 / 2 / 2 / 0 = 10 but hard stop on M (no objective success) | Output is prose for a human reader; "correct" is subjective; no external action.                   | Show source links; let user discard; do not auto-post the summary back to the channel.                                        |
| 2 | Extract named fields from a vendor PDF into an AP system                     | Automate       | 1 / 1 / 1 / 1 / 1 / 2 = 7     | Schema-bounded output; rule-checkable (totals must match line items); high volume; reversible pre-payment. | Confidence threshold -> human review queue on low confidence; hash + store source doc; audit log of extracted vs. posted values. |
| 3 | Post a refund to a customer card up to $500 for a verified service outage   | Automate       | 0 / 1 / 1 / 0 / 1 / 2 = 5 with hard stop softened by cap | Irreversible cash movement, but bounded by policy cap and verified trigger; no open-ended planning needed. | Hard cap enforced in code (not prompt); duplicate-refund check; immutable audit; break-glass human review above cap or on anomaly. |
| 4 | Approve a PR after CI passes, for a doc-only change in a non-prod repo      | Automate       | 1 / 1 / 1 / 1 / 1 / 2 = 7     | Deterministic policy (path allowlist + CI green); reversible via revert.                             | Branch protection still required; auto-approval bot identity distinct from humans; scoped to allowlisted paths.               |
| 5 | Triage a suspected security incident across EDR, SIEM, and a ticketing tool  | Agent          | 2 / 2 / 1 / 1 / 2 / 1 = 9     | Open-ended investigation path; which tool to call next depends on prior findings; success measurable via MTTR and false-positive rate. | Read-only tool scopes by default; write actions (isolate host, revoke token) require human approval; full action trace; budget on tool calls; eval harness. |
| 6 | Draft a performance review from manager notes and 1:1 transcripts            | Assist         | 0 / 2 / 1 / 0 / 1 / 0 = 4 but hard stops on G and M | Governance exposure (employment decision); success is subjective; irreversible reputational impact if wrong. | Manager must edit and sign; never auto-send; retain source attribution; comply with local employment law on AI-assisted review disclosure. |

Legend for score columns: R reversibility, V variance, C cost of error, G
governance, S structure, M measurability.

Where governance is the deciding factor (rows 3 and 6), the NIST AI Risk
Management Framework's Govern and Manage functions are the useful reference:
they require documented oversight roles and risk response for the specific
deployment context.

## Validation steps

1. Re-apply the rubric to each of your six classifications with a day's gap.
   If any classification flips, your rubric or your scoring is ambiguous —
   tighten the axis definition, not the answer.
2. For every step you labeled "agent," confirm at least one guardrail is
   named for each of: tool scope, action approval, budget, and audit trail.
   Missing any of the four means you have not actually scoped an agent.
3. For every step you labeled "automate," confirm the policy is expressible
   as code or configuration, not as a prompt instruction. If the only control
   is "the model is told not to," it is not automation.
4. For every step you labeled "assist," confirm there is no path by which
   the system acts externally without a human commit. Auto-send is the
   anti-pattern here.
5. Check the hard-stop rules explicitly: any irreversible financial, legal,
   safety, or employment action classified as agent must have a bounded cap
   plus a human approval step above that cap. If it does not, downgrade.
6. Cross-check against NIST AI RMF Govern/Manage: can you name the human
   role accountable for each step? If not, the classification is incomplete
   regardless of mode.

## Rubric or review checklist

- Definitions: all three modes are defined before use, and the definitions
  distinguish by decision authority on the hot path. (pass/fail)
- Rubric axes: at minimum reversibility, input variance, cost of error,
  governance, task structure, and measurability are present. Missing any
  one is a fail. (pass/fail)
- Hard stops: irreversible high-impact actions are explicitly excluded from
  unbounded agent mode. (pass/fail)
- Worked classifications: at least four, ideally six, covering a mix of
  cash, security, HR/people, document extraction, and productivity. (1 point
  per diverse domain, cap 4)
- Guardrails: every agent and automate classification names concrete
  guardrails (cap, approval, audit, tool scope). (1 point per classification,
  cap 6)
- Boundary justification: each classification cites which axis or hard stop
  drove the decision, not vibes. (1 point per classification, cap 6)
- Stability: re-running the rubric produces the same answer. (pass/fail)

## Common mistakes

- Calling every LLM-driven step an "agent" because it uses a model.
- Naming no guardrails for agent classifications; "we'll add logging later."
- Ignoring reversibility and focusing only on model capability.
- Automating irreversible cash movement with no policy cap or duplicate check.
- Treating the prompt as the policy; relying on "the model is told not to."
- Classifying open-ended drafting tasks as automate because they are
  "repetitive," when success is actually subjective and needs a human commit.
- Forgetting governance: employment, lending, healthcare, and legal decisions
  carry oversight obligations regardless of model quality.
- No measurable success criterion for an agent, which makes guardrails and
  eval impossible.

## References

- NIST AI Risk Management Framework — https://www.nist.gov/itl/ai-risk-management-framework
  (Govern and Manage functions, used for oversight accountability in rows 3 and 6.)
- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
  (Relevant where agent tool use introduces input-manipulation and
  output-integrity risks on write actions.)
