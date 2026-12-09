# Exercise 04 — Governance Awareness and Gate Routing Drill (Solution)

> Reference solution: a governance-gate inventory, a routing table, and a worked set of scenarios so the AI Workflow Specialist can **recognize which gates apply** to a new workflow and **route each one to the correct owner** without stalling the build.

## Overview

This solution gives the specialist an operational view of governance as a set of ten concrete gates, each with an owner, an input artifact, a decision rule, and a lifecycle stage. The routing rubric in section 3 turns "which gates apply?" from a judgment call into a checklist, and the worked scenarios in section 5 exercise that rubric on real-shaped asks (including one that routes back to the deferral contract). The deliverable is the one-page checklist in section 7, which is meant to live inside every workflow's rollout plan.

## 1. What a "governance gate" is

A governance gate is a checkpoint that must clear **before** a workflow may advance to the next stage (design → build → stage → prod → scale). Each gate has:

- an **owner** (the role that decides pass/fail),
- an **input artifact** (what the specialist brings),
- a **decision rule** (what "pass" looks like),
- a **lifecycle stage** at which it must clear.

Gates are not optional and are not the specialist's to decide. The specialist's job is to recognize which gates apply, prepare the input artifact, and route.

## 2. Gate inventory (the ten gates to know)

| # | Gate | Owner | Input artifact the specialist brings | Decision rule | Stage |
|---|---|---|---|---|---|
| 1 | **Data classification & minimization** | Data Governance | Data map: fields in, fields out, retention, classification per field | No PII/PHI/regulated field processed without legal basis + minimization | Design |
| 2 | **Privacy / DPIA** | Privacy / Legal | DPIA or privacy screen if personal data touched | Risk ≤ accepted threshold; DSR path exists | Design |
| 3 | **Acceptable use & model policy** | Governance / Responsible AI | Use-case memo: purpose, users, model, outputs | Use-case falls under approved category; model on allow-list | Design |
| 4 | **Security review** | Security | Threat model: trust boundaries, auth, secrets, prompt-injection surface | No high-severity finding open; mitigations accepted | Build → Stage |
| 5 | **Content / safety guardrails** | Trust & Safety | Guardrail config (PII redaction, toxicity, prompt-injection filter) + sample outputs | Guardrails produce expected redactions; no bypass in sample | Stage |
| 6 | **Evaluation / quality gate** | Workflow specialist + business owner | Offline eval set + results; online metric + threshold | Pass rate ≥ SLA for the use-case tier | Stage → Prod |
| 7 | **Human-in-the-loop / reversibility** | Governance + Sponsor | Action inventory: reversible vs irreversible; HITL design for irreversibles | All irreversible actions have a human gate or dry-run mode | Stage → Prod |
| 8 | **Cost & rate limits** | Platform / Finance | Projected tokens/min, $ / run, $ / month; back-off plan | Within platform tier; alerts wired | Stage → Prod |
| 9 | **Audit / logging / retention** | Compliance + Platform | Logging plan: step inputs/outputs, redaction, retention | Retention matches policy; audit trail is queryable | Prod |
| 10 | **Change management & enablement** | Program / Change Mgmt | Runbook, training, rollback plan, comms | Users trained; runbook on call surface; rollback rehearsed | Prod → Scale |

## 3. Routing rubric (which gates apply to this workflow?)

Walk the rubric in order. Every "yes" adds a gate. Do not skip a row because another seems bigger.

