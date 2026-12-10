# Exercise 04 — Chunking, Embedding, Top-k, and Metadata Configuration (Solution)

> Reference solution for the AI Workflow Specialist's "four knobs that make or break a RAG step" drill. Scenario: the internal support knowledge assistant from exercise 01. The deliverable is a set of worked configs — chunking spec, embedding choice, retriever config, metadata schema — that stitch into one joint YAML the workflow build can lift directly.

## Solution overview

A RAG step is not tuned by one dial. It is tuned by four coupled dials — chunking, embedding, top-k / rerank, metadata — and each one changes what the others should be. This solution produces an opinionated default for the support-KB scenario, writes each dial as a reviewable config rather than a prompt-engineered guess, and ends with a single joint YAML block that the workflow platform can consume. The defaults below are starting points, not final values; section 3 (validation) names the measurements that decide whether to move them.

The scenario constraints carried forward from exercise 01:

- Corpus: internal support KB articles, product runbooks, and release notes. Multi-tenant (per-product). Mixed prose, tables, code blocks, and PDFs.
- Users: internal support agents. Latency budget on the retrieval step is tight (sub-second p95). Answers must cite.
- Governance: tenant isolation is non-negotiable; deprecated content must not surface; some articles are internal-only and must never leak to external surfaces.

## Worked answer or implementation

### 1. Chunking

#### 1.1 Decision rule

| Priority | Strategy | When it is the right choice |
|---|---|---|
| Default | **Structure-aware** (split by h1 / h2 / h3, keep code blocks and tables intact) | Source has headings, markdown, or a parseable DOM. True for support KB, runbooks, release notes. |
| Fallback | **Fixed-size** (token window, no structure signal) | Source is a flat blob — chat transcripts, scraped text, OCR output with no reliable headings. |
| Tuning knob | **Sliding-window overlap** on top of either strategy | Used to reduce boundary-loss when a fact straddles two chunks. Not a strategy; a parameter. |

Rule of thumb for size, stated qualitatively because the right value is eval-driven:

| Target use | Chunk size (starting point) | Overlap (starting point) |
|---|---|---|
| Fact lookup (short Q&A, lookup-by-term) | ~128–256 tokens | ~10–15% of chunk size |
| Mixed Q&A + short reasoning (this scenario) | ~512–1024 tokens | ~10–20% of chunk size |
| Long-form reasoning (policy summarization, multi-step analysis) | ~1500+ tokens | ~15–20% of chunk size |

These are starting defaults. The actual value must come from the evaluation harness (section 3). Do not ship chunk size as "whatever the tutorial used".

#### 1.2 Worked chunking spec

```yaml
# chunking.yaml — support KB
version: 1
strategy: structure_aware
split_on:
  - heading_h1
  - heading_h2
  - heading_h3
max_tokens_per_chunk: 800
min_tokens_per_chunk: 120           # merge tiny sections upward into their parent
overlap_tokens: 100                 # ~12.5% of max; tune via eval
preserve_intact:
  - fenced_code_blocks              # never split across ``` boundaries
  - markdown_tables                 # keep header row with the row-body
  - admonition_blocks               # note / warning / caution callouts
  - list_items                      # do not split mid-list
tokenizer: cl100k_base              # match the embedding model's tokenizer family
whitespace: normalize_but_preserve  # collapse runs of spaces/newlines; do NOT strip
pdf_handling:
  mode: layout_aware                # use a layout-aware extractor, not plain text()
  drop_headers_footers: true        # repeating page header/footer only
prefix_each_chunk_with:
  # heading breadcrumb anchors every chunk to its context
  template: "{product} / {section_breadcrumb}\n\n"
chunk_id:
  # deterministic, reproducible across reindexes of the same source version
  template: "{source_id}:{version}:{ordinal}"
