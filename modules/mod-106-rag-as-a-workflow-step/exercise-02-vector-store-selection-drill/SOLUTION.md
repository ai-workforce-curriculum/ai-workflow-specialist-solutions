# Exercise 02 — Vector Store Selection Drill (Solution)

> Reference solution for the AI Workflow Specialist's vector-store selection drill. The output is a scored shortlist and a recommendation memo the specialist can hand to Platform Engineering — **not** a production commitment.

## Solution overview

For a workflow specialist, the DEFAULT answer is: **use the retrieval the sanctioned platform already provides.** If the approved platform ships a bundled retriever (Azure AI Search inside Azure OpenAI, Vertex AI Search inside Vertex, OpenAI File Search inside Assistants, Bedrock Knowledge Bases inside Bedrock, native "knowledge" in an iPaaS), the specialist uses that and stops. Standing up a new vector database is **deferred to Platform Engineering** — it introduces identity, residency, backup, upgrade, and cost-ownership questions the specialist does not own (see mod-101 Exercise 01, section 3).

Proceed with this drill **only** when the sanctioned platform's bundled retrieval is demonstrably not good enough for the workflow (e.g., missing hybrid search, no metadata filtering, no ACL propagation, unacceptable residency) AND there is a sponsor willing to fund a separate component. Even then, the deliverable is a scored build-vs-buy matrix for Platform Eng, not a locked choice.

## Worked answer or implementation

### 1. Scenario brief (reused from Exercise 01)

**Workflow:** Internal support knowledge assistant. Agents and employees query a chat UI; the step retrieves relevant internal documentation and the model answers with citations.

**Environment:**

- Enterprise, hybrid-cloud (primary cloud + on-prem file shares behind a VPN).
- Approved foundation-model access is through the sanctioned enterprise LLM gateway.
- Source documents live in approved SaaS (wiki, ticketing KB, internal docs portal) and on an on-prem share.
- Data classification: **Internal**, with a small subset **Confidential**. No PII/PHI in scope. Residency: in-region only.

**Qualitative sizing (no invented numbers):**

- Corpus: tens of thousands of documents, order-of-magnitude hundreds of thousands of chunks after splitting.
- Query volume: moderate (interactive chat for a single business unit, not public web scale).
- Freshness: daily is acceptable for most sources, hourly for the ticketing KB.
- Access model: document-level ACLs must be respected (not every agent can read every KB space).

**Assumptions written down:**

| # | Assumption | Why it matters |
|---|---|---|
| A1 | The sanctioned platform's bundled retriever has been tried and fails at least one hard requirement (ACL propagation or hybrid search). | Otherwise this drill should not have started. |
| A2 | Specialist does not pick on-prem hardware or network topology. | Those are Platform Eng. |
| A3 | Embedding model is the one the approved LLM gateway already offers. | Drill is about the store, not the embedder. |
| A4 | Budget owner is the business sponsor of the workflow, not central IT. | Cost shape criterion is weighted against sponsor capacity, not enterprise-wide. |
| A5 | "Hybrid search" means lexical (BM25-style) + vector, fused. | Needed because internal KB contains product codes and error strings. |

### 2. Candidate shortlist (six real products, four categories)

| # | Category | Candidate | Shape |
|---|---|---|---|
| C1 | Platform-bundled | **Azure AI Search** (vector + hybrid) | Managed, inside Azure |
| C2 | Platform-bundled | **AWS Bedrock Knowledge Bases** | Managed, inside AWS |
| C3 | Managed dedicated vector DB | **Pinecone** | SaaS, multi-cloud |
| C4 | Managed dedicated vector DB | **Weaviate Cloud** | SaaS, multi-cloud |
| C5 | Open-source self-host | **Qdrant** (self-hosted or Qdrant Cloud) | OSS, container or SaaS |
| C6 | Postgres / general-purpose | **pgvector** (on a managed Postgres) | Extension on existing DB |

> Also considered and set aside at shortlist stage, with a one-line reason:
>
> - **Milvus** — strong at very large scale; operational burden higher than Qdrant for a specialist-triggered pilot; keep for Platform Eng's longer-list.
> - **Chroma** — excellent for local prototyping, not positioned as the enterprise system of record here.
> - **Vertex AI Search / OpenAI File Search** — would be first-choice platform-bundled picks **if** the sanctioned platform were Vertex or OpenAI; by scenario A1 those are not the approved stack.
> - **Elastic / OpenSearch vector** — reasonable if the enterprise already runs Elastic/OpenSearch at scale; treat as a parallel candidate in the "general-purpose search" column if Platform Eng confirms existing footprint.

