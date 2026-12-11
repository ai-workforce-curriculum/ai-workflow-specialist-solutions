# Exercise 01 — SOP, Runbook, and Playbook Authoring Drill (Solution)

> Reference solution: produce three distinct operating documents — an **SOP**, a **runbook**, and a **playbook** — for one AI-assisted workflow, make the intent of each document unambiguous, and show how the three link into the governance and observability stack built in earlier modules.

## 1. Solution overview

The three documents are not interchangeable. An **SOP** tells a human who does the work, step by step, under normal conditions. A **runbook** tells an on-call engineer what to do when the system misbehaves. A **playbook** tells a lead how to decide when a situation crosses a threshold (quality, safety, cost, policy). When teams merge them, two bad things happen: operators drown in incident-only steps during business-as-usual, and responders cannot find the escalation path during an incident because it is buried in a 40-page SOP.

The specialist's job here is to **author the three documents for one workflow** (we fix `support-copilot` from mod-109 as the recurring example), establish the boundary between them, and wire them into the NIST AI RMF **GOVERN** and **MANAGE** functions — GOVERN for roles and accountability (the SOP), MANAGE for incident handling (the runbook) and risk-tier decisions (the playbook).

Three principles cut across all three artifacts:

- **One decision per page section.** If a reader can't tell which action to take within 10 seconds of opening the right section, the section is too long.
- **Every claim about system behavior links to an observability signal.** Runbook steps that reference "if latency spikes" without naming the dashboard panel are not actionable.
- **Every document has an owner, a last-reviewed date, and a review cadence.** Documents without a review cadence rot.

## 2. Worked answer or implementation

### 2.1 Pick one workflow and freeze its surface

We reuse `support-copilot` from mod-109 ex-05:

- Internal support agents use a RAG copilot that drafts replies from the KB and ticket history.
- Three tool calls exist (email send, CRM status update, ticket close), each gated on an explicit human click.
- Observability traces flow to the SIEM (mod-108 ex-01).
- A golden-set eval runs nightly (mod-108 ex-04).

Freezing the workflow matters because every doc below references the same actors, tools, thresholds, and dashboards. A doc written against a drifting workflow is wrong within a week.

### 2.2 Document-type decision table

| If the reader is... | and the situation is... | ...they open the | Notable fields |
|---|---|---|---|
| A support agent doing their normal work | A ticket arrives | **SOP** | Prerequisites, step-by-step, exit criteria, where to log |
| An on-call engineer paged at 02:00 | A dashboard crossed a red line | **Runbook** | Symptoms, triage tree, kill switch, rollback, escalation |
| A team lead or specialist weighing a change | A new risk, metric drift, or stakeholder request | **Playbook** | Decision thresholds, routing to governance gates, communications |

If a document tries to do two of the above, split it.

### 2.3 Document skeletons

Each document below uses the same metadata header so review automation can audit them.

```yaml
# metadata header (same for all three)
title: ...
doc_type: sop | runbook | playbook
workflow: support-copilot
version: 1.3.0
owner: team-handle
last_reviewed: 2026-11-18
review_cadence: quarterly
links:
  governance_gates: [gate-5, gate-7]
  dashboards: [support-copilot-ops]
  evals: [golden-set-ops]
```

#### 2.3.1 SOP — support-copilot operating procedure (for support agents)

**Purpose.** Tell a support agent how to use the copilot on a single ticket, end to end, under normal conditions.

**Audience.** A support agent, any experience level. New hires should be able to run this after a 20-minute walkthrough.

**Prerequisites.**

1. You are logged in to the support console and to the copilot extension.
2. You have a ticket in `New` or `Reopened` status in your queue.
3. You've skimmed the current customer's last two interactions.

**Steps.**

