# mod-103-low-code-ai-orchestration-platforms/exercise-07-platform-selection-and-build-vs-buy-matrix — Reference Solution

## 1. Solution overview

This exercise asks the learner to make a defensible build-vs-buy decision for a specific AI workflow and to tie the residual risks back to recognized governance frameworks. A "good" deliverable is not the answer "buy n8n" or "build in Python" — it is the decision apparatus: weighted criteria with evidence, swing factors that would reverse the call, and a risk register whose rows point at NIST AI RMF functions, OWASP ML Top 10 entries, and MITRE ATLAS techniques.

Scope of the decision frame:

- Candidates are three archetypes, not every vendor on the market:
  - Buy-A: a general-purpose low-code iPaaS (n8n, Zapier, Make, Workato, Tray) wrapping LLM calls and SaaS connectors.
  - Buy-B: a Microsoft-stack low-code option (Power Automate + Copilot Studio) where the organization already has Microsoft 365 / Entra ID.
  - Build: Python + LangChain / LlamaIndex / direct provider SDKs on an orchestrator (Airflow, Temporal, Prefect, or a worker queue such as Celery / RQ / Dramatiq).
- Criteria are weighted against the specific workflow, not scored in the abstract. A matrix that reuses the same weights for every workflow is a sign the learner has not internalized the method.
- Risks must be concrete enough that a reviewer can tell *which* row of NIST AI RMF or *which* OWASP ML Top 10 entry it maps to. "AI risk" is not a risk register entry.

Out of scope: pricing figures, vendor SLAs, named production incidents. The learner must not invent these; use `<!-- needs-research: ... -->` markers where a hard number would be needed.

## 2. Worked answer or implementation

### 2.1 Worked scenario

Organization: a mid-sized B2B SaaS company (~600 employees) that already runs Microsoft 365, Entra ID, SharePoint, and a Salesforce CRM. Security maturity is moderate — they have an application security team, SOC 2 Type II, but no dedicated ML platform team.

Workflow in scope: **Inbound RFP triage and draft response assistant.**

1. Sales ops drops an RFP PDF into a SharePoint folder (or forwards it via email).
2. The workflow extracts questions, classifies each question (security, pricing, legal, product capability), retrieves prior answers from a vetted answer library plus policy documents, and drafts per-question responses with citations.
3. Draft is routed to the owning subject-matter expert in Teams for review and edit.
4. Approved answers are written back to the answer library.

Constraints:

- RFPs include customer-confidential data; some are under NDA. Data residency must stay within the organization's existing Microsoft 365 tenant where possible.
- Must ship a usable v1 in ~8 weeks; sales ops is the funding sponsor and will not wait a quarter for a platform build.
- Expected volume: 20–60 RFPs/week, bursty.
- Audit requirement: every generated answer must be traceable to the source document(s) used.
- No full-time ML engineer; one backend engineer with 30% availability, one solutions architect, one security reviewer.

### 2.2 Build-vs-buy weighted matrix

Scores are 1–5 (5 = best fit for *this* workflow / these constraints). Weighted total = sum of (weight × score). Evidence in each cell is what the reviewer can verify — a link, a doc, a test — not opinion.

| Criterion | Weight | Buy-A: n8n (self-hosted) | Buy-B: Power Automate + Copilot Studio | Build: Python + LangChain + Temporal | Evidence to cite |
|---|---:|---:|---:|---:|---|
| Time-to-first-production-value (8-week constraint) | 20 | 4 | 5 | 2 | Working prototype video, commit log, deployment date |
| Fit to existing identity / data gravity (M365, Entra, SharePoint, Teams) | 15 | 3 | 5 | 3 | Connector list; tenant isolation docs |
| Governance / auditability of generated output | 15 | 3 | 4 | 5 | Prompt + retrieval logs, run history, replay capability |
| Control over model choice and prompt engineering | 10 | 4 | 2 | 5 | Can the team swap models / change RAG strategy without vendor approval? |
| Security review burden on the AppSec team | 10 | 3 | 4 | 2 | Threat model doc; number of new services to review |
| Total cost of ownership over 24 months | 10 | 3 | 3 | 2 | n8n Enterprise and Copilot Studio Enterprise plans are quote-based — list pricing is not publicly posted for this tenant size; score with a vendor quote and model-call pass-through estimate, not a public figure |
| Staffing fit (one 30% backend engineer) | 10 | 4 | 4 | 2 | Skill matrix of named owners |
| Exit cost / portability if the vendor or model changes | 10 | 3 | 2 | 5 | Where do prompts, flows, and state live? Can they be exported? |
| **Weighted total (/500)** | **100** | **335** | **390** | **315** | — |