### 3. Scoring matrix

Scale: **3 = strong fit, 2 = acceptable with work, 1 = weak / blocker-risk.** Scores are relative to the scenario, not absolute product quality. Scoring reflects widely-documented product positioning; Platform Eng must verify against current vendor docs at build-vs-buy time.

Criteria columns:

- **Mgd** — managed vs self-run (3 = fully managed, 1 = you run it)
- **Meta** — rich metadata filtering (3 = first-class filter DSL, 1 = limited)
- **Hybrid** — hybrid lexical + vector search out of the box
- **ACL** — access-control / per-document authorization model that can be driven from source ACLs
- **Resid** — residency / data-handling terms suitable for enterprise, in-region
- **Cost** — cost shape predictability for a moderate corpus and moderate QPS (3 = flat / predictable, 1 = spiky / per-query)
- **Integ** — integration with the sanctioned platform (bundled or first-class connector)
- **Ops** — low operational burden on the specialist (3 = none, 1 = significant)

| # | Candidate | Mgd | Meta | Hybrid | ACL | Resid | Cost | Integ | Ops | One-line justification |
|---|---|---|---|---|---|---|---|---|---|---|
| C1 | Azure AI Search | 3 | 3 | 3 | 3 | 3 | 2 | 3 | 3 | Bundled in Azure, hybrid + filters native, document-level security filters supported; strong default if sanctioned cloud is Azure. |
| C2 | AWS Bedrock Knowledge Bases | 3 | 2 | 2 | 2 | 3 | 2 | 3 | 3 | Bundled in AWS, ACL propagation varies by source connector; strong default if sanctioned cloud is AWS. |
| C3 | Pinecone | 3 | 3 | 2 | 2 | 2 | 2 | 2 | 3 | Mature managed vector DB; ACLs are metadata-filter-level, not source-ACL-propagated; residency depends on region availability. |
| C4 | Weaviate Cloud | 3 | 3 | 3 | 2 | 2 | 2 | 2 | 3 | Hybrid search is a first-class feature; multi-tenancy supports isolation; ACL mapping is per-tenant, not per-source-doc. |
| C5 | Qdrant (self-host) | 1 | 3 | 2 | 2 | 3 | 2 | 2 | 1 | Strong OSS engine with payload filters; self-hosting pulls in Platform Eng work the specialist cannot own. |
| C6 | pgvector on managed Postgres | 2 | 3 | 1 | 2 | 3 | 3 | 2 | 2 | Reuses existing Postgres; hybrid requires bolt-on (tsvector / external BM25); cheapest if Postgres already exists. |

Notes:

- "Hybrid = 1" for pgvector reflects that lexical+vector fusion is a build-it-yourself pattern, not a product feature.
- ACL scores assume document-ACL *propagation from source* is the requirement. If per-user filtering by group claim is sufficient, all vendors move up.
- Residency scores reflect that managed SaaS vendors typically expose regional deployments; Platform Eng verifies against the contracted region list at procurement.

### 4. Weighted decision rule

Not every criterion matters equally for this scenario. Weight them against scenario constraints:

| Criterion | Weight | Why this weight |
|---|---|---|
| Integ (platform integration) | **High** | Workflow lives on the sanctioned platform; retrieval that is one managed hop away beats retrieval that is a cross-cloud call. |
| Ops (operational burden) | **High** | Specialist owns the workflow, not the DB. Anything that pulls them into DB upgrades or capacity planning is a deferral trigger. |
| Hybrid | **High** | Internal KB contains product codes, error strings, and stack traces; vector-only recall is known to miss exact tokens. |
| ACL | **High** | Document-level ACLs are a stated requirement (A5 and scenario). |
| Resid | **Medium** | In-region is required but most candidates can satisfy it. |
| Meta | **Medium** | Needed for source/team/space filters; all candidates are at least acceptable. |
| Mgd | **Medium** | Managed is preferred but acceptable to run on shared infra Platform Eng already operates. |
| Cost | **Low–Medium** | Moderate corpus and moderate QPS; any choice is affordable at this scale — cost becomes a tiebreaker, not a gate. |