```

#### 1.3 Anti-patterns to avoid

| Anti-pattern | Why it hurts | Fix |
|---|---|---|
| Mid-sentence / mid-token splits | Retrieval returns half a sentence; the LLM hallucinates the other half | Split on sentence or heading boundaries; let a small tail spill over the limit rather than cut a sentence |
| Dropping code fences | Code answers lose syntax context and get mis-attributed | `preserve_intact: fenced_code_blocks` |
| Dropping table headers | A row like `500 / timeout / retry` is unrecoverable without its header | Keep the header row with every row chunk, or keep the table whole |
| Stripping all whitespace | Loses paragraph and list structure the model relies on | Normalize whitespace; do not delete it |
| Treating PDFs as `.txt` | Column-flow and table structure are destroyed | Use a layout-aware extractor; drop repeating headers/footers only |
| No heading breadcrumb in the chunk | The chunk arrives at the model with no idea what article or section it is from | Prefix each chunk with `product / h1 / h2 / h3` |
| Chunk IDs that change on reindex | Audit trails and citations break | Deterministic IDs from `source_id:version:ordinal` |

### 2. Embedding

#### 2.1 Selection criteria

| Criterion | What to check | Why it matters for this scenario |
|---|---|---|
| Dimensionality | Vector width (e.g., 384 / 768 / 1024 / 1536 / 3072) | Larger = more storage, slower ANN, marginal accuracy gain beyond a point. Tight p95 retrieval budget rewards smaller dims if quality holds. |
| Domain fit | Trained on text / code / multilingual? Any domain adaptation? | Support KB is mixed prose + code snippets. A general-purpose text model with reasonable code handling is a fit; a code-only model is not. |
| Hosting | Vendor API vs self-hosted open weights | Vendor API: lower ops burden, data-handling terms matter. Self-host: control, but platform-engineering territory — likely deferred. |
| Stability | Is this model version pinned? What is the deprecation policy? | Any embedding change forces a full reindex. Pick a model with a clear versioning story. |
| Licensing / data handling | Will the vendor train on our data? Retention? Region? | Internal KB may contain customer-identifiable info. Match the data classification from governance. |
| Tokenizer | Which tokenizer family? Does it match the chunker? | Chunk sizing in tokens is wrong if the tokenizer differs between chunker and embedder. |
| Cost at steady state | Price per 1M input tokens for index + query traffic | Index is one-time per version; queries are steady state. Model the steady-state cost, not the index cost. |

#### 2.2 Worked recommendation

For this scenario the default is **a mainstream general-purpose text embedding model from the approved vendor list**, pinned to a specific version, with a mid-tier dimensionality (dense enough for quality, small enough for ANN latency). Acceptable classes:

- A current OpenAI `text-embedding-3` family model, pinned to a specific size.
- A Cohere `embed-v3` tier (English or multilingual, matching corpus language).
- An open-source e5 / bge-class model, self-hosted *only if Platform Engineering already offers it as a service* — otherwise this is a deferral trigger, not a specialist decision.

Before picking, confirm which of these is on the organization's approved-vendor list for the sanctioned platform. Do not rank based on public MTEB leaderboard positions — those shift between model releases and the published numbers do not reflect this corpus. Run the in-house eval in section 3 against two candidates and decide from those numbers.

Qualitative notes:

- Do not quote public benchmark scores to justify the pick. Run a small in-house eval set (section 3) on two candidate models and decide from that.
- Match the tokenizer in `chunking.yaml` to the embedder's tokenizer family; mismatched tokenizers mean the 800-token chunk cap is approximate at best.
- Do not pick a "best on every leaderboard" model for a simple KB — dimensionality cost at steady state can dominate.

#### 2.3 Reindex plan (any embedding change)

| Trigger | Required response |
|---|---|
| Embedding model changed (vendor, family, or version) | **Full reindex.** Vectors from different models are not compatible. |
| Embedding dimension changed | Full reindex. Index schema changes. |
| Chunking spec changed | Full reindex. Chunks are the unit of a vector. |
| Metadata schema changed (new filter field) | Backfill the new field; no re-embedding needed if chunk text is unchanged. |
| Source content updated | Re-embed affected chunks only, keyed by `source_id:version`. |

```yaml
# index.yaml — versioning
index_name: support_kb
index_version: "2026-12-09.v1"      # bump on ANY embedding or chunking change
embedding:
  provider: <approved-vendor>
  model: <pinned-model-id>
  dimension: <pinned-dimension>
  tokenizer: cl100k_base