Normalized (×/5): Buy-A ≈ 3.35, Buy-B ≈ 3.90, Build ≈ 3.15.

### 2.3 Decision and rationale

Decision for this scenario: **Buy-B (Power Automate + Copilot Studio) for v1**, with an explicit 6-month review gate.

Rationale (three sentences, which is the length a steering committee will read):

1. Data gravity and identity sit inside Microsoft 365 already; routing RFPs and approvals through Teams and SharePoint collapses the integration surface and the security review scope.
2. The 8-week ship constraint and the ~0.3 FTE engineering budget make a Temporal + LangChain build a schedule risk rather than an engineering risk.
3. Portability is the weakest column for Buy-B, so the decision is paired with a portability guardrail: all prompts, answer-library documents, and evaluation sets are stored in source control and SharePoint, not inside the Copilot Studio authoring surface.

**Swing factor 1 (would flip to Build):** if the audit requirement escalates to "reproducible generations with full model version pinning and per-token provenance" — for example because a regulated customer segment is onboarded — the "Governance / auditability" weight rises from 15 to ~25 and the "Control over model choice" weight rises from 10 to ~15. Build's score advantage on those rows then overtakes Buy-B.

**Swing factor 2 (would flip to Buy-A / n8n):** if the Microsoft tenant assumption breaks — for example an acquisition brings a Google Workspace org under the same workflow — Buy-B's identity / data gravity score collapses from 5 to 2, and the multi-source connector strength of a general iPaaS like n8n or Workato wins.

### 2.4 Risk register

Each row: risk → control → framework mapping. The framework mapping is what makes this a deliverable and not a slide.

| # | Risk | Control(s) | NIST AI RMF function | OWASP ML Top 10 | MITRE ATLAS |
|---|---|---|---|---|---|
| R1 | Prompt injection via RFP content causes the assistant to leak internal pricing or exfiltrate from the answer library | Input/output guardrails, retrieval-side allow-listing, output review step is mandatory (never auto-send), red-team suite of injected RFPs in CI | Measure, Manage | ML01 Input Manipulation Attack | AML.T0051 LLM Prompt Injection (indirect sub-technique AML.T0051.001 for RFP-borne payloads) |
| R2 | Answer library poisoned by a bad approved answer that then propagates into future drafts | Two-reviewer approval for new library entries; periodic review of top-cited entries; diff log on the library | Govern, Manage | ML02 Data Poisoning Attack | AML.T0020 Poison Training Data (and AML.T0070 RAG Poisoning when the library is used as retrieval ground truth) |
| R3 | Model or vendor change (Copilot Studio upgrade, model deprecation) silently changes answer quality or tone | Golden-set evaluation runs before accepting any platform-side model change; version-pinned prompts in source control | Measure | No direct ML Top 10 mapping — benign drift is a model-governance concern; nearest adversarial analogue is ML06 AI Supply Chain Attacks when a vendor-side substitution is malicious | AML.T0010 AI Supply Chain Compromise (model-level), with AML.T0109 AI Supply Chain Rug Pull when a trusted component is maliciously updated post-adoption |
| R4 | Supply-chain risk from third-party connectors or LangChain-style plugins reading sensitive RFP text | Allow-list of connectors; connector change review; dependency SBOM for any Build-path components | Govern, Map | ML06 AI Supply Chain Attacks | AML.T0010 AI Supply Chain Compromise (sub-techniques .001 ML frameworks/dependencies and .003 model repositories / pre-trained weights) |
| R5 | PII / customer-confidential content from an NDA'd RFP leaves the tenant via a logged prompt or a third-party model endpoint | Data classification tag on RFPs; route NDA RFPs through the in-tenant model only; prompt/response retention policy | Govern, Map, Manage | ML03 Model Inversion Attack (training-data / context extraction), with ML04 Membership Inference as a secondary mapping | AML.T0057 LLM Data Leakage (PII, secrets, and system-prompt or context content emitted in model output) |
| R6 | Over-reliance: sales ops stops reviewing drafts after a few weeks of "it's always right" | Mandatory reviewer sign-off field in the Teams approval card; sampling audit by solutions architect weekly; UX friction preserved intentionally | Govern, Manage | No direct OWASP ML Top 10 entry — automation-bias / over-reliance is covered in the OWASP LLM Top 10 (LLM09 Overreliance), not the ML Top 10 | n/a — organizational risk |
| R7 | Role confusion — unclear who owns model updates, who owns the answer library, who signs off on prompt changes | RACI table attached to the workflow runbook; change-management ticket required for prompt changes | Govern | n/a | n/a |
| R8 | Build-path only: operational risk from under-staffed custom orchestrator (Temporal / Airflow outages, upgrade debt) | Would require on-call rotation, SLO definitions, and a second engineer — surfaced here because it is a *reason* the decision went to Buy-B | Govern, Manage | n/a | n/a |