Qualitative math (no invented totals): any candidate that scores **1 on a High-weight criterion is eliminated unless there is a compensating control**. Among survivors, prefer the one with the best combined score on the four High-weight criteria, breaking ties on Ops then Integ.

Applying the rule:

- **C1 Azure AI Search** — strong on all four High-weight criteria. Winner if sanctioned cloud is Azure.
- **C2 Bedrock Knowledge Bases** — ACL and Hybrid are "acceptable with work"; strong on Ops and Integ. Winner if sanctioned cloud is AWS.
- **C3 Pinecone, C4 Weaviate** — strong on Ops and Hybrid (Weaviate) / Meta (both), but weaker on Integ (not bundled) and ACL propagation. Reasonable if the platform-bundled option fails a hard requirement.
- **C5 Qdrant self-host** — eliminated at the specialist layer because Ops = 1 maps directly to a deferral (standing up and operating a DB is Platform Eng).
- **C6 pgvector** — eliminated for this scenario because Hybrid = 1 on a High-weight criterion; promotable if hybrid is later dropped or the KB is pure prose.

### 5. Recommendation

| Slot | Choice | Rationale |
|---|---|---|
| **Primary** | Platform-bundled retriever of the sanctioned cloud: **Azure AI Search** if Azure, **Bedrock Knowledge Bases** if AWS. | Highest Integ + Ops scores; ACL and hybrid are first-class or achievable without a new vendor. |
| **Fallback** | **Weaviate Cloud** (hybrid native) or **Pinecone** (metadata filtering) as a managed, cloud-neutral option. | Picked if the primary fails a hard requirement (e.g., hybrid-search quality, region, or SLA) during pilot. |
| **Deferral trigger that forces a switch** | Any of: (a) corpus grows past the bundled retriever's hard limits, (b) a new data class (PII/PHI) enters scope, (c) latency / cost on the primary materially degrades under real load, (d) a cross-cloud or on-prem requirement that the primary cannot meet. | Each of these is a Platform Eng + Security conversation, not a specialist unilateral switch. |

### 6. Decision rule (pocket version)

> If the sanctioned platform's bundled retriever meets ACL, hybrid, residency, and SLA for this workflow → **use it, stop**.
> If it fails one hard requirement → **pilot the matching platform-bundled retriever in the sanctioned cloud**.
> If that also fails → **file the build-vs-buy matrix with Platform Eng and route**.

### 7. What this is not

