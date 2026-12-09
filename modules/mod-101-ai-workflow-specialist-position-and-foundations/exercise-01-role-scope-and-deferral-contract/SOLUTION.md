# Exercise 01 — Role Scope and Deferral Contract (Solution)

> Reference solution for the AI Workflow Specialist's "role scope and deferral contract" drill. The goal is to produce a one-page artifact that (a) states what this role *owns* on day one, (b) states what it *explicitly defers* to adjacent roles, and (c) names the triggers that force a hand-off.

## Overview

This solution produces a single-page contract that makes the AI Workflow Specialist role unambiguous on day one. It is intended to be reviewed and co-signed with ML Engineering, Platform Engineering, and Governance so that every row in the owned and deferred tables is explicitly agreed. The structure below — one-liner, owned scope, deferred scope, deferral triggers, non-goals, decision rule — is the deliverable; the tail sections (how to use, validation, common mistakes, references) explain how to produce it, check it, and keep it current.

## 1. Role one-liner

**AI Workflow Specialist** — I build, ship, and measure business-process automations that use AI as one or more steps, inside a sanctioned low/no-code or lightweight-code platform, against SLAs the business owns.

I am not the model owner, the platform owner, or the policy owner. I am the person who turns an approved business process into a running, observed, governed workflow.

## 2. Owned scope (green zone — I decide and ship)

| Area | What I own | Evidence I produce |
|---|---|---|
| Process intake | As-is / to-be mapping for a single workflow | BPMN or equivalent, baseline time study |
| Workflow build | Trigger → steps → outputs on the sanctioned platform | Exported workflow definition + README |
| Prompt engineering | Role/task/context/constraints/format prompts for workflow steps | Versioned prompt file + changelog |
| Step-level AI calls | Provider SDK call wiring, model-tier choice *within the approved list*, structured-output schemas | Working step + schema + test fixtures |
| RAG as a step | Chunking/retriever config for in-workflow retrieval | Config + eval fixtures |
| Agent-as-a-step configuration | Bounded single-agent or simple multi-agent step, within time/tool caps | Agent config + guardrail doc |
| Observability | Per-step logging, traces, cost/latency dashboards | Dashboard link + runbook |
| Evaluation | Offline + online eval harness for the workflow outcome metric | Eval set + pass/fail thresholds |
| Rollout | Dev → stage → prod promotion, kill switch, scheduled vs event trigger | Rollout plan + runbook |
| ROI reporting | Baseline vs post-automation time/quality, business case, quarterly review | ROI sheet + readout deck |
| Enablement | End-user runbooks, change-management collateral for the one workflow | Runbook + training doc |

## 3. Deferred scope (red zone — I route, I do not decide)

| Area | Who owns it | What I still do |
|---|---|---|
| Base-model training / fine-tuning | ML Engineering | Supply eval data + failure traces |
| Custom model hosting / inference infra | ML / Platform Engineering | Consume approved endpoint |
| Custom retrieval-system engineering (embeddings infra, vector-DB ops) | AI / Data Engineering | Use the platform-provided retriever |
| New platform / vendor onboarding | Platform Engineering + Procurement + Security | Bring a scored build-vs-buy matrix; do not sign contracts |
| Identity, SSO, secrets rotation | Platform / Security | Consume approved service accounts and vaults |
| Data classification & residency decisions | Data Governance / Legal | Inherit the classification; refuse PII/PHI steps not covered by DPIA |
| Red-team / adversarial model testing | Security / Trust & Safety | Submit workflow for review; file findings |
| Policy authoring (acceptable-use, retention, model-use policy) | Governance / Legal | Apply policy, raise gaps |
| Enterprise change management for cross-function rollouts | Program / Change Mgmt | Deliver the per-workflow artifacts they need |

## 4. The deferral contract (hard triggers that force a hand-off)

A deferral trigger is a condition where I **stop building**, file a routing ticket, and wait for the owning role before proceeding.

| # | Trigger | Routes to | Minimum artifact I file |
|---|---|---|---|
| 1 | Workflow needs a model, provider, or tool not on the approved list | Platform Eng + Security | Build-vs-buy matrix, 2-vendor compare, risk note |
| 2 | Workflow would process a data class I am not cleared for (PII, PHI, regulated financial) | Data Governance + Legal | Data map, proposed minimization, DPIA request |
| 3 | Measured error rate / hallucination rate exceeds the SLA for the use-case tier | ML Eng (model) + Governance (acceptable use) | Eval report, failure trace sample, proposed mitigations |
| 4 | Required latency / throughput cannot be hit on the sanctioned platform tier | Platform Eng | Load test, cost projection, tier-up proposal |
| 5 | Required behavior needs training data curation or fine-tuning | ML Eng | Problem statement, candidate eval set, labeling requirements |
| 6 | Workflow would take an irreversible action without a human gate (payments, external messaging, data deletion) | Governance + Workflow sponsor | Risk register entry, proposed human-in-the-loop design |
| 7 | Guardrail (PII redaction, prompt-injection filter, rate limit) is missing on the platform | Platform Eng / Security | Guardrail gap list, interim compensating control |
| 8 | Agent step would exceed configured tool/time/cost budget to meet the requirement | Platform Eng + Sponsor | Budget overrun log + narrower scope proposal |
| 9 | Business case ROI does not clear the role's bar after one iteration | Sponsor (sunset or refocus) | ROI sheet with assumptions, options memo |
| 10 | Legal, brand, or regulatory question of first impression | Legal / Trust & Safety | Scenario memo, pause build until written guidance |

