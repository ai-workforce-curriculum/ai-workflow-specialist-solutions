# Exercise 02 — Data Minimisation and Residency Drill (Solution)

> Reference solution: a field-level data map, a four-question minimisation procedure, a residency decision table, and a one-page memo the specialist attaches to Gate 1 (Data Classification & Minimisation) and Gate 2 (Privacy/DPIA) from mod-101 exercise 04.

## Solution overview

Data minimisation and residency are the two decisions that set the blast radius of every AI workflow: how much data touches the model and where that data is allowed to live. The specialist does not grant lawful basis, sign DPIAs, or negotiate SCCs — those belong to Legal and Privacy. The specialist **prepares** the evidence those owners need by producing a field-level data map, applying a minimisation procedure to each field, filling in a residency decision table, and attaching a one-page memo to the design-stage gates. This solution gives all four artefacts, wired together on a worked example.

## Worked answer

### 1. Field-level data map (template)

The data map is one row per field that enters or leaves the workflow — including fields pulled from retrieval, fields written to logs, and fields emitted to downstream systems. Keep it to one page.

| # | Field name | Source system | Classification | Purpose (why we need it) | Who sees plaintext | Retention floor | Deletion trigger | Lawful basis (if personal) | Minimisation technique |
|---|---|---|---|---|---|---|---|---|---|
| 1 | customer_email | CRM | Confidential (PII) | identify the record | ops, ticket system | 30 days | ticket close + 30 | legitimate interest / contract | tokenise before model, untokenise on render |
| 2 | ticket_body | Helpdesk | Confidential (PII) | input to summary | reviewer, model provider (redacted) | 90 days | ticket close + 90 | legitimate interest | PII-redact before model |
| 3 | account_tier | CRM | Internal | routing hint | all pipeline steps | with ticket | with ticket | n/a | pass as enum (no name) |
| 4 | agent_notes | Helpdesk | Confidential | context for model | reviewer, model provider (redacted) | 90 days | with ticket | legitimate interest | PII-redact |
| 5 | model_output_summary | Workflow | Confidential | human review | reviewer | 180 days | regulatory floor | n/a | store in EU object store |
| 6 | eval_trace | Workflow | Confidential | quality eval | eval engineer | 90 days | rolling window | n/a | sample 1%; hash user IDs |

**How to use.** Any field that is not on this map does not enter the workflow. If a field exists in the source but is not needed, it does not get copied forward — not "nullified later", not "redacted later" — not copied. Minimisation is a design choice made at the map, not a filter applied downstream.

### 2. Four-question minimisation procedure (apply per field)

Run every field through these four questions, in order, and record the answer.

1. **Do we need this field to deliver the workflow outcome?** If no → drop. (Most "nice to have" fields fail here.)
2. **Can we deliver with a less-identifying form?** Options, in order of preference: aggregate → coarsen (e.g., postal → region) → hash/tokenise with key held outside the model → redact in-place → keep raw as last resort.
3. **What is the retention floor given this purpose?** Floor = the shorter of (business need, regulatory requirement). Default to the shortest you can defend; retention is not storage, it is liability.
4. **What is the deletion event?** Every retained field has a concrete trigger ("ticket closed + 90 days", "quarter-end", "DSR received"). "We'll delete it eventually" is not a deletion event.

Default disposition is **drop**. Keep a short rationale on every field you did not drop — that rationale is what Privacy will read in Gate 2.

### 3. Residency decision table

The residency decision is not a single "where do we host the model" answer. It is a matrix per data category × region × hop, because data moves (source → preprocessing → model → logs → artefact store → eval).

| Data category | Allowed storage regions | Allowed model/provider regions | Cross-border legal basis required | Logging region | Provider contract must include |
|---|---|---|---|---|---|
| EU/EEA personal data | EU/EEA | EU/EEA preferred; US only if SCCs + supplementary measures | SCCs (EU Commission 2021/914) + TIA when transferring to third country | EU/EEA | no training on customer data; subprocessor list; data-return/deletion on termination |
| UK personal data | UK, EU/EEA (adequacy) | UK/EU preferred; US via UK IDTA or UK Addendum to SCCs | UK IDTA or UK Addendum | UK/EU | same as above |
| US consumer data | US | US (state laws apply — CCPA/CPRA, VCDPA, etc.) | n/a for intra-US | US | opt-out mechanism; sale/share flags |
| PHI (US HIPAA) | HIPAA-eligible storage | HIPAA-eligible provider only; BAA required | n/a for intra-US; cross-border requires explicit review | HIPAA-eligible | Business Associate Agreement (BAA); minimum-necessary rule |
| Payment card data (PCI) | PCI DSS in-scope environments only | not a model input — tokenise upstream | n/a (do not expand PCI scope) | PCI-scoped | tokenisation vendor PCI AoC |
| APAC country-specific (e.g., Australia, Japan, Singapore, India DPDP) | local-first; follow local law | local-first where available | per local law | local-first | local requirements (e.g., India DPDP consent flows) |