reindex_policy:
  on_embedding_change: full
  on_chunking_change: full
  on_metadata_schema_change: backfill_fields_only
  on_source_update: incremental_by_source_id
dual_write_window_days: 7            # write to old + new index during cutover
cutover: blue_green                   # flip read traffic atomically
```

### 3. Top-k and reranking

#### 3.1 Rule of thumb

- Retrieve **~10–30** candidates from the dense/sparse hybrid.
- Rerank down to **~3–8** passages before sending to the generation step.
- Top-k alone is not a quality dial. Raising k adds noise and tokens without a rerank stage; raising rerank-k adds cost without a better retriever.
- Hybrid search (dense + BM25/keyword) is on by default; many real queries are exact-term lookups (error codes, SKUs, flag names) that pure dense retrieval handles poorly.
- Metadata pre-filtering is on by default; it is cheaper and safer than post-filtering and is the mechanism for tenant isolation.

#### 3.2 Worked retriever config

```yaml
# retriever.yaml — support KB
retriever:
  mode: hybrid
  dense:
    index: support_kb
    index_version: "2026-12-09.v1"
    similarity: cosine
    k_dense: 20
  sparse:
    engine: bm25
    k_sparse: 20
  fusion:
    method: reciprocal_rank_fusion
    k_after_fusion: 20
pre_filter:
  # applied BEFORE similarity search — not post-filter
  must:
    - field: tenant_id
      op: equals
      value: "${request.tenant_id}"
    - field: visibility
      op: in
      value_from: "${request.user_role_visibility_set}"
    - field: deprecated
      op: equals
      value: false
  should:
    # freshness boost; does not exclude older content, just reorders ties
    - field: updated_at
      op: recency_boost
      half_life_days: 180
rerank:
  enabled: true
  model: <approved-rerank-model>       # cross-encoder reranker
  input_k: 20
  output_k: 6
  score_threshold: 0.35                # drop low-confidence passages even within top-6
post_filter:
  # final safety net; pre-filter is primary
  drop_if:
    - field: data_class
      op: not_in
      value_from: "${request.allowed_data_classes}"
budgets:
  retrieval_p95_ms: 800
  rerank_p95_ms: 400
```

Notes:

- The rerank `score_threshold` prevents "we returned 6 passages, so we must have an answer" failures. If fewer than N pass the threshold, the no-answer / low-confidence branch (exercise 05) owns the response.
- The retriever returns `output_k=6` passages, their metadata, and their scores. The generation step cites by `source_url` + `section_breadcrumb`.

### 4. Metadata

#### 4.1 Metadata schema

| Field | Type | Required | Purpose | Example |
|---|---|---|---|---|
| `source_id` | string | yes | audit, dedupe, incremental re-embed key | `kb-article-00421` |
| `source_url` | string (URL) | yes | citation surfaced to the end user | `https://kb.internal/articles/00421` |
| `section_breadcrumb` | string | yes | citation precision + chunk prefix | `Billing / Refunds / Partial refunds` |
| `author` or `owner` | string | yes | audit, routing of stale content | `support-eng@` |
| `updated_at` | ISO-8601 datetime | yes | freshness boost, staleness filter | `2026-11-14T10:22:00Z` |
| `visibility` | enum | yes | role-based access filter | `internal`, `internal_restricted`, `partner`, `public` |
| `data_class` | enum | yes | governance filter, DLP boundary | `public`, `confidential`, `pii`, `regulated` |
| `version` | string | yes | reproducibility of citation across edits | `2026-11-14.v3` |
| `product` | string | yes | per-product scoping, release-note routing | `widget-pro` |
| `tenant_id` | string | yes | **hard** multi-tenant isolation | `acme-corp` |
| `deprecated` | boolean | yes | exclude retired articles from retrieval | `true` / `false` |
| `content_type` | enum | no | reranker hint, UI badge | `article`, `runbook`, `release_note`, `faq` |
| `language` | ISO code | no | multilingual routing | `en`, `fr-CA` |

