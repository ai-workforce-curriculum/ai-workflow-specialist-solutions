# Exercise 01 — Knowledge Workflow Shape Sketch (Solution)

> Reference solution for the AI Workflow Specialist's "knowledge workflow shape sketch" drill. The goal is a one-page design that locks in **what question is being answered**, **who is asking**, **which knowledge sources are in-scope**, **where retrieval sits in the step graph**, and **what the final answer looks like** — before anyone picks a vector store, writes a chunker, or wires a connector.

## Solution overview

This solution is a one-page design sketch for a knowledge-grounded workflow, produced before any code or infrastructure is chosen. For the AI Workflow Specialist, the sketch is the artifact that turns a vague "we should build a RAG thing" request into a scoped, routable workflow with a named user, a bounded source list, a committed answer shape, and an explicit deferral list for everything that comes later. The worked example below picks one concrete workflow — an internal Tier-1 support knowledge assistant — and walks it from job-to-be-done through step graph to success metrics. If a grader could redraw the step graph and reconstruct the source inventory from memory, the sketch did its job.

## Worked answer or implementation — Internal Support Knowledge Assistant

### 1. Job-to-be-done (one-liner)

> When a **Tier-1 Support Representative** is working a live customer ticket and needs to answer a **product configuration or limits question**, they can ask the assistant in natural language and receive a **cited answer** drawn from product documentation, release notes, and the internal support knowledge base — in under the time it would take to search those sources manually, and with every claim traceable to a source.

Who it serves: Tier-1 Support Reps (primary), Tier-2 escalation engineers (secondary read-only).
Who it does *not* serve (yet): end customers directly, sales, partners. Those are separate workflows with different data classes and tone requirements.

### 2. As-is vs to-be

| Dimension | As-is (today) | To-be (with this workflow) |
|---|---|---|
| Entry point | Rep opens 3–5 tabs: docs portal, release-notes page, internal KB, Slack search, a pinned FAQ | Rep types the question into one assistant panel inside the ticketing tool |
| Search behavior | Keyword search across each source, mental merge of results | Single natural-language query; retrieval happens once across a curated index |
| Answer synthesis | Rep reads and copy/pastes from several pages | Assistant returns a short written answer grounded in retrieved passages |
| Citation | Rep manually links source URLs into the ticket (often forgotten) | Every claim in the answer is cited with a source title and deep link |
| Freshness risk | Rep may land on outdated doc versions via Google | Index is refreshed on a committed cadence; stale results flagged |
| Escalation | Rep guesses when to escalate | Assistant refuses with a clear reason when the corpus does not support an answer, and offers an escalation path |
| Audit | No record of which sources were consulted | Every answer logs query, retrieved doc IDs, and the final answer |

Baseline measurement that must exist before cutover: a 10-ticket time study of the as-is path, time-to-cited-answer per ticket, and rep-rated confidence (1–5).

### 3. Source inventory

This is the authoritative list of what is in the corpus for v1. Anything not in this table is **out of scope** and the assistant must refuse rather than guess.

| # | Source | Data class | Owner (role / team) | Freshness requirement | Refresh mechanism |
|---|---|---|---|---|---|
| 1 | Public product documentation site | Public | Docs team / Product | Within 24 hours of publish | Scheduled crawl of the public docs sitemap |
| 2 | Public release notes | Public | Release management | Within 24 hours of release | Scheduled crawl of the release-notes feed |
| 3 | Internal support knowledge base (sanctioned articles only) | Internal | Support Enablement | Within 7 days of edit | API pull on a nightly schedule |
| 4 | Internal configuration-limits reference sheet | Internal | Product Management | Within 7 days of edit | Scheduled export from the system of record |
| 5 | Pinned "known issues" bulletin | Internal | Support Enablement | Within 1 business day | Manual re-index on publish, nightly safety net |

Sources deliberately **excluded** from v1 (to be reconsidered in a later iteration, with a separate data-class review):

- Customer-specific ticket history (confidential, PII risk, needs tenant isolation).
- Engineering design documents (confidential, often forward-looking and unapproved for support use).
- Slack channels (unstructured, mixed data classes, no single owner).
- Partner-facing portals (different audience, different tone).

Rationale: v1 restricts the corpus to **sanctioned, owned, and classifiable** sources. Mixing in confidential or unowned sources without an access-control model blows up the scope of this sketch and is explicitly deferred to later exercises in the module.

### 4. Workflow shape — step graph

The sketch commits to a linear graph with one refuse branch. No multi-hop retrieval, no agent loops, no tool use beyond retrieval. Those are deliberate non-goals for v1.