**Three concrete checks before a residency choice is final.**

1. **Provider region selection.** Does the chosen LLM provider expose a region that satisfies the row above? "Available" ≠ "default" — explicitly configure the region in the API client and in the dashboard.
2. **Cross-border transfer legal basis.** If the data crosses borders, is the legal basis named (SCCs, IDTA, adequacy decision, BCRs, explicit consent for the transfer)? "SCCs" alone is not enough — the Transfer Impact Assessment (TIA) must exist too.
3. **Training and retention contract.** Does the provider contract disable training on customer data, name a retention window for provider-side logs, and list subprocessors? If any of the three is missing, the residency decision is incomplete.

### 4. Worked example

**Workflow.** A European-headquartered B2B SaaS runs a customer-support **summarisation** step: pull the ticket thread, draft a short internal summary for the agent dashboard. Users (employees) are in EU/EEA. The chosen LLM has an EU region. Ticket content may include customer PII.

**Data map (filled).** As in the table in §1 above.

**Minimisation choices (applied per field).**

- `customer_email`: needed for render only, not for the model → **tokenise** before any model call; untokenise only when rendering the final summary into the dashboard.
- `ticket_body`: needed as model input → **PII-redact** (names, emails, phone, government IDs) before the call; store the redacted body in EU object store.
- `account_tier`: internal enum; no personal data → pass through.
- `agent_notes`: same treatment as `ticket_body`.
- `model_output_summary`: store in EU; retention 180 days (business need cited in memo).
- `eval_trace`: 1% sample; user IDs hashed; retention 90 days.

**Residency routing.**

```
[EU helpdesk + CRM]
      │ EU/EEA
      ▼
[EU preprocessing + redaction]   ← PII-redact here; raw ticket never leaves EU in plaintext
      │ redacted text only
      ▼
[LLM provider, EU region]        ← training disabled by contract; provider logs retained ≤ 30d in EU
      │ summary text
      ▼
[EU artefact store]              ← model output stored in EU; retention 180d
      │
      ▼
[agent dashboard, EU render]     ← untokenise on render to the EU-based agent
```

**Cross-border questions.**