Field-usage tagging — every field falls into at least one of three roles:

| Role | Fields | Notes |
|---|---|---|
| Filter (pre-search) | `tenant_id`, `visibility`, `deprecated`, `product`, `data_class`, `language` | Must be indexed as structured fields in the vector store. |
| Cite (surfaced to user) | `source_url`, `section_breadcrumb`, `updated_at`, `version` | Rendered in the answer; load-bearing for trust. |
| Audit (logged, not surfaced) | `source_id`, `author`, `version`, `data_class`, `tenant_id` | Captured in the trace, not shown to the user. |

#### 4.2 Filtering patterns

| Pattern | Implementation | Why |
|---|---|---|
| Tenant isolation | `pre_filter.must: tenant_id == request.tenant_id` | Hard boundary; a cross-tenant leak is a governance incident, not a quality issue. Never post-filter. |
| Freshness boost | `updated_at` recency boost in fusion stage | Prefer newer content on ties without excluding older evergreen content. |
| Exclude deprecated | `pre_filter.must: deprecated == false` | Deprecated content is worse than missing content — it is confidently wrong. |
| Restrict by product | `pre_filter.must: product in request.product_scope` | Keeps a widget-pro agent from pulling widget-lite runbooks. |
| Visibility by role | `pre_filter.must: visibility in user_role_visibility_set` | Role → allowed visibility values is set by SSO claims, not by the workflow. |
| Data-class ceiling | `post_filter.drop_if: data_class not in allowed_data_classes` | Belt-and-braces check before passing to generation; pre-filter is primary. |
| Staleness alarm | Offline: count chunks with `updated_at > 365 days` that still rank in top-k | Signals a curation debt, not a RAG bug. |

### 5. Joint worked config

Stitched end-to-end for the support-KB scenario. This is the artifact to hand to the workflow platform.