```
                   +-----------------------------+
                   |  TRIGGER                    |
                   |  Rep types a question in    |
                   |  the ticket-tool side panel |
                   +--------------+--------------+
                                  |
                                  v
                   +-----------------------------+
                   |  INTAKE                     |
                   |  - normalize question       |
                   |  - attach rep + ticket ctx  |
                   |  - classify in-scope?       |
                   +--------------+--------------+
                                  |
                   in-scope?  yes |          no
                        +---------+---------+
                        |                   |
                        v                   v
         +-----------------------------+   +-----------------------------+
         |  RETRIEVE                   |   |  REFUSE (out of scope)      |
         |  - query the curated index  |   |  - short reason             |
         |  - return top-k passages    |   |  - suggested escalation     |
         |    with source metadata     |   |  - log event                |
         +--------------+--------------+   +--------------+--------------+
                        |                                 |
                        v                                 |
         +-----------------------------+                  |
         |  AUGMENT                    |                  |
         |  - rank + dedupe passages   |                  |
         |  - build grounded context   |                  |
         |  - enforce token budget     |                  |
         +--------------+--------------+                  |
                        |                                 |
            enough grounding?  yes      no                |
                        +----------+----+                 |
                        |               |                 |
                        v               v                 |
         +--------------------------+  +-------------------------------+
         |  GENERATE                |  |  REFUSE (insufficient grounding)|
         |  - compose answer from   |  |  - "I could not find a       |
         |    grounded passages     |  |    sanctioned source for X." |
         |  - structured output     |  |  - escalation path            |
         +------------+-------------+  +--------------+----------------+
                      |                               |
                      v                               |
         +--------------------------+                 |
         |  CITE                    |                 |
         |  - attach source links   |                 |
         |    + anchors per claim   |                 |
         |  - attach confidence     |                 |
         +------------+-------------+                 |
                      |                               |
                      v                               v
         +---------------------------------------------------+
         |  RETURN                                           |
         |  - render answer card in ticket-tool side panel   |
         |  - log query, retrieved doc IDs, final answer     |
         |  - capture rep thumbs-up / thumbs-down            |
         +---------------------------------------------------+
```

Notes on the graph:

- **Retrieve** is a single step, not a loop. Multi-hop / iterative retrieval is a later-module concern.
- **Augment** owns dedupe, ranking, and token-budget enforcement. If this step ends with "not enough grounding," the workflow routes to the refuse branch — it does **not** fall through to free generation.
- **Refuse** is a first-class terminal state, not an error. The output shape for a refuse is specified in section 5.
- **Return** is where observability lives: every call logs the query, retrieved doc IDs, final answer, and rep feedback. This is what powers the eval loop later.

### 5. What counts as an answer — output spec

Every non-refuse answer returned to the rep must conform to this shape. This is a **commitment**, not a suggestion — the generation step's structured output is validated against it.

```yaml
answer:
  body: |
    <2–6 sentence answer, no marketing tone, no hedging beyond
    what the sources support, written for a Tier-1 rep>
  claims:
    - text: "Max concurrent sessions per workspace is <N>."
      citation:
        source_title: "Workspace limits reference"
        source_url: "https://docs.example.com/limits#workspace"
        source_id: "kb-limits-ws-001"
        last_updated: "YYYY-MM-DD"
    - text: "This limit changed in release X.Y."
      citation:
        source_title: "Release notes X.Y"
        source_url: "https://docs.example.com/release-notes/x-y#limits"
        source_id: "rn-x-y-003"
        last_updated: "YYYY-MM-DD"
  confidence: high | medium | low
  escalation_hint: null | "Escalate to Tier-2 if customer is on legacy tier."
```

And for a refuse:

```yaml
refuse:
  reason: out_of_scope | insufficient_grounding | stale_source
  message: |
    <one sentence the rep can paste or paraphrase to the customer>
  suggested_next_step: |
    <e.g., "Open a Tier-2 ticket with tag `config-limits`.">
  consulted_sources:
    - "kb-limits-ws-001"
    - "rn-x-y-003"
```

Hard rules on the output:

- **No uncited claims.** If a sentence in `body` is not supported by at least one entry in `claims`, the generation step must regenerate or refuse.
- **No external URLs beyond the source inventory.** Links must resolve to a source in section 3.
- **Confidence is derived, not freeform.** It is set from retrieval score + number of corroborating sources, per rules to be defined in the citation exercise (ex05).
- **Refuse is cheap and acceptable.** A refuse with a useful escalation hint is a successful outcome, not a failure.