Learners should include specific NIST AI RMF subcategory identifiers (e.g., `GOVERN-1.1`, `MEASURE-2.6`) where they are sure of them, and use `<!-- needs-research: ... -->` where not. Do not guess subcategory IDs.

### 2.5 Reviewer-visible outputs

The deliverable is a single document (Markdown, slide deck, or Confluence page) containing:

1. One-paragraph workflow description.
2. The weighted matrix (same shape as §2.2).
3. One-paragraph decision + two swing factors.
4. The risk register table with the three framework columns populated.
5. The grading rubric (§4) at the bottom, so reviewers score in-place.

## 3. Validation steps

A reviewer should be able to score the deliverable without talking to the learner. Work through these in order:

1. **Scenario is concrete.** Confirm the deliverable names the workflow, the organization's stack constraints, the volume, the time budget, and the staffing budget. If any of these is missing, the matrix cannot be scored — fail.
2. **Candidates are named and distinct.** Confirm three candidates are named with product names (not just "SaaS A, SaaS B, custom"). Buy-A and Buy-B must represent genuinely different archetypes (e.g., a general iPaaS vs. a Microsoft-native stack), not two near-duplicates.
3. **Weights sum to 100 and are workflow-specific.** Confirm the weight column sums to 100 and that at least two weights are explicitly justified by the scenario (e.g., "weight on data gravity is high because the org is already on M365"). A uniform weight distribution across all criteria is a red flag.
4. **Every cell has evidence.** Each score has a short evidence note or link — a connector list, a prototype video, a benchmark run, a vendor doc. Opinions-only scoring fails this check.
5. **Decision is stated and matches the matrix.** The chosen candidate has the highest weighted total, or the deliverable explains explicitly why a lower-scoring candidate was chosen anyway (strategic reasons, portability hedging, etc.).
6. **Both swing factors are specific and bidirectional.** Each swing factor names (a) which weight(s) change, (b) by roughly how much, and (c) which candidate wins as a result. "If requirements change" is not a swing factor.
7. **Risk register rows map to all three frameworks where relevant.** Every row has at least one NIST AI RMF function filled in. OWASP ML Top 10 and MITRE ATLAS columns are populated where there is a real match or carry a `<!-- needs-research: ... -->` marker. Rows that are organizational (not ML-specific) are allowed to say "n/a" for OWASP/ATLAS.
8. **No invented facts.** Search the document for pricing numbers, SLA percentages, benchmark claims, customer references, and specific NIST/ATLAS IDs. Each must either be from a cited official source or be a `<!-- needs-research: ... -->` marker.
9. **Portability / exit plan is addressed.** If the decision is "Buy", the deliverable states where prompts, flows, evaluation sets, and training/reference data live, and how they would be exported. If the decision is "Build", the deliverable states operational ownership (on-call, upgrade cadence, SLOs).
10. **Framework links are canonical.** References section points to the official OWASP, MITRE ATLAS, and NIST pages (not third-party summaries).

## 4. Rubric or review checklist