1. **Open the ticket.** Confirm tenant and account are correct. If you see an obvious policy-violation complaint, follow the Policy-Violation SOP instead (link).
2. **Click "Draft with Copilot."** The copilot retrieves KB + recent-ticket snippets and produces a draft with inline citations.
3. **Review the draft against three gates:**
    1. **Grounding.** Every factual claim has a citation that supports it. If a claim lacks a citation, delete the claim or replace it with a cited statement.
    2. **Scope.** The draft answers the customer's actual question and does not promise features or policies outside the KB.
    3. **Tone.** The draft matches the team voice guide (linked).
4. **Edit freely.** The copilot's output is a draft, not a reply.
5. **Click "Send" when the draft is ready.** The send tool requires explicit confirmation.
6. **Update CRM status** via the status tool (explicit confirmation).
7. **Close the ticket** via the close tool (explicit confirmation).
8. **Log in the per-ticket diary field** (one click) whether you used the copilot (Y/N) and whether the draft needed major edits (Y/N).

**Exit criteria.** Customer email sent; CRM status updated; ticket closed; diary field filled.

**Do-not-use.** If the ticket contains PII the copilot is not cleared to handle (see Data Minimisation SOP from mod-109 ex-02), do not click "Draft with Copilot." Fall back to the manual reply workflow.

**Where to log problems.** If the copilot's draft is off in a way worth flagging (fabrication, policy error, tone miss), file a single issue in the shared `copilot-feedback` queue with the ticket ID and the problem category. No need to write a long post.

**Owner, review.** Support ops owner; reviewed quarterly, or on any workflow version bump.

#### 2.3.2 Runbook — support-copilot incident response (for on-call)

**Purpose.** Tell an on-call engineer how to diagnose and act on copilot misbehavior that an alert caught.

**Audience.** An on-call engineer. Assumes familiarity with the observability stack from mod-108 but not with the copilot internals.

**Alert catalog.** This runbook is the landing page for the following alerts; each row links to a jump section below.

| Alert | Severity | Jump section |
|---|---|---|
| `copilot.latency.p95 > 8s for 10m` | SEV-3 | §A |
| `copilot.error_rate > 2% for 10m` | SEV-2 | §B |
| `copilot.golden_eval_pass_rate < 0.92 overnight` | SEV-2 | §C |
| `copilot.cost_per_ticket > 2× rolling-7d-median` | SEV-3 | §D |
| `copilot.prompt_injection_detector > 3 hits in 5m` | SEV-2 | §E |
| `copilot.pii_redactor_fail > 0` | SEV-1 | §F |
| `copilot.tool_call_denied > baseline × 3` | SEV-3 | §G |

**Shared triage.**

1. Open the `support-copilot-ops` dashboard. Confirm the alert is still firing.
2. Check deploy history (`copilot` service last 24h). If a deploy landed within the last hour, suspect it first.
3. Check provider status page.

**§A — Latency p95 spike.**

- Symptom. p95 request latency > 8s.
- Likely causes. Provider degraded; retrieval bottleneck; cold cache after deploy.
- Actions. (i) Check provider status. (ii) Check vector-store latency panel. (iii) If both are green, suspect a slow upstream (CRM read). (iv) If the spike correlates with a deploy, roll back using the deploy-rollback procedure in mod-110 ex-04.

**§B — Error rate up.**

- Actions. (i) Open error-rate panel. (ii) Click into the top error class. (iii) If `schema_validation_failed` dominates, the model output format drifted — consider pinning the model version and opening a backlog ticket for the schema team. (iv) If `provider_5xx` dominates, hold for 10 minutes; escalate if not clearing.

**§C — Golden-eval regression overnight.**

- Actions. (i) Open mod-108 ex-04 eval report. (ii) Identify which category regressed. (iii) If the regression is in a safety-adjacent category (toxicity, cross-tenant), **pause the workflow** via the kill switch and page the specialist. (iv) Otherwise, file an incident and keep running; the morning review triages.

**§D — Cost spike.**

- Actions. (i) Check per-tenant cost panel. (ii) If one tenant dominates, suspect ticket flood or loop. (iii) Verify the per-run budget cap is in effect (mod-109 ex-04 Gate 8). (iv) If cap is missing or raised, restore it.

