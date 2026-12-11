# Exercise 04 — Governance Gate Routing Decision Drill (Solution)

> Reference solution: the **applied** version of the mod-101 ex-04 gate inventory. The specialist runs a ten-question routing rubric on a real-shaped ask, fills a routing ledger, works three drills (internal / customer-facing / PHI clinician copilot), captures exceptions in writing, and carries a one-page rollout checklist from design through scale.

## Solution overview

The ten-gate inventory from mod-101 exercise 04 answers *what the gates are*. This exercise answers *which ones apply to this workflow and who do I route each to*. The deliverable is the **routing ledger** — one row per applicable gate, with owner queue, input artefact, ticket ID, SLA, status, and the stage it blocks. The ledger is the artefact the specialist carries into every rollout review; it is the single source of truth for governance posture on a given workflow.

## Worked answer

### 1. Ten-gate recap (compact)

| # | Gate | Owner | Input artefact | Stage it clears |
|---|---|---|---|---|
| 1 | Data classification & minimisation | Data Governance | Field-level data map + minimisation memo (mod-109 ex-02) | Design |
| 2 | Privacy / DPIA | Privacy / Legal | DPIA or privacy screen | Design |
| 3 | Acceptable use & model policy | Governance / Responsible AI | Use-case memo; model on allow-list | Design |
| 4 | Security review | Security | Threat model; trust boundaries; NHI + secrets posture (mod-109 ex-03) | Build → Stage |
| 5 | Content / safety guardrails | Trust & Safety | Guardrail config + sample outputs (mod-109 ex-01) | Stage |
| 6 | Evaluation / quality | Specialist + Business owner | Offline eval + online metric with threshold | Stage → Prod |
| 7 | HITL / reversibility | Governance + Sponsor | Action inventory; HITL design for irreversibles | Stage → Prod |
| 8 | Cost & rate limits | Platform / Finance | Volume + $/run + alerts plan | Stage → Prod |
| 9 | Audit / logging / retention | Compliance + Platform | Logging plan + retention | Prod |
| 10 | Change management & enablement | Program / Change Mgmt | Runbook, training, rollback, comms | Prod → Scale |

### 2. Routing decision procedure (ten questions, in order)

Walk the rubric. Every "yes" adds the gates in parentheses; do not skip rows.