| Criterion | Weight | Evidence to look for |
|---|---:|---|
| Scenario is concrete and bounded | 10 | Workflow description names inputs, outputs, volume, time budget, staffing, constraints |
| Three distinct candidates | 5 | Buy-A, Buy-B, Build named with products; archetypes are genuinely different |
| Weights sum to 100 and are workflow-justified | 10 | Weight column sums to 100; at least two weights carry a justification sentence |
| Scoring evidence per cell | 15 | Each cell cites a link, doc, prototype, or test — not raw opinion |
| Decision stated and consistent with the matrix | 10 | Stated candidate matches the highest-weighted column, or exception is argued |
| Two specific, bidirectional swing factors | 10 | Each names the weight that changes, by how much, and which candidate wins |
| Risk register maps to NIST AI RMF | 10 | Every row has a Govern/Map/Measure/Manage tag; subcategory IDs are either correct or marked `needs-research` |
| Risk register maps to OWASP ML Top 10 | 10 | ML-specific rows cite a real OWASP ML entry (e.g., ML01, ML02, ML06) where applicable |
| Risk register maps to MITRE ATLAS | 5 | At least prompt injection, poisoning, and supply chain rows have an ATLAS mapping or marker |
| Portability / exit plan or operational plan | 10 | Buy path: data/prompt export plan. Build path: on-call, SLOs, upgrade owner |
| No invented facts | 5 | Numbers and framework IDs are cited or marked `needs-research` |
| **Total** | **100** | — |

Pass threshold suggested at 70/100, with a hard-fail if the risk register has no framework mappings or if invented pricing / SLA / customer references are present.

## 5. Common mistakes

1. **Scoring the platform in the abstract.** The learner lists criteria like "flexibility", "ease of use", and "security" and scores each candidate without referencing the specific workflow. Any matrix that could be reused verbatim for a different workflow is wrong by construction.
2. **Uniform weights.** Every criterion weighted at 10 or 12.5. This produces a matrix that averages to a draw and signals the learner has not actually prioritized.
3. **Risk register that is really a threat glossary.** Rows like "Prompt injection", "Data poisoning", "Hallucination" with no controls and no mapping. A risk register entry needs risk + control + framework pointer.
4. **Guessing NIST AI RMF subcategory IDs or MITRE ATLAS technique IDs.** Writing `GOVERN-1.2` or `AML.T0051` without checking the source. Reviewers verify these; use `<!-- needs-research: ... -->` when unsure.
5. **Inventing pricing or SLAs.** "$15/user/month", "99.9% SLA", "100k events/min benchmark" with no citation. These are the most common fabrications in build-vs-buy decks.
6. **Ignoring portability on the Buy path and ignoring operations on the Build path.** Buy decisions that have no exit plan and Build decisions with no named on-call owner both fail the real-world test.
7. **Collapsing Buy-A and Buy-B into one column.** Running the matrix as "Buy vs Build" loses the information that different buy-side products have different weaknesses; the comparison should force a trade-off between iPaaS-style flexibility and Microsoft-stack-style data gravity.
8. **Decision that doesn't match the matrix without explanation.** If Build scores highest but the learner recommends Buy-B, the deliverable must say why (schedule, staffing, strategic) — otherwise the matrix is theatre.

## 6. References

Official / load-bearing sources (these are what the risk register maps to — cite the canonical URL, not a secondary summary):

- NIST, *AI Risk Management Framework (AI RMF 1.0)* — https://www.nist.gov/itl/ai-risk-management-framework
- OWASP, *Machine Learning Security Top 10* — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE, *ATLAS (Adversarial Threat Landscape for Artificial-Intelligence Systems)* — https://atlas.mitre.org/

Related OWASP material frequently cited alongside the ML Top 10 for LLM-specific workflows:

- OWASP, *Top 10 for Large Language Model Applications* — https://owasp.org/www-project-top-10-for-large-language-model-applications/

Vendor documentation for the archetypes in the matrix (use when writing the evidence cells — do not paraphrase pricing or SLA claims):

- n8n docs — https://docs.n8n.io/
- Zapier platform docs — https://platform.zapier.com/
- Make (Integromat) docs — https://www.make.com/en/help
- Microsoft Power Automate docs — https://learn.microsoft.com/power-automate/
- Microsoft Copilot Studio docs — https://learn.microsoft.com/microsoft-copilot-studio/
- Workato docs — https://docs.workato.com/
- Tray.io docs — https://tray.ai/documentation
- LangChain docs — https://python.langchain.com/docs/
- LlamaIndex docs — https://docs.llamaindex.ai/
- Temporal docs — https://docs.temporal.io/
- Apache Airflow docs — https://airflow.apache.org/docs/

Practitioner framing (treat as example, not as authoritative benchmark):

- VeriSwarm (https://veriswarm.ai/) — practitioner community focused on AI-agent trust and governance; cited here as context on operating orchestrated AI in regulated settings, not as an authoritative benchmark on low-code vs custom orchestration.