**§E — Prompt-injection indicator bursts.**

- Actions. (i) Open the injection-hit log. (ii) Sample 3–5 hits. If they share a source tenant or a specific KB page, isolate the source (quarantine the page, suspend the tenant). (iii) File a Gate 5 (T&S) incident with samples. (iv) Do **not** disable the detector to silence the alert.

**§F — PII redactor failure (SEV-1).**

- Actions. (i) Pause the workflow via the kill switch. (ii) Snapshot the failing input/output pair to secure evidence storage. (iii) Page the data-governance owner and the specialist. (iv) Do not roll forward without the data-gov owner's sign-off. This maps to NIST AI RMF **MANAGE 4.3** incident response.

**§G — Tool-call denial spike.**

- Likely causes. NHI credential expired; scope narrowed in a deploy; downstream service outage.
- Actions. (i) Check credential expiry. (ii) Diff recent scope changes. (iii) If scopes narrowed intentionally, update the SOP to reflect the new behavior.

**Kill switch.** One command, documented; both the specialist and the on-call can invoke it. Invoke before investigating when the alert is SEV-1 or when customer impact is suspected.

**Escalation tree.** On-call → service owner → specialist → security/data-gov on-call for SEV-1 safety or privacy. Named humans, not inboxes.

**Post-incident.** Every SEV-1 and SEV-2 incident gets a short postmortem within 5 business days. Postmortem template lives in mod-110 ex-05.

**Owner, review.** Platform on-call lead; reviewed monthly; updated after every SEV-1/SEV-2 incident.

#### 2.3.3 Playbook — support-copilot change and scaling playbook (for lead/specialist)

**Purpose.** Tell the lead or specialist **how to decide** when a situation crosses a threshold that requires action beyond day-to-day operations — scaling, scope change, policy change, or a roll-back of a risk-tier decision.

**Audience.** The specialist, the business owner, the lead. Not the agent, not the on-call.

**Section P1 — "Can we open to a new tenant / user segment?"**

- Preconditions. The workflow has been running green for the last 30 days (no SEV-1 open; golden-eval ≥ 0.92 sustained; cost p95 within 1.5× plan).
- Decision inputs. Tenant profile (regulated vs. not); data residency fit (mod-109 ex-02); extra tools required; estimated marginal cost.
- Decision rule.
    - If the new segment is **in-region, non-regulated, no new tools**: approve at specialist discretion; file a Gate 1 light review.
    - If the new segment **adds a regulated dimension** (health, finance) or **a new data origin**: full re-review through Gates 1, 4, 5 (mod-109 ex-04).
    - If the new segment **adds an irreversible tool**: Gate 7 (HITL) must re-approve.
- Communication. Internal announcement in the enablement channel 5 business days before the switch is flipped.

**Section P2 — "Quality drift beyond tolerance"**

- Preconditions. Golden-eval drops below 0.92 for two consecutive overnight runs, or online human-rated quality drops more than 0.05 week-over-week.
- Decision inputs. Which category regressed; whether a model version or KB change correlates; cost of rollback.
- Decision rule.
    - **Safety-adjacent** regression (toxicity, cross-tenant, policy): workflow pauses within 60 minutes; the specialist owns the restart decision.
    - **Groundedness** regression: tighten retrieval threshold and re-measure within 48 hours; if still below, revert the most recent change.
    - **Tone/style** regression: not a pause condition; schedule a reviewer-sample recalibration.
- Communication. Internal note to the user list within 24 hours of any pause.

**Section P3 — "Cost per ticket exceeded plan by > 30%"**

- Decision inputs. Driver (prompt size, retrieval depth, model version, retries); user impact of reducing cost.
- Decision rule. Reduce cost in this order: (1) revisit retrieval depth and context truncation; (2) cache common sub-queries; (3) swap to a cheaper model variant for the drafting step; (4) narrow the user population. Each step is tested against the golden eval before the next is attempted.
- Communication. If step 3 is reached (model variant swap), notify agents: the draft may feel subtly different; recalibration time will be offered.