## 5. Non-goals (things I will decline politely)

- **Standing up a new orchestration platform.** I build on what is approved.
- **Writing policy or acceptable-use language.** I apply it.
- **Owning end-to-end agent autonomy** beyond a bounded single-workflow step.
- **Owning model quality improvements** that require training.
- **Being the sole SME on a regulated workflow.** I partner with Legal / Compliance.

## 6. Decision rule (pocket version)

> If the ask is **inside one sanctioned platform, on approved data, using approved models, for a single business workflow with a business owner** → I own it.
> Anything else → I route, I do not decide.

## 7. How to use this contract

1. Paste the one-liner, owned-scope table, and deferral triggers onto a single page.
2. Review it with your manager and one representative each from ML / Platform / Governance.
3. Get one explicit agreement per row in section 3 ("yes, that is ours").
4. Timebox: revisit quarterly or any time a trigger in section 4 fires more than twice in a quarter.

## 8. Rubric alignment

- **Scope clarity (owned vs deferred):** sections 2 + 3 are mutually exclusive and jointly cover the module's content.
- **Deferral triggers are actionable:** each row in section 4 names the trigger, the owner, and the artifact — no ambiguous hand-offs.
- **Fits on one page:** sections 1, 2, 3, 4, 6 are the deliverable; 5, 7, 8 are supporting notes.

## Implementation

To produce the contract for your own context:

1. **Draft the one-liner** (section 1). One sentence. If you need two, cut.
2. **Fill the owned-scope table** (section 2) by walking every workflow you expect to ship in the first two quarters and listing the specialist-owned artifact for each column.
3. **Fill the deferred-scope table** (section 3) by naming the counterpart role for every area a workflow might touch but you will not own. Every row must have a real name/team on the other side.
4. **Write the deferral triggers** (section 4) as `if <trigger>, stop and route to <owner>, with <artifact>`. Each row must be testable — "performance is bad" is not a trigger; "p95 latency > 4s for two consecutive days" is.
5. **Add non-goals** (section 5) explicitly, especially the three or four that someone will almost certainly ask you to do anyway.
6. **Validate with a 30-minute review** per adjacent team (ML, Platform, Governance, a business sponsor) and get one explicit "yes, that is ours" per row of section 3.
7. **Publish** the one-pager on a durable surface (team wiki, README of the workflow-specialist repo) and re-review quarterly.

## Validation

The contract is complete when all of the following are true:

- Sections 2 (owned) and 3 (deferred) are **mutually exclusive** — no row appears on both sides, and no obvious category is missing from both.
- Every row of section 3 names a **specific adjacent team** (not "someone else", not "TBD").
- Every row of section 4 has a **testable trigger**, a **named owner**, and a **named input artifact**.
- The pocket decision rule (section 6) fits on **one line** and is memorizable.
- At least one adjacent-team reviewer has **signed off** on sections 2–4.
- The whole artifact fits on **one page** when printed or exported to PDF.
- A sample new ask ("summarize X into Y every morning") can be routed end-to-end using only sections 2–6, without opening any other document.

## Common mistakes

- **Owning model quality.** The specialist evaluates models and files failure traces but does not own fine-tuning, RLHF, or base-model improvements. Those belong to ML Engineering.
- **Owning the platform.** Choosing *within* the sanctioned platform is owned; *standing up* or *replacing* a platform is deferred to Platform Engineering and Procurement.
- **Writing policy.** The specialist applies acceptable-use, retention, and model-use policy; authoring it belongs to Governance and Legal.
- **Running open-ended agents.** A bounded agent-as-a-step inside one workflow is owned; a free-roaming autonomous agent is not.
- **Leaving deferral triggers soft.** "If latency is bad" and "if quality drops" are not triggers; a trigger must be measurable and testable or the hand-off never happens.
- **Treating the contract as a one-time document.** If a trigger in section 4 fires more than twice in a quarter without being updated, the contract is stale.

## References

- Anthropic, *Building Effective Agents*: <https://www.anthropic.com/research/building-effective-agents>
- Anthropic, *Claude Models and Guidelines*: <https://docs.anthropic.com/en/docs/about-claude/models>
- OpenAI, *A practical guide to building agents*: <https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf>
- NIST AI Risk Management Framework (AI RMF 1.0): <https://www.nist.gov/itl/ai-risk-management-framework>
- Microsoft, *Responsible AI Standard*: <https://www.microsoft.com/en-us/ai/principles-and-approach>
- Google Cloud, *Secure AI Framework (SAIF)*: <https://safety.google/cybersecurity-advancements/saif/>
- OWASP, *Top 10 for LLM Applications*: <https://owasp.org/www-project-top-10-for-large-language-model-applications/>