### 6. Success metrics

Outcome metrics are what the business cares about. Leading indicators are what the specialist can watch day-to-day. Offline eval approximations are what we can measure before launch.

| Outcome metric | Leading indicator | Offline eval approximation | Owner of the number |
|---|---|---|---|
| Median time from question to cited answer in a ticket | p50 end-to-end workflow latency | Retrieval + generation latency on the dev eval set | AI Workflow Specialist |
| Rep-rated answer usefulness (thumbs-up rate) | Thumbs-down rate per 100 queries | Rubric-scored answers on a held-out question set | AI Workflow Specialist + Support Enablement |
| Citation coverage (share of claims with a resolvable citation) | Share of generated answers passing the "no uncited claims" check | Automated check on the eval set | AI Workflow Specialist |
| Refuse appropriateness (refuses that were correct refuses) | Refuses per 100 queries | Labeled refuse / should-refuse set | Support Enablement |
| Stale-source rate (answers citing a source past its freshness SLA) | Age distribution of cited sources | Timestamp check on the eval set | Docs team + Release management (for their sources) |
| Deflection of Tier-2 escalations for config-limits questions | Weekly escalation count for the target ticket tag | n/a (business outcome, measured post-launch) | Support leadership |

Non-metrics for v1 (explicitly not tracked, to avoid gaming the design):

- Raw generation tokens or raw retrieval recall numbers. These are diagnostics, not outcomes.
- Model-specific scores. The workflow is model-swappable within the approved list.

### 7. Deferral list — what this sketch does NOT answer

This sketch stops at the shape. Everything below is deferred to a later exercise in this module. Each row names the deferred decision and the exercise where it lands.

| # | Deliberately deferred decision | Deferred to |
|---|---|---|
| 1 | Which vector store / retrieval backend to use (and the build-vs-buy call) | **ex02 — Vector Store Selection** |
| 2 | How each source in section 3 is actually ingested (connector choice, auth, incremental sync) | **ex03 — Ingestion Connector Wiring** |
| 3 | Chunking strategy, embedding model choice, top-k, metadata schema | **ex04 — Chunking, Embedding, Top-k, Metadata** |
| 4 | The mechanical rules for "no uncited claims," confidence derivation, and the refuse template | **ex05 — Citation and No-Answer Fallback** |
| 5 | Prompt-injection and PII-exfiltration guardrails on the retrieve / generate steps | Deferred to the guardrails module (separate from mod-106); flagged here as a known gap |
| 6 | Access-control model for the internal sources (who can see which KB articles) | Deferred to the governance / access-control module; v1 scope assumes all reps have access to all sanctioned sources in the inventory |

Why defer: the shape sketch is only useful if it does not pre-commit to tooling. Every deferral above is a decision that changes based on volume, data class, and vendor availability — which the next four exercises evaluate in order.

### 8. One-page summary (for the review meeting)

```
JOB:        Tier-1 Support Reps get cited answers to product-config / limits
            questions, grounded in docs, release notes, and the internal KB.

USERS:      Primary = Tier-1 Support Rep in the ticket tool.
            Secondary = Tier-2 reviewer (read-only).

SOURCES:    (5) public docs, public release notes, internal KB (sanctioned),
            config-limits reference, known-issues bulletin.
            Owners + freshness SLAs committed.

SHAPE:      trigger -> intake -> retrieve -> augment -> generate -> cite -> return
                                        \-> refuse (out-of-scope / no grounding)

ANSWER:     short body + per-claim citations (title, URL+anchor, source_id,
            last_updated) + confidence + optional escalation hint.
            Refuse is first-class, with reason + next step.

METRICS:    time-to-cited-answer, thumbs-up rate, citation coverage,
            refuse appropriateness, stale-source rate, Tier-2 deflection.

DEFERRED:   vector store (ex02), ingestion (ex03), chunking/embedding (ex04),
            citation+refuse rules (ex05), guardrails (separate module),
            access control (separate module).
```

## Validation steps

Run these checks against your own sketch. Each is a yes/no.