- Does data leave the EU/EEA? Not in plaintext. Redacted text goes to an EU provider region.
- If the provider's control plane reaches the US for billing/metadata? That is still a transfer — declare it in the DPIA and ensure the provider's SCCs cover it (typically Module 2 — controller to processor — for this shape; confirm the executed module against the provider's DPA and attach it to the memo).
- Training on customer data? Contract disables it; this is cited in the memo.

### 5. The one-page memo (artifact for Gate 1 + Gate 2)

The deliverable the specialist attaches to the design-stage gates. One page; sections below.

```
Data minimisation and residency memo — <workflow name>
Owner: <specialist>   Date: <YYYY-MM-DD>   Stage: design

1. Purpose
   One sentence: what the workflow does, who the users are.

2. Data map
   Link or inline table (section 1 above).

3. Minimisation choices
   Per-field rationale (section 2). Default disposition is drop; everything kept has a reason.

4. Residency decision
   Primary data category(ies). Storage regions. Provider region. Logging region.
   Cross-border transfers, if any, with named legal basis and Transfer Impact Assessment reference.
   Training and retention contract clauses referenced.

5. Risks and residuals
   What is still open (e.g., provider control-plane transfer declared).
   Mitigations (e.g., SCCs module 2, supplementary encryption, EU-only storage).

6. Routing
   Gate 1 (Data Governance) — awaiting approval of category list + minimisation.
   Gate 2 (Privacy/DPIA) — DPIA ticket #<id>, status.
   Others triggered by this memo (e.g., Gate 4 Security if a new processor).

7. Review date
   When this memo is reconsidered (default: annually or on scope change).
```

### 6. Ownership summary

| Item | Specialist owns | Routes to |
|---|---|---|
| Data map (field list, classifications proposed) | yes | Gate 1 for approval |
| Minimisation choices per field | yes | Gate 1 for approval |
| Residency decision proposal | yes | Gate 2 + Gate 4 |
| DPIA | no | Privacy (Gate 2) |
| Lawful basis per field | no (proposes, does not decide) | Legal |
| SCCs / IDTA / BCRs negotiation | no | Legal / DPO |
| Provider contract and DPA | no | Legal + Procurement |
| Provider region configuration in-API | yes (configures per approved residency) | — |

## Implementation

To turn the data map, minimisation procedure, and residency decision into a routed artefact:

1. **Build the field-level data map (section 1) first, before any build begins.** Enumerate every field entering or leaving the step — including retrieval, logs, and artefacts. A field not on the map does not get copied.
2. **Walk the four-question minimisation procedure (section 2) per field.** Default disposition is drop. Record rationale in-line on the map for every field that survives.
3. **Fill the residency decision table (section 3) for the primary data category(ies).** Resolve storage region, provider region, logging region, and (if cross-border) the legal basis plus the TIA reference.
4. **Configure the provider.** Set the region in the API client and in the dashboard; disable training on customer data per contract; set provider-side retention. Capture the exact dashboard setting (not the default) in the memo.
5. **Compose the one-page memo (section 5).** Purpose, data map, minimisation choices, residency decision, residuals, routing, and review date — nothing more.
6. **File Gate 1 and Gate 2 tickets** with the memo attached; record ticket IDs on the rollout plan. File Gate 4 if a new processor is in scope.
7. **Instrument retention deletion.** Each retained field has a concrete deletion trigger (ticket-close + N, quarter-end, DSR received); wire the job and alert on misses.
8. **Set the review date.** Default annual; re-review on any scope change (new field, new provider, new region).

## Validation steps

1. Open the map and confirm **every field in the workflow** appears on it — none inferred, none unnamed.
2. For each field, verify the four minimisation questions are answered on paper, not in someone's head.
3. Default disposition check: every retained field has a non-empty "Purpose" column. Any blank purpose → drop or defer.
4. Residency table check: the primary data category has a named storage region, a named provider region, and (if cross-border) a named legal basis.
5. Pull the provider configuration (API region, dashboard region, logging region) and confirm it matches the memo. Mismatch → fix before build.
6. Confirm the provider contract disables training on customer data and names a retention window — attach the contract reference to the memo.
7. Trace one sample ticket end-to-end: at each hop, confirm the data form (raw / tokenised / redacted) matches the map.
8. File Gate 1 and Gate 2 tickets with the memo attached; record ticket IDs on the rollout plan.
9. Set the review date on the memo; schedule a re-review on scope change (new field, new provider, new region).

## Rubric

- **Data map is field-level, not system-level.** Every field enters or leaves the step; no "customer data (various)".
- **Minimisation defaults to drop.** The map is shorter at the end of the exercise than at the start.
- **Retention has a trigger.** Every retained field names a deletion event, not "eventually".
- **Residency is a matrix, not a slogan.** Category × region × hop; not "we're in the EU".
- **Cross-border transfers name a legal basis.** SCCs / IDTA / adequacy / BCRs / consent — stated, not implied.
- **Training-and-retention contract is referenced.** The provider-side clauses are named and attached.
- **Memo fits on one page.** It is the artifact the specialist carries into Gate 1 and Gate 2.
- **Ownership is split.** The specialist proposes and configures; Legal/Privacy decides.

## Common mistakes

- **Treating minimisation as a downstream filter.** Fields you never need should never be copied forward. A redaction step is not a minimisation step.
- **Minimising only free text.** Structured fields (DOB, postal code, employer) are still PII and can re-identify; coarsen them.
- **Tokenising "for the model" and then logging the raw value elsewhere.** Minimisation that excludes logs is not minimisation; logs count.
- **Picking a provider region once and never checking the dashboard.** Provider defaults can change; verify at configuration time and at review time.
- **"SCCs" as a one-word answer.** SCCs are a mechanism; they require a Transfer Impact Assessment, module selection, and often supplementary measures.
- **Assuming training is disabled by default.** It is often not. The contract clause must be named and attached.
- **Confusing provider region with control-plane region.** Data plane may be in-region; billing/metadata plane may reach another region. Declare it.
- **Letting retention drift.** Retention floors creep (from 30 days to 90 to 365) because nobody re-reads the memo. Set a review date.
- **Writing a memo that never reaches Gate 1 or Gate 2.** The memo is a routing artefact; if it stays on the specialist's laptop it did not do its job.

## References

- NIST, *AI Risk Management Framework (AI RMF 1.0)*: <https://www.nist.gov/itl/ai-risk-management-framework>
- NIST, *AI 600-1: Generative AI Profile*: <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf>
- OWASP, *Top 10 for LLM Applications* (LLM02 Sensitive Information Disclosure): <https://owasp.org/www-project-top-10-for-large-language-model-applications/>
- European Union, *GDPR, Article 5 (principles) and Article 25 (data protection by design and by default)*: <https://eur-lex.europa.eu/eli/reg/2016/679/oj>
- European Commission, *Standard Contractual Clauses (2021/914)*: <https://commission.europa.eu/law/law-topic/data-protection/international-dimension-data-protection/standard-contractual-clauses-scc_en>
- European Data Protection Board, *Guidelines on international data transfers*: <https://edpb.europa.eu/our-work-tools/general-guidance/guidelines-recommendations-best-practices_en>
- UK Information Commissioner's Office, *International data transfer agreement (IDTA)*: <https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/international-transfers/>
- U.S. Department of Health & Human Services, *HIPAA minimum necessary standard*: <https://www.hhs.gov/hipaa/for-professionals/privacy/guidance/minimum-necessary-requirement/index.html>
- VeriSwarm Trust Center (practitioner reference): <https://veriswarm.ai/trust>