1. **Does the workflow touch personal data (any field tied to a person)?** → +Gate 1, +Gate 2.
2. **Does it touch regulated data (PHI, financial, export-controlled, kids' data)?** → +Gate 1, +Gate 2 **mandatory DPIA**, +likely sector-specific review.
3. **Does it use any model/provider not on the approved list?** → +Gate 3 **before build**.
4. **Does the workflow send data outside the current trust boundary (cross-region, external SaaS, new processor)?** → +Gate 4, +Gate 1.
5. **Does the workflow produce text/image/audio that reaches a customer or the public?** → +Gate 3, +Gate 5.
6. **Does a step take an action that is hard to reverse (payment, external send, ticket close, data delete)?** → +Gate 7.
7. **Is the workflow expected to run > N times/day or to call paid APIs > $X/month?** → +Gate 8.
8. **Is the workflow going to prod?** → +Gate 4, +Gate 6, +Gate 9 are always required.
9. **Will it be rolled out to >1 team or named as a program?** → +Gate 10.
10. **Any novel scenario (first of its kind for this org)?** → +escalate to Responsible-AI review as a standing slot in Gate 3.

If zero rows match, the workflow is probably not AI-governed material (no model, no personal data, no irreversible action). Still document — "no gates triggered" is an artifact.

## 4. Routing procedure (per gate)

1. **Name the gate** from the inventory.
2. **Open the ticket in the owner's queue** (not a side channel). Use the owner's intake form if one exists.
3. **Attach the input artifact** named in section 2.
4. **State the stage the workflow is in** and the stage it is blocking.
5. **Set an SLA expectation** (business days, per the role's published SLA, not your own guess).
6. **Record the ticket ID and status** in the workflow's rollout plan. The rollout plan has a row per applicable gate.
7. **Do not advance stages** until the gate is cleared or an explicit, written exception is on file.

## 5. Worked scenarios

### Scenario A — "Summarize customer support tickets into a weekly trend report for product managers."
- Personal data? Yes (ticket text may contain customer identifiers). → Gates 1, 2.
- External provider? Assume approved LLM. → Gate 3 not blocking but acceptable-use memo filed.
- Customer-facing output? No (internal PMs). → Gate 5 scoped to internal tone / PII leakage only.
- Irreversible action? No (report is read-only). → Gate 7 not triggered.
- Prod? Yes. → Gates 4, 6, 9 mandatory.
- Scale to many teams? Not yet. → Gate 10 deferred.
- **Routing:** Data Governance (1), Privacy (2), Responsible-AI (3 memo), Security (4), T&S (5 — PII redaction only), self + sponsor (6), Compliance/Platform (9).

### Scenario B — "Auto-reply to inbound sales emails using the house tone."
- Personal data? Yes. → Gates 1, 2.
- Customer-facing output? **Yes.** → Gates 3, 5 **mandatory**.
- Irreversible action? **Yes** — email send. → Gate 7 **mandatory** (human review or scored-confidence auto-send with on/off).
- Approved model? Check. If yes → proceed; if no → Gate 3 is the blocker.
- **Routing:** Privacy, Responsible-AI, Security, T&S, HITL design to Governance+Sponsor, Cost (volume), Audit, and Change Mgmt (sales enablement).

### Scenario C — "Internal, read-only Q&A over public marketing docs for new hires."
- Personal data? Only names in the doc author list (low). → Gates 1, 2 lightweight.
- External provider? Approved. → Gate 3 passed by inheritance.
- Customer-facing? No. → Gate 5 minimal.
- Irreversible? No. → Gate 7 not triggered.
- Prod? Yes. → Gates 4, 6, 9.
- **Routing:** fast-track path — the gate load is light but still documented.

### Scenario D — "A copilot that can pull PHI from the EHR to help a clinician draft a note."
- PHI → Gate 1 (minimization) + Gate 2 **DPIA mandatory** + sector-specific review.
- Customer/patient-facing output through the clinician → Gates 3, 5.
- Irreversible? Note written to chart → Gate 7, **must have clinician sign-off** before chart commit.
- **Routing + escalation:** this is not a self-serve build. Escalate to Governance and Legal before build begins; likely **deferred** per exercise 01, trigger 2.

## 6. Anti-patterns to avoid

- **"Let's ask forgiveness in stage."** No. Gates clear at the stage they belong to. Gate 1 (data) in stage is too late — the data has already been collected.
- **Routing to an individual, not a queue.** Owners rotate; tickets outlive people.
- **Bundling gates into one ticket.** Each owner needs its own artifact and its own decision; a single bundle guarantees it stalls on the slowest reviewer with no visibility into which.
- **Using self-serve as a substitute for review.** "The platform allows it" ≠ "governance has approved it."
- **Treating guardrail passes as evaluation passes.** Guardrails (Gate 5) and quality evals (Gate 6) are different gates with different owners.

## 7. One-page checklist (paste into the rollout plan)

- [ ] Data map complete; classifications per field (Gate 1)
- [ ] DPIA / privacy screen filed if personal data (Gate 2)
- [ ] Use-case memo filed; model on allow-list (Gate 3)
- [ ] Threat model reviewed; findings closed or accepted (Gate 4)
- [ ] Guardrails configured + sample outputs reviewed (Gate 5)
- [ ] Offline eval set + results attached; SLA threshold met (Gate 6)
- [ ] Irreversible actions behind human-in-the-loop or dry-run (Gate 7)
- [ ] Cost / rate plan with alerts (Gate 8)
- [ ] Audit logging + retention configured and verified (Gate 9)
- [ ] Runbook, training, rollback rehearsed (Gate 10)

## 8. Rubric alignment

- **Inventory is concrete, not abstract:** each gate has owner + artifact + rule + stage.
- **Routing is procedural:** sections 3 and 4 produce a repeatable path from ask → routed tickets.
- **Scenarios cover easy + hard + deferred cases:** section 5 exercises the rubric on realistic asks, including one that routes back to the deferral contract (exercise 01).
- **Fits on one page as a working checklist:** section 7 is the artifact the specialist carries from design to prod.

## Implementation

To apply gate routing on a real workflow:

1. **Walk the ten-row rubric** (section 3) in order against the ask. Every "yes" adds one or more gates to the rollout plan.
2. **Create the per-gate rows** in the rollout plan with: gate number, owner queue, input artifact owed, ticket ID (filled when opened), status, SLA expectation.
3. **Open each ticket** in the owner's queue per the routing procedure (section 4). One gate = one ticket = one owner. No bundles.
4. **Attach the exact input artifact** named in section 2 — not a summary, not a link to "the design doc."
5. **Block stage promotion** on the gates whose decision stage matches the current → next transition. Design → Build blocks on Gates 1–3; Stage → Prod blocks on Gates 4–9; Prod → Scale blocks on Gate 10.
6. **Record written exceptions**, not verbal ones. If an owner waives a gate, the waiver and its scope are stored in the rollout plan.
7. **Carry the one-page checklist** (section 7) at every rollout review. If any item is unchecked at the corresponding stage, the review ends.

## Validation

The gate routing is complete when all of the following hold:

- Every "yes" row from section 3's rubric has a **corresponding row in the rollout plan** with ticket ID and status.
- No gate is **routed to an individual** — every ticket sits in a team queue.
- No gate is **bundled** with another — each has its own artifact and its own decision.
- Every **irreversible action** in the workflow is behind a human-in-the-loop or dry-run gate (Gate 7 is explicit).
- Prod promotion has **Gates 4, 6, 9 cleared** at minimum; the one-page checklist (section 7) matches.
- The scenarios in section 5 can each be re-routed by a new reader using only sections 2 and 3.
- The one-page checklist fits on **one printed page** and is attached to the rollout plan.

## Common mistakes

- **"Ask forgiveness in stage."** Gate 1 (data) and Gate 2 (privacy) must clear in **design**, not stage — by stage the data has already been collected under whatever classification you guessed.
- **Routing to a person, not a queue.** Owners rotate; tickets outlive people. Always use the owner's intake queue.
- **Bundling gates.** One ticket for "governance review" stalls on the slowest reviewer with no visibility into which gate blocked.
- **Confusing guardrails with evaluation.** Gate 5 (content/safety guardrails) and Gate 6 (quality eval) are different gates with different owners. Passing one does not imply the other.
- **Treating self-serve platform access as approval.** "The platform allows it" ≠ "governance has approved it." The platform enforces infrastructure policy; the gate owners enforce use-case policy.
- **Skipping Gate 10 for a program rollout.** A workflow that rolls to one team can skip change management; a program rollout cannot. Missing Gate 10 is how pilots never become durable adoption.
- **Not escalating novel scenarios.** First-of-its-kind use cases need a Responsible-AI slot in Gate 3 — defaulting to the standard path hides risk from the people meant to see it.

## References

- NIST, *AI Risk Management Framework (AI RMF 1.0)*: <https://www.nist.gov/itl/ai-risk-management-framework>
- NIST, *Generative AI Profile (AI 600-1)*: <https://www.nist.gov/itl/ai-risk-management-framework/nist-ai-rmf-playbook>
- European Union, *EU AI Act (official overview)*: <https://artificialintelligenceact.eu/>
- OECD, *AI Principles*: <https://oecd.ai/en/ai-principles>
- OWASP, *Top 10 for LLM Applications*: <https://owasp.org/www-project-top-10-for-large-language-model-applications/>
- ISO/IEC 42001, *AI management systems*: <https://www.iso.org/standard/81230.html>
- U.S. Department of Health & Human Services, *HIPAA Privacy Rule*: <https://www.hhs.gov/hipaa/for-professionals/privacy/index.html>
- UK Information Commissioner's Office, *Guidance on AI and data protection*: <https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/artificial-intelligence/>
- Microsoft, *Responsible AI Impact Assessment template*: <https://www.microsoft.com/en-us/ai/tools-practices>
- Google, *Secure AI Framework (SAIF)*: <https://safety.google/cybersecurity-advancements/saif/>