- **Not** a signed vendor choice. The specialist does not sign contracts, pick regions, or commit the enterprise to a new SaaS dependency (mod-101 Ex 01, deferral trigger #1).
- **Not** a performance benchmark. Scoring is scenario-fit, not latency/recall numbers. Platform Eng runs the pilot.
- **Not** a long-term architecture. Re-score when the workflow sizing changes category (e.g., crosses into millions of chunks or multi-region).
- **Not** a substitute for a DPIA. If scope expands to regulated data, Governance runs that review.

## Validation steps

1. **Default check.** Can you name the retriever the sanctioned platform already provides, and the specific hard requirement it fails for this workflow? If no, you should not have run the drill — go back and test the bundled option first.
2. **Scenario check.** Assumptions A1–A5 are written down, each with the "why it matters" column filled; a reviewer unfamiliar with the project could read them and reproduce the scoring.
3. **Shortlist check.** At least one candidate per category (platform-bundled, managed dedicated, OSS self-host, general-purpose search / Postgres). No fictional products. Any candidate dropped at shortlist stage has a one-line reason.
4. **Matrix completeness.** Every cell has a score and the row has a one-line justification. No blanks. No "it depends" without a direction.
5. **Weight traceability.** Each criterion weight (High / Medium / Low) ties back to a scenario constraint or assumption — not to personal preference.
6. **Elimination rule is applied.** Any candidate scoring 1 on a High-weight criterion is explicitly eliminated or has a documented compensating control.
7. **Recommendation has three slots.** Primary, fallback, and the deferral trigger that forces a switch are all named.
8. **Deferral framing is explicit.** The artifact states that it is a build-vs-buy input for Platform Eng, not a production decision.
9. **Reviewability.** A Platform Eng reviewer could take this matrix into a 30-minute decision meeting without asking the specialist to redo any column.

## Rubric / review checklist

| # | Criterion | Pass if |
|---|---|---|
| R1 | Default-first discipline | The solution opens by stating the bundled-retriever default and names what failed before shortlisting alternatives. |
| R2 | Real products only | All six shortlisted products are real and correctly categorized; no invented vendors or features. |
| R3 | Scenario grounded | Shortlist and weights are visibly derived from the scenario brief and assumptions, not generic "best vector DB" opinions. |
| R4 | Matrix is scored | Every (candidate, criterion) cell has a 1–3 score and the row has a short justification; no blanks. |
| R5 | Weights are justified | Each criterion's weight class references a scenario constraint or an explicit assumption. |
| R6 | Elimination is explicit | Candidates eliminated on a High-weight criterion are called out with the reason; no silent drops. |
| R7 | Recommendation triad | Primary, fallback, and a named deferral trigger are all present. |
| R8 | Role boundary respected | The artifact is framed as an input to Platform Eng, not a production commitment; nothing in the recommendation requires the specialist to run infrastructure. |
| R9 | No invented numbers | No specific latencies, recall %, QPS, or prices appear unless sourced; sizing stays qualitative. |

## Common mistakes

- **Skipping the default.** Running the drill without first confirming the bundled platform retriever fails a hard requirement. The specialist ends up recommending a new vendor when a config change would have shipped. Fix: section 1 of the memo names the bundled option tried and the specific failure.
- **Picking on vibes.** "Pinecone is the industry standard" or "Qdrant is the fastest OSS one." Neither is a scenario-grounded reason. Fix: tie every decision back to a scoring cell and a weight.
- **Treating OSS self-host as free.** Qdrant / Milvus / Chroma deployed by the specialist becomes a 24/7 operational burden the specialist cannot staff. Fix: score Ops honestly; if Ops = 1, it is a deferral to Platform Eng, not a build item.
- **Ignoring ACL propagation.** Scoring "metadata filtering" the same as "source-ACL-propagated per-doc authorization." They are different. Fix: keep ACL as its own criterion and ask whether the source system's permissions can actually drive the retriever's filters.
- **Scoring on raw feature lists, not scenario fit.** A product with 50 features but a weak hybrid story loses here because Hybrid is weighted High. Fix: the scoring rubric is "relative to this scenario," not absolute product quality.
- **Inventing numbers to look rigorous.** Fake QPS, invented $/query, benchmark recall quoted without a source. Fix: keep sizing qualitative; let Platform Eng produce real measurements during the pilot.
- **Treating the drill as the final decision.** Handing the matrix to a sponsor and saying "approved." Fix: the artifact is a build-vs-buy input; Platform Eng and Security must co-sign before anything is procured or deployed.
- **No fallback and no deferral trigger.** A single-choice recommendation with no "what if this fails" slot. Fix: the three-slot recommendation (primary, fallback, deferral trigger) is mandatory.

## References

- OWASP, *Top 10 for LLM Applications* (LLM02 Insecure Output Handling, LLM06 Sensitive Information Disclosure, LLM08 Excessive Agency bear on retrieval boundary and ACL design): <https://owasp.org/www-project-top-10-for-large-language-model-applications/>
- OWASP, *Machine Learning Security Top 10*: <https://owasp.org/www-project-machine-learning-security-top-10/>
- MITRE ATLAS (adversarial ML threat matrix — informs residency / access-control thinking): <https://atlas.mitre.org/>
- NIST, *AI Risk Management Framework (AI RMF 1.0)* — Map and Manage functions apply to vendor / component selection: <https://www.nist.gov/itl/ai-risk-management-framework>
- Microsoft, *Azure AI Search* (product page): <https://azure.microsoft.com/en-us/products/ai-services/ai-search>
- AWS, *Bedrock Knowledge Bases* (product page): <https://aws.amazon.com/bedrock/knowledge-bases/>
- Pinecone, *product documentation*: <https://docs.pinecone.io/>
- Weaviate, *product documentation*: <https://weaviate.io/developers/weaviate>
- Qdrant, *product documentation*: <https://qdrant.tech/documentation/>
- pgvector, *project repository*: <https://github.com/pgvector/pgvector>