**Section P4 — "New risk disclosure (vendor, standard, or internal) that touches this workflow"**

- Trigger. OWASP LLM Top 10 update, NIST AI RMF profile update, provider security notice, internal red-team finding, NIST AI 600-1 (GAI) profile update.
- Decision inputs. Is the risk already mapped in the mod-109 ex-05 register? If yes, is the mitigation still adequate? If no, which gate does the new risk route to?
- Decision rule. New or materially changed risk → file a Gate review within 10 business days; update the risk register (mod-109 ex-05); update the SOP and runbook if operator behavior changes.

**Section P5 — "User complaint volume above threshold"**

- Preconditions. Complaint rate exceeds the per-week baseline by 2× for two consecutive weeks.
- Decision inputs. Complaint theme clustering; whether complaints correlate with a specific tenant or ticket class.
- Decision rule. Theme-dominant complaints (one topic drives > 40%) route to a scoped fix (KB update, prompt revision, or feature flag). Diffuse complaints route to a wider adoption review (exercise-04).

**Communications table (who hears what, when).**

| Trigger | Audience | Channel | SLA |
|---|---|---|---|
| Workflow paused | All agents | Status page + email | within 60 min |
| New tenant onboarded | Affected agents | Enablement channel | 5 business days ahead |
| Model variant swap | All agents | Enablement channel + release note | 24h ahead |
| SEV-1 incident | All stakeholders + exec | Incident channel + exec note | within 2h |
| Risk register update | Specialist cohort + gate owners | Shared doc update + weekly digest | 48h |

**Owner, review.** Specialist; reviewed quarterly, or on any governance-gate update.

### 2.4 Wiring across the three documents

- Every **runbook** section that names a threshold is defined in **one place** (the dashboards from mod-108 ex-01); SOP and playbook reference the same threshold variable rather than hard-coding a number.
- Every **playbook** decision that pauses the workflow names the **runbook section** that executes the pause.
- Every **SOP** step that touches a tool call references the **runbook** section that explains tool-call-denial recovery.
- The three docs live together (same repo folder or wiki space). A reader must be able to jump from any paragraph to the adjacent doc in one click.

### 2.5 Review cadence and ownership

| Doc | Owner | Cadence | Automatic re-review trigger |
|---|---|---|---|
| SOP | Support ops | Quarterly | Any workflow version bump; any tool scope change |
| Runbook | Platform on-call lead | Monthly | After every SEV-1/SEV-2 |
| Playbook | Specialist | Quarterly | Any governance-gate update; any risk-register change |

A doc without a last-reviewed date is treated as out-of-date and must be reviewed before being relied on.

## 3. Validation steps

A reviewer can call the three-doc set "ready for use" when all the following are true:

1. Each of SOP, runbook, playbook exists as a separate document; nothing is a 50-page union.
2. The document-type decision table (2.2) correctly describes which doc each section belongs in — no incident response in the SOP, no day-to-day flow in the runbook.
3. Every metadata header is populated and last-reviewed is within the stated cadence.
4. Every alert in the runbook catalog links to a dashboard panel that exists.
5. Every playbook decision rule names a measurable threshold, not a vibe.
6. SOP steps include an "exit criteria" and a "do-not-use" section.
7. Runbook includes a kill switch, named escalation, and SEV-1 SLA.
8. Playbook includes a communications table binding trigger → audience → channel → SLA.
9. All three docs reference the same workflow version string.
10. New-hire test: a support agent who never used the system can complete a ticket from the SOP alone in under 20 minutes of onboarding.
11. Runbook dry-run: a volunteer on-call runs one simulated alert end-to-end from the runbook without asking a colleague for help.
12. Playbook dry-run: the specialist walks one historical close-call through the playbook and the correct decision falls out.