```yaml
# rag_step.yaml — support KB, single source of truth
version: 1
index:
  name: support_kb
  version: "2026-12-09.v1"
  dual_write_window_days: 7
  cutover: blue_green

chunking:
  strategy: structure_aware
  split_on: [heading_h1, heading_h2, heading_h3]
  max_tokens_per_chunk: 800
  min_tokens_per_chunk: 120
  overlap_tokens: 100
  preserve_intact: [fenced_code_blocks, markdown_tables, admonition_blocks, list_items]
  tokenizer: cl100k_base
  whitespace: normalize_but_preserve
  pdf_handling:
    mode: layout_aware
    drop_headers_footers: true
  prefix_each_chunk_with:
    template: "{product} / {section_breadcrumb}\n\n"
  chunk_id_template: "{source_id}:{version}:{ordinal}"

embedding:
  provider: <approved-vendor>
  model: <pinned-model-id>
  dimension: <pinned-dimension>
  tokenizer: cl100k_base
  reindex_policy:
    on_embedding_change: full
    on_chunking_change: full
    on_metadata_schema_change: backfill_fields_only
    on_source_update: incremental_by_source_id

metadata_schema:
  required:
    - {name: source_id,          type: string,   role: [audit]}
    - {name: source_url,         type: url,      role: [cite]}
    - {name: section_breadcrumb, type: string,   role: [cite]}
    - {name: author,             type: string,   role: [audit]}
    - {name: updated_at,         type: datetime, role: [filter, cite]}
    - {name: visibility,         type: enum,     role: [filter]}
    - {name: data_class,         type: enum,     role: [filter, audit]}
    - {name: version,            type: string,   role: [cite, audit]}
    - {name: product,            type: string,   role: [filter]}
    - {name: tenant_id,          type: string,   role: [filter, audit]}
    - {name: deprecated,         type: boolean,  role: [filter]}
  optional:
    - {name: content_type,       type: enum,     role: [filter]}
    - {name: language,           type: string,   role: [filter]}

retriever:
  mode: hybrid
  dense:   {index: support_kb, similarity: cosine, k_dense: 20}
  sparse:  {engine: bm25,                           k_sparse: 20}
  fusion:  {method: reciprocal_rank_fusion, k_after_fusion: 20}
  pre_filter:
    must:
      - {field: tenant_id,  op: equals, value: "${request.tenant_id}"}
      - {field: visibility, op: in,     value_from: "${request.user_role_visibility_set}"}
      - {field: deprecated, op: equals, value: false}
    should:
      - {field: updated_at, op: recency_boost, half_life_days: 180}
  rerank:
    enabled: true
    model: <approved-rerank-model>
    input_k: 20
    output_k: 6
    score_threshold: 0.35
  post_filter:
    drop_if:
      - {field: data_class, op: not_in, value_from: "${request.allowed_data_classes}"}
  budgets:
    retrieval_p95_ms: 800
    rerank_p95_ms: 400

observability:
  log_per_query:
    - request.tenant_id
    - retriever.k_after_fusion
    - rerank.output_k
    - rerank.score_min
    - rerank.score_max
    - latency_ms.retrieval
    - latency_ms.rerank
    - cost.embedding_tokens
    - cost.rerank_tokens
  sample_rate_for_passage_logging: 0.05   # sample passages for eval replay

no_answer:
  # wired to exercise 05 — this step does not invent answers
  trigger_if:
    - rerank.output_k == 0
    - rerank.score_max < 0.35
  action: return_low_confidence
```

## Validation steps

Run these before promoting the config from dev to stage, and re-run on every version bump.

1. **Build a held-out question set.** Collect 50–100 real support questions with known good answers and known source articles. Half should be "easy / exact-term" and half "paraphrased / cross-section". Freeze this set as `eval/questions.jsonl`.
2. **Precision@k on retrieval.** For each question, check whether the known-good `source_id` appears in the top-k passages returned by the retriever before rerank (`k=20`) and after rerank (`k=6`). Report precision@20 and precision@6 as separate numbers. Target precision@6 qualitatively: well above precision@20, and well above a baseline of "no rerank, dense only".
3. **Answer faithfulness.** For each question, generate an answer from the top-6 passages and check whether every factual claim in the answer is supported by one of the cited passages. Measure as a rate (supported claims / total claims). Human-grade or use an LLM-as-judge with spot-check. Treat it as directional, not absolute.
4. **No-answer behavior.** Include 10–15 questions whose answers are **not** in the KB. Measure the rate at which the step returns the low-confidence branch instead of a fabricated answer. Target: close to 100%.
5. **Tenant isolation test.** Run a fixed query under two different `tenant_id` values and confirm **zero** cross-tenant passages appear. This is a pass/fail gate, not a metric. Any failure blocks promotion.
6. **Deprecated and visibility filters.** Mark a known article as `deprecated: true` or `visibility: internal_restricted`; confirm it no longer surfaces for a role that should not see it.
7. **Cost per 1K queries.** Instrument embedding, retrieval, and rerank costs per query. Multiply out to 1K queries at expected traffic mix. Compare against the budget in the workflow's ROI sheet. Qualitative target: cost is predictable and bounded; a surprise-heavy workload (long documents, long queries) should not blow the budget by an order of magnitude.
8. **p95 latency.** Measure p95 for retrieval and p95 for rerank separately. Confirm both are inside the budgets in `rag_step.yaml` (`800 ms` retrieval, `400 ms` rerank) on the stage environment. If either misses, tune `k_after_fusion` or the rerank model tier before shipping.
9. **Reindex dry run.** Bump `index_version`, run the full pipeline into a shadow index, dual-read for a window, and confirm precision@6 is at least as good as the current index before cutting over.
10. **Config lint.** Confirm `chunking.tokenizer == embedding.tokenizer`, every required metadata field is present in the ingest pipeline, and every filter field in `retriever.pre_filter` is actually indexed.