1. **Does the workflow touch personal data (any field tied to a person)?** → +1, +2.
2. **Does it touch regulated data (PHI, financial, export-controlled, kids' data, biometrics)?** → +1, **mandatory +2 DPIA**, +sector-specific review (HIPAA BAA, PCI AoC, FERPA, etc.).
3. **Does it use any model or provider not on the approved list?** → **+3 before build** (blocker).
4. **Does the workflow send data outside the current trust boundary (cross-region, external SaaS, new processor)?** → +1, +4.
5. **Does it produce text / image / audio that reaches a customer or the public?** → +3, +5.
6. **Does any step take an action that is hard to reverse (payment, external send, ticket close, data delete, chart commit)?** → **+7 mandatory HITL or dry-run**.
7. **Is the workflow expected to run > N times/day or to call paid APIs > $X/month?** → +8.
8. **Is the workflow going to prod?** → **+4, +6, +9 always required**.
9. **Will it be rolled out to >1 team or named as a program?** → +10.
10. **Any novel scenario (first of its kind for this org)?** → escalate to a Responsible-AI slot in +3.

If zero rows fire, document "no gates triggered" as the artefact. Even that is a decision.

### 3. Routing ledger (template)

```
Workflow: <name>                 Owner: <specialist>        Rollout stage: <design|build|stage|prod|scale>
```

| # | Gate | Applies? (Y/N) | Owner queue | Input artefact | Ticket ID | SLA (business days) | Status | Stage blocking |
|---|---|---|---|---|---|---|---|---|
| 1 | Data classification & minimisation | | | mod-109 ex-02 memo | | | | design → build |
| 2 | Privacy / DPIA | | | DPIA or screen | | | | design → build |
| 3 | Acceptable use & model policy | | | use-case memo | | | | design → build |
| 4 | Security review | | | threat model + NHI inventory | | | | build → stage |
| 5 | Content / safety guardrails | | | guardrail config + sample outputs | | | | stage → prod |
| 6 | Evaluation / quality | | | eval set + results | | | | stage → prod |
| 7 | HITL / reversibility | | | action inventory + HITL design | | | | stage → prod |
| 8 | Cost & rate limits | | | volume + $ plan + alerts | | | | stage → prod |
| 9 | Audit / logging / retention | | | logging + retention plan | | | | prod |
| 10 | Change management | | | runbook, training, rollback | | | | prod → scale |

**Rules.** One row per gate. One ticket per gate. Attach the exact input artefact (not a summary, not a link to the design doc). Status is one of `open`, `in-review`, `blocked`, `passed`, `waived`. A `waived` row requires a written exception (§5).

### 4. Three worked drills

#### Drill A — Internal weekly support-ticket trend report

**Shape.** Reads yesterday's tickets from the helpdesk, runs a summarisation step, emails a digest to a PM distribution list every Monday. Approved LLM in the EU region. No customer-facing output.

**Rubric walk.**

1. Personal data (ticket text may include names/emails)? **Yes** → +1, +2.
2. Regulated? No.
3. New provider? No; approved LLM.
4. Cross-trust-boundary? No; EU-to-EU.
5. Customer-facing output? No (internal PMs).
6. Irreversible action? No; the report is read-only.
7. High volume? No; weekly, bounded tokens.
8. Prod? **Yes** → +4, +6, +9.
9. Program rollout? No.
10. Novel? No.

**Ledger (filled).**

| # | Applies? | Notes |
|---|---|---|
| 1 | Y | memo attached; minimisation = PII-redact before model |
| 2 | Y | lightweight privacy screen; no DPIA required |
| 3 | Y (inherited) | use-case under existing "internal summarisation" category |
| 4 | Y | threat model + NHI inventory attached |
| 5 | Y (internal tier) | PII leak check on output; moderation at internal tier |
| 6 | Y | 50-item offline eval; online rubric by sampled human review |
| 7 | N | read-only; no irreversible action |
| 8 | N (small) | fits default platform tier; alerts default |
| 9 | Y | 180-day retention; audit log to SIEM |
| 10 | N | one team, not a program |

**Verdict.** Light but documented. All applicable gates clear before prod; the ledger has eight rows.

#### Drill B — Customer-facing auto-reply to inbound email using the house tone

**Shape.** Inbound email triggers a workflow that drafts a reply in the company's tone and sends it via the mail system. There is a draft-mode toggle for low-confidence messages. Approved LLM.

**Rubric walk.**

1. Personal data (sender email, body)? **Yes** → +1, +2.
2. Regulated? Depends on domain. Assume consumer brand; not regulated for this drill. (If financial/health, add sector-specific review.)
3. New provider? No.
4. Cross-trust-boundary? Maybe (inbound email, outbound email) — depends on mail provider region. **Yes** → +1, +4 with cross-border clauses.
5. Customer-facing output? **Yes** → +3, +5.
6. **Irreversible action: outbound send. Yes** → +7 mandatory HITL for low-confidence, mandatory kill switch for all tiers.
7. High volume? If > 1k sends/day or > budgeted $/month → +8. For this drill, assume yes → +8.
8. Prod? **Yes** → +4, +6, +9.
9. Program rollout? Yes, across all CS reps → +10.
10. Novel? First auto-send in this org → escalate under +3 Responsible-AI slot.

**Ledger (filled).** Rows 1–10 all apply. Critical items:

- Gate 5: moderation set to customer-facing tier; output PII-leak check mandatory; prompt-injection check on inbound body mandatory.
- Gate 7: HITL for all sends initially; auto-send allowed only above a confidence threshold proven in offline eval (ties to Gate 6); kill switch wired.
- Gate 10: comms to CS leadership; training on review UX; rollback = revert to CS-only replies; comms plan to end customers if a bad reply ships.

**Verdict.** Nearly all gates fire. +3 Responsible-AI is the key blocker for novelty; +7 HITL is non-negotiable.

#### Drill C — Clinician copilot drafting a note referencing PHI from an EHR

**Shape.** A clinician asks the copilot to draft a note from encounter data. The copilot retrieves from the EHR (PHI), drafts a note, and (proposed) writes it back to the chart after clinician review.

**Rubric walk.**

1. Personal data? **Yes** → +1, +2.
2. Regulated — PHI? **Yes** → +1, **mandatory +2 DPIA**, +sector-specific HIPAA review with BAA on the provider; +clinical-safety review per local regulator if the note affects care decisions (e.g., FDA in the US, MHRA in the UK, EMA in the EU) — route to the organisation's clinical-safety or medical-device review board for the jurisdictional path.
3. New provider? If the LLM provider is not HIPAA-eligible → **blocker**; → +3.
4. Cross-trust-boundary? EHR to LLM provider is a new processor; **yes** → +1, +4.
5. Customer / patient-facing output (via clinician)? Effectively yes → +3, +5.
6. Irreversible action — chart write? **Yes** → +7 mandatory; chart commit requires clinician sign-off, never auto-write.
7. High volume? Depends; +8 likely.
8. Prod? Not yet.
9. Program rollout? Not before all above clear.
10. Novel? **Yes** → explicit Responsible-AI slot in +3.

**Verdict.** This is **not a self-serve build**. Escalate before build begins. In mod-101 exercise 01 terms, this triggers at minimum deferral triggers #2 (regulated data) and #6 (irreversible action). The right route is: Governance + Legal + Clinical Safety sign on the design before build; the specialist's job is to prepare the data map, the NHI/secrets memo, and the HITL design, and to route the heavy decisions — not to decide them.

### 5. Exceptions policy (written waivers)

Any `waived` row on the ledger requires a written exception. A verbal waiver is not a waiver.

An exception record contains:

- **Gate waived** (number + name).
- **Scope** of the waiver (environment, user population, time window). Narrow by default.
- **Compensating controls** (what replaces the gate's protection).
- **Approver** (role, not individual) and approval date.
- **Expiry date** (default 90 days; re-reviewed at expiry).
- **Owner on the specialist side** (who is tracking it).

Exceptions live on the rollout plan as part of the ledger — not in email, not in a chat thread. Every exception is re-reviewed at the stage transition that would normally re-run the gate.

### 6. Anti-patterns

- **Ask-forgiveness-in-stage.** Gate 1 (data) and Gate 2 (privacy) must clear in **design**, not stage. By stage the data has already been collected under whatever classification you guessed.
- **Routing to an individual.** Owners rotate; tickets outlive people. Open tickets in the owner's queue, never DM a reviewer.
- **Bundled "governance review" ticket.** One ticket for "governance" stalls on the slowest reviewer with no visibility into which gate is blocking. One gate = one ticket = one owner.
- **Platform self-serve as approval.** "The platform allows it" ≠ "governance approved it". Self-serve enforces infrastructure policy; the gate owners enforce use-case policy.
- **Skipping Gate 10 for a program rollout.** A workflow rolled to one team can skip change management; a program rollout cannot. Missing Gate 10 is how pilots never become durable adoption.
- **Treating guardrails (Gate 5) as evaluation (Gate 6).** Different gates with different owners; passing one does not imply the other.
- **Novelty with no Responsible-AI slot.** First-of-its-kind use cases need a named Responsible-AI slot in Gate 3; defaulting to the standard path hides risk from the people meant to see it.
- **Keeping the ledger in a private doc.** It is a rollout artefact. It lives with the rollout plan and is visible to the gate owners.

### 7. One-page rollout checklist (paste into the rollout plan)

- [ ] Routing rubric (§2) walked; applicable gates named on the ledger
- [ ] Data map + minimisation memo attached (Gate 1 — mod-109 ex-02)
- [ ] DPIA / privacy screen filed (Gate 2)
- [ ] Use-case memo + model-on-allow-list attached (Gate 3)
- [ ] Threat model + NHI inventory attached (Gate 4 — mod-109 ex-03)
- [ ] Guardrail config + sample outputs attached (Gate 5 — mod-109 ex-01)
- [ ] Offline eval + online metric with threshold attached (Gate 6)
- [ ] HITL / reversibility design attached; kill switch defined (Gate 7)
- [ ] Cost & rate plan with alerts attached (Gate 8)
- [ ] Audit logging + retention plan attached (Gate 9)
- [ ] Runbook, training, rollback rehearsed (Gate 10)
- [ ] Written exceptions, if any, with scope and expiry

## Implementation

To make the routing rubric the live governance artefact for a workflow:

1. **Walk the ten-question rubric (section 2) on the real ask**, in order. Each "yes" produces a row on the ledger; "no" is also recorded so the walk is auditable.
2. **Create the ledger (section 3) in the rollout plan.** One row per gate, one ticket per gate, one input artefact per ticket; status column visible to reviewers.
3. **File gate tickets in the owner's queue, not to individuals.** Attach the exact artefact (data map, DPIA, use-case memo, threat model, guardrail config, eval report, HITL design, cost plan, logging plan, runbook) — not a link to the design doc.
4. **Block stage transitions on the ledger.** Design → Build on 1–3; Build → Stage on 4; Stage → Prod on 5–8; Prod → Scale on 10. The rollout meeting opens with the ledger.
5. **Record exceptions per section 5.** Written only; scope and expiry mandatory; re-reviewed at the next stage transition that would re-run the gate.
6. **Paste the one-page checklist (section 7) into the rollout plan** and check it at every transition.
7. **Reclassify on scope change.** New data source, new tool, new region, new user population → re-walk the rubric and reopen affected tickets.
8. **Archive at retirement.** When the workflow is decommissioned, close the ledger with the decommission date and the retention disposition for every artefact it carried.

## Validation steps

1. Open the workflow's ledger. Walk the §2 rubric from question 1 to 10. Every "yes" has a corresponding row with a ticket ID — no missing rows.
2. Verify every `applies = Y` row has a ticket in the owner's queue (not a DM, not an email).
3. Verify each ticket has the **exact** input artefact attached (not a link to the design doc).
4. Walk the three drills (§4) with a new reader using only §1 and §2; they should reach the same routing without help.
5. For Drill B, verify Gate 7 has a HITL design and a kill switch; without both, the workflow does not reach stage.
6. For Drill C, verify the ledger is incomplete by design — the workflow is deferred until Gate 3 (model allow-list for PHI), Gate 2 (DPIA + HIPAA BAA), and Gate 7 (chart commit requires clinician sign-off) are resolved.
7. Verify no `waived` row exists without an exception record (§5) carrying scope, expiry, and compensating controls.
8. Verify the rollout checklist (§7) is on the rollout plan and will be reviewed at every stage-transition meeting.

## Rubric

- **Rubric is procedural.** Ten questions, in order, producing a reproducible routing from two different readers.
- **Ledger is the artefact.** One row per applicable gate, one ticket per row, one input artefact per ticket.
- **Stage transitions block on gates.** Design → Build blocks on 1–3; Build → Stage blocks on 4; Stage → Prod blocks on 5–8; Prod → Scale blocks on 10.
- **Irreversibles and novelty are not glossed.** Every irreversible action has a HITL or dry-run (Gate 7); every novel use case has a Responsible-AI slot (Gate 3).
- **Exceptions are written.** No `waived` without an exception record carrying scope and expiry.
- **Three drills work.** Internal + customer-facing + regulated — each routes without manual overrides.
- **Checklist fits on one page.** The one-page checklist is what the specialist carries into rollout reviews.

## Common mistakes

- **Walking the rubric out of order.** Later questions depend on earlier ones (e.g., "prod?" always fires Gates 4/6/9). Skipping breaks the invariants.
- **Treating "the model is on the allow-list" as end of Gate 3.** Novelty and use-case fit are also Gate 3.
- **Letting Gate 4 wait until stage.** Build-time code changes change the threat surface; Gate 4 clears before stage, not at stage.
- **Collapsing Gate 5 and Gate 6.** Safety guardrails and quality evaluation are different owners and different artefacts.
- **One kill-switch for the whole program instead of per workflow.** A global switch is operational theatre; a per-workflow switch is enforceable.
- **Letting the ledger go stale.** Ledger reflects current state; status updates after every ticket decision, not weekly.
- **Carrying an expired exception.** An exception without an expiry is a permanent carve-out and should be reviewed at the next stage transition.

## References

- NIST, *AI Risk Management Framework (AI RMF 1.0)*: <https://www.nist.gov/itl/ai-risk-management-framework>
- NIST, *AI 600-1: Generative AI Profile*: <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf>
- OWASP, *Top 10 for LLM Applications*: <https://owasp.org/www-project-top-10-for-large-language-model-applications/>
- OWASP, *Machine Learning Security Top 10*: <https://owasp.org/www-project-machine-learning-security-top-10/>
- MITRE, *ATLAS (Adversarial Threat Landscape for AI Systems)*: <https://atlas.mitre.org/>
- ISO/IEC, *42001:2023 — AI management systems*: <https://www.iso.org/standard/81230.html>
- European Union, *GDPR Article 35 — Data protection impact assessment*: <https://eur-lex.europa.eu/eli/reg/2016/679/oj>
- European Union, *EU AI Act — high-risk system obligations (overview)*: <https://artificialintelligenceact.eu/>
- U.S. Department of Health & Human Services, *HIPAA Privacy Rule*: <https://www.hhs.gov/hipaa/for-professionals/privacy/index.html>
- VeriSwarm Trust Center (practitioner reference): <https://veriswarm.ai/trust>