## 4. Rubric or review checklist

| Criterion | Pass | Fail |
|---|---|---|
| Doc boundaries clean | SOP/runbook/playbook roles distinct | Big tent "ops doc" with incident response mixed in |
| Metadata complete | Owner, version, last-reviewed, cadence present | Missing or stale by > 1 cadence period |
| Traceability | Every runbook threshold maps to a dashboard; every playbook decision maps to a gate | Thresholds named but not linked |
| Operator-testable | New hire can execute the SOP cold | SOP assumes undocumented tribal knowledge |
| Responder-testable | On-call dry-run completes without pings to engineers | Runbook reads as a design doc |
| Specialist-testable | Historical close-call decisions reproducible | Playbook is a wish-list |
| Kill switch defined | Named, single command, both specialist and on-call can invoke | Absent or multi-step |
| Escalation named | Named roles, not inboxes | "Page the team" |
| Communications table | Trigger → audience → channel → SLA | Free-text paragraph |
| NIST AI RMF alignment | GOVERN (roles/accountability) + MANAGE (incident, risk-tier) explicit | Not referenced |
| Review cadence enforced | Automatic triggers (version bump, incident, gate update) listed | Only "annual" review |

**Minimum bar for "ready for enablement":** three docs exist separately, metadata complete, dry-runs pass, kill switch present.

## 5. Common mistakes

- **Merging SOP and runbook.** Agents get flooded with incident steps during normal work; responders can't find the kill switch under five "how to send an email" subsections.
- **Writing the runbook as a system description.** The runbook is instructions under stress. Keep the design doc elsewhere and link to it.
- **Hard-coding thresholds in prose.** Prose drifts from the dashboard. Reference the single source of truth.
- **No kill switch.** A runbook without a documented kill switch assumes the responder can always diagnose before damage accrues. Safety-adjacent workflows should fail closed, not read carefully.
- **No owner.** An un-owned doc is an untrusted doc. Someone must own each or the enablement loop breaks on the first personnel change.
- **No review cadence.** Documents written once and never revisited mislead responders during the exact incidents they were written to address — model versions change, tool scopes change, the KB evolves.
- **Playbook with no thresholds.** "Lead judgment" is not a decision rule. Thresholds let other leads reproduce the decision; a playbook without thresholds does not scale.
- **Communications buried in the playbook.** If the on-call has to open the playbook during an incident to figure out whom to notify, they won't. Put the communications contract in the runbook too.
- **Treating the SOP as training material.** The SOP is reference. Training (exercise-02 demo + quick-start) is a separate artifact.

## 6. References

- NIST AI Risk Management Framework (AI RMF 1.0), **GOVERN** and **MANAGE** functions — framing for organizational roles, accountability, and incident response around AI systems: <https://www.nist.gov/itl/ai-risk-management-framework>
- NIST AI RMF **MANAGE 4.3** — incident response and continuous monitoring of AI risks.
- OWASP Machine Learning Security Top 10 — used indirectly: the SOP/runbook thresholds should cover the OWASP LLM/ML categories mapped in mod-109 ex-05: <https://owasp.org/www-project-machine-learning-security-top-10/>
- MITRE ATLAS — tactics/techniques the runbook's prompt-injection and exfiltration alerts must counter: <https://atlas.mitre.org/>
- mod-108 exercise-01 — trace/metric instrumentation referenced by every runbook threshold.
- mod-108 exercise-04 — golden-set eval cited in the runbook §C and playbook P2.
- mod-109 exercise-04 — governance gate routing referenced throughout.
- mod-109 exercise-05 — OWASP LLM Top 10 awareness map that feeds playbook P4.
- mod-110 exercise-04 — deployment/rollback referenced from runbook §A.
- mod-110 exercise-05 — postmortem template cited in runbook post-incident.
- mod-111 exercise-03 — OKR/KPI alignment referenced by playbook P3 (cost vs. KR).