## Rubric or review checklist

- [ ] Chunking spec names a **primary strategy** (structure-aware) and a **fallback**; chunk size and overlap are stated as starting points with an eval plan, not as fixed truths.
- [ ] Chunking preserves **code blocks, tables, and list items intact** and includes a **heading breadcrumb** prefix per chunk.
- [ ] Embedding choice names a **pinned model + version + dimension + tokenizer**, and the tokenizer matches the chunker.
- [ ] A **reindex policy** is written down and covers model change, dimension change, chunking change, metadata change, and source update.
- [ ] Retriever is **hybrid (dense + sparse)** with **metadata pre-filtering** and a **rerank** stage; top-k is split into retrieve-k and rerank-k, not a single number.
- [ ] Metadata schema includes every required field from the brief (`source_id`, `source_url`, `section_breadcrumb`, `author/owner`, `updated_at`, `visibility`, `data_class`, `version`, `product`, `deprecated`) and tags each field as filter, cite, or audit.
- [ ] **Tenant isolation** is enforced via pre-filter, not post-filter, and is validated by an explicit test.
- [ ] A **joint YAML** exists that a workflow platform could lift directly — chunking, embedding, metadata schema, retriever, observability, and no-answer trigger are all present in one file.
- [ ] Validation plan names **precision@k, faithfulness, no-answer rate, cost per 1K, and p95 latency** and ties each to a concrete pass/fail gate.
- [ ] No invented benchmark numbers or MTEB rankings are used to justify embedding choice.

## Common mistakes

- **Shipping tutorial defaults.** Picking "chunk size 1000, overlap 200" because a blog post said so, and never running the eval. Fix: treat sizes as starting points; the eval harness decides the final value.
- **Mismatched tokenizers.** Chunker counts tokens with one tokenizer, embedder uses another — the 800-token "cap" becomes a lie, and the embedder silently truncates. Fix: pin the tokenizer in both configs and lint for equality.
- **Treating top-k as the quality dial.** Raising k from 5 to 50 without a rerank step adds noise and token cost, not quality. Fix: separate retrieve-k from rerank-k; rerank is where quality is recovered.
- **Post-filtering for tenant isolation.** Returning 20 candidates and then filtering out the wrong-tenant ones. This is both a leak risk and wasteful. Fix: pre-filter on `tenant_id` before similarity search.
- **Changing the embedding model without a reindex plan.** New vectors in the same index as old vectors means similarity is undefined. Fix: embedding change → full reindex, versioned index, blue/green cutover.
- **Dropping metadata on ingest.** The citation step has nothing to cite because `source_url` was not carried into the chunk record. Fix: ingest pipeline must populate every "required" field in the schema or fail loudly.
- **Treating PDFs as plain text.** Extracting a PDF with a text-only extractor destroys tables and column flow; the chunks are then garbage no matter the chunk size. Fix: layout-aware extraction, explicit handling of headers/footers.
- **Over-trusting public benchmark scores.** Picking an embedding model because it ranks high on a public leaderboard that was not scored on your corpus. Fix: run a small in-house eval on two candidates and let that decide.

## References

- OWASP, *Top 10 for LLM Applications*: <https://owasp.org/www-project-top-10-for-large-language-model-applications/>
- OWASP, *Machine Learning Security Top 10*: <https://owasp.org/www-project-machine-learning-security-top-10/>
- MITRE ATLAS: <https://atlas.mitre.org/>
- NIST AI Risk Management Framework (AI RMF 1.0): <https://www.nist.gov/itl/ai-risk-management-framework>