1. **One-liner is one sentence** and names the user role, the question class, and the source domain. Yes / No.
2. **As-is / to-be table has a measurable baseline row.** At minimum: time-to-cited-answer, confidence rating, or escalation rate. Yes / No.
3. **Source inventory has at least one row per data class** you intend to support in v1, and every row has a named owner (a real team, not "TBD"). Yes / No.
4. **Every source lists a freshness SLA and a refresh mechanism.** No row is missing either column. Yes / No.
5. **Step graph contains all seven canonical nodes** (trigger, intake, retrieve, augment, generate, cite, return) and **at least one refuse branch.** Yes / No.
6. **Refuse branch is reachable from at least two upstream steps** (typically intake and augment). Yes / No.
7. **The output spec names every field** a downstream consumer must handle: body, claims (with citation sub-fields), confidence, optional escalation hint, and the refuse variant. Yes / No.
8. **No claim field in the answer spec is optional.** If the generator cannot produce a citation for a sentence, the workflow refuses. Yes / No.
9. **Success metrics table has four columns filled for every row**: outcome, leading indicator, offline approximation, owner. Yes / No.
10. **Deferral list names 4–6 items** and points each to a later exercise or a named module. Yes / No.
11. **A reviewer who has not seen the workflow** can read the one-page summary (section 8) and redraw the step graph on a whiteboard. Yes / No.
12. **No vendor, no SDK, no vector store, no embedding model is named** anywhere in the sketch. Yes / No.

If any of 1–10 or 12 is No, revise before moving to ex02. Item 11 is a review-time check.

## Rubric / review checklist

| # | Criterion | Pass bar |
|---|---|---|
| 1 | Job-to-be-done is specific and user-anchored | One sentence, names user role, question class, and source domain. Fails if "AI for support" or similar. |
| 2 | As-is / to-be contrast is measurable | At least one row is a measurable baseline, not a vibe. |
| 3 | Source inventory is bounded and classified | 3–7 sources, each with data class, owner, freshness, refresh mechanism. Fails on any "TBD" in owner or freshness. |
| 4 | Step graph is complete and committed | All seven nodes present; refuse branch reachable; no agent loops or multi-hop retrieval in v1. |
| 5 | Refuse is a first-class outcome | Refuse has its own output shape with reason and next step. Fails if refuse is an exception or a 500. |
| 6 | Answer shape forbids uncited claims | The spec says, in plain language, that unsupported sentences trigger regeneration or refuse. |
| 7 | Success metrics are owned | Every metric row names a human or team as owner. Fails on unowned metrics. |
| 8 | Deferral list is accurate and routed | 4–6 items, each pointing to a named later exercise or a named adjacent module. |
| 9 | No premature tooling | No vector store, embedding model, or SDK is chosen in this sketch. |
| 10 | Fits on one page | The one-page summary (section 8) stands on its own and is enough for a 15-minute review meeting. |

## Common mistakes

- **Writing a product pitch instead of a job-to-be-done.** "An AI assistant that revolutionizes support" is not a JTBD. Fix: rewrite as "When <user> is doing <task>, they want <outcome> so they can <reason>."
- **Listing sources without owners or freshness SLAs.** An un-owned source is a source nobody will fix when it breaks. Fix: refuse to add a source until a named team has signed up for its freshness SLA.
- **Letting the step graph fall through to generation when retrieval is weak.** This is how hallucinations get shipped. Fix: route to the refuse branch when the augment step reports insufficient grounding, and specify the threshold before you build.
- **Treating refuse as an error path.** If refuse is a 500 or a toast, reps will stop trusting the assistant. Fix: refuse returns the same structured shape as a success, with a reason and a concrete next step.
- **Picking a vector store or embedding model in the sketch.** This collapses four later exercises into guesswork. Fix: leave tooling open; commit only to the shape and the contracts between steps.
- **Mixing data classes without an access-control plan.** Dropping confidential tickets or design docs into the v1 corpus turns the sketch into a governance problem. Fix: restrict v1 to sanctioned public + internal sources; defer confidential sources until the access-control model exists.
- **Omitting the baseline measurement.** Without a measured as-is, the success metrics have nothing to compare against and the ROI story is a story. Fix: do the 10-ticket time study before cutover and freeze the numbers.
- **Writing success metrics only the specialist can see.** If the only owner is the specialist, the business will not defend the workflow in a budget review. Fix: at least one outcome metric must be owned by the sponsoring business team (e.g., support leadership).

## References

- NIST AI Risk Management Framework (AI RMF 1.0): <https://www.nist.gov/itl/ai-risk-management-framework>
- OWASP Top 10 for LLM Applications: <https://owasp.org/www-project-top-10-for-large-language-model-applications/>
- OWASP Machine Learning Security Top 10: <https://owasp.org/www-project-machine-learning-security-top-10/>
- MITRE ATLAS (adversary tactics and techniques for AI systems): <https://atlas.mitre.org/>
