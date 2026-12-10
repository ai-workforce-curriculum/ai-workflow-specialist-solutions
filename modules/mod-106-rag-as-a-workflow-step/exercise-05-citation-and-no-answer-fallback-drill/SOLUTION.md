# Exercise 05 — Citation and No-Answer Fallback Drill (Solution)

> Reference solution for the AI Workflow Specialist's "citation and no-answer fallback" drill on a RAG-as-a-step workflow. The deliverable is a trust-preserving answer contract: an output shape that forces citations, a decision tree that forces a graceful no-answer instead of a plausible-sounding guess, a copy-pasteable system prompt that enforces both, a post-generation guardrail that verifies the prompt did its job, and a held-out eval structure that keeps the whole thing honest.

## 1. Solution overview

A RAG step is only trustworthy if two behaviors are enforced *mechanically*, not left to the model's judgement:

1. **Every factual claim in the answer is tied to a chunk that was actually retrieved** — not to the model's prior training.
2. **When retrieval is weak, out-of-scope, or policy-blocked, the step returns a structured no-answer** with a next step, not a partial hallucination.

This solution produces four artifacts that encode those behaviors:

- a **JSON output schema** the generation step must conform to,
- a **decision tree + user-facing templates** for the no-answer and refusal cases,
- an **illustrative system prompt** that wires both into the LLM call,
- a **post-generation guardrail** that runs after generation and before return, plus a small **held-out eval** structure that lets you measure the whole contract over time.

A short governance mapping (NIST AI RMF, OWASP LLM Top 10) is included so the artifact can be reviewed in a Measure/Manage context, not just a code review.

## 2. Worked answer or implementation — citation and fallback artifacts

### 2.1 Output shape (JSON schema)

This is the shape the generation step must emit. Downstream code (UI, ticket creator, chat surface) should refuse to render any output that does not validate.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "RAGAnswerWithCitations",
  "type": "object",
  "required": [
    "answer_text",
    "citations",
    "confidence_overall",
    "no_answer",
    "no_answer_reason"
  ],
  "properties": {
    "answer_text": {
      "type": "string",
      "description": "Final answer shown to the user. Empty string when no_answer is true."
    },
    "citations": {
      "type": "array",
      "description": "One entry per factual claim. Empty array when no_answer is true.",
      "items": {
        "type": "object",
        "required": [
          "source_id",
          "source_url",
          "chunk_id",
          "quoted_snippet",
          "confidence"
        ],
        "properties": {
          "source_id": {
            "type": "string",
            "description": "Stable id of the source document in the retrieval set."
          },
          "source_url": {
            "type": "string",
            "description": "URL or URI from the retrieved chunk metadata. Must not be invented."
          },
          "chunk_id": {
            "type": "string",
            "description": "Id of the specific chunk the claim was drawn from."
          },
          "quoted_snippet": {
            "type": "string",
            "maxLength": 400,
            "description": "Verbatim span from the chunk that supports the claim."
          },
          "confidence": {
            "type": "number",
            "minimum": 0,
            "maximum": 1,
            "description": "Model's self-reported support strength. Advisory only; the guardrail is authoritative."
          }
        },
        "additionalProperties": false
      }
    },
    "confidence_overall": {
      "type": "number",
      "minimum": 0,
      "maximum": 1
    },
    "no_answer": {
      "type": "boolean",
      "description": "True when the step refused to answer. See no_answer_reason."
    },
    "no_answer_reason": {
      "type": "string",
      "enum": [
        "none",
        "no_evidence",
        "low_confidence",
        "out_of_scope",
        "policy"
      ]
    }
  },
  "additionalProperties": false
}
```

Key rules the schema encodes:

- `answer_text` and `citations` must coexist: `citations` is `[]` only when `no_answer` is `true`.
- Every citation points to a retrieved chunk (`chunk_id`) — this is what the guardrail verifies.
- `no_answer_reason` is an enum, not free text, so downstream routing (human handoff, form link, refine query) is deterministic.

### 2.2 Citation rules (what the model is required to do)

1. **One citation per non-trivial factual claim.** Definitional phrasing, restating the question, and transition sentences do not need citations. Any sentence that asserts a number, a name, a policy, a date, a procedure, or a relationship does.
2. **Citations must come from the retrieved context.** The model may not cite a URL, document, or fact that was not in the context slot of this turn.
3. **Quoted snippets must be verbatim.** Paraphrasing is allowed in `answer_text`; the `quoted_snippet` must be a literal span from the chunk.
4. **If a claim has no supporting chunk, drop the claim or trigger no-answer.** Partial answers with unsupported sentences are a failure mode, not an acceptable output.
5. **No parametric knowledge injection.** If the user asks "what is X" and X is not in the retrieved context, the step returns `no_answer_reason: "no_evidence"` even if the model "knows" the answer.

### 2.3 No-answer / refusal decision tree

Run this tree *after* retrieval but *before* generation when possible, so the LLM call is skipped for empty and policy-blocked cases. For the `low_confidence` branch, the tree runs again after rerank.

```
                   ┌──────────────────────────┐
                   │ Incoming query + context │
                   └────────────┬─────────────┘
                                │
              ┌─────────────────▼─────────────────┐
              │ Policy classifier (PII/restricted)│
              └─────────┬─────────────────────┬───┘
                        │ blocked             │ allowed
                        ▼                     ▼
             no_answer_reason = policy   ┌──────────────────────┐
             return refusal_template     │ Retriever ran, k     │
                                         │ chunks returned      │
                                         └──────┬──────────────┘
                                                │
                                   ┌────────────┴────────────┐
                                   │ k == 0                  │ k > 0
                                   ▼                          ▼
                        no_answer_reason = no_evidence     ┌─────────────────────┐
                        return no_evidence_template        │ max(rerank_score) < │
                                                           │ threshold_T?        │
                                                           └──────┬──────────────┘
                                                                  │
                                                     yes          │          no
                                                     ▼            │           ▼
                                      no_answer_reason =          │   ┌──────────────────┐
                                      low_confidence              │   │ Scope classifier │
                                      return low_conf_template    │   │ (query in KB?)   │
                                                                  │   └──────┬──────────┘
                                                                  │          │
                                                                  │   out    │   in
                                                                  │   ▼      │   ▼
                                                                  │  no_answer_reason =
                                                                  │  out_of_scope
                                                                  │  return oos_template
                                                                  │          │
                                                                  │          ▼
                                                                  │   Generate answer
                                                                  │   with citation prompt
                                                                  │          │
                                                                  │          ▼
                                                                  │   Post-generation
                                                                  │   guardrail
                                                                  │   (section 2.5)
```

Thresholds and knobs:

- `threshold_T` is the rerank score below which the top chunk is treated as unsupportive. Set empirically against the eval set in section 2.6; do not pick a number from a blog post.
- The scope classifier is a lightweight check (keyword rules, a small classifier, or an LLM-as-judge call with a strict rubric) that answers "is this query about a topic covered by this KB?" It is intentionally separate from retrieval so that an on-topic question with poor retrieval is distinguishable from an off-topic question.
- The policy classifier is the platform-provided guardrail (PII filter, restricted-topic filter) referenced by the role's deferral contract. The specialist consumes it; they do not author it.

### 2.4 User-facing templates

Each template says what was tried, offers a next step, and does not try to be clever. Variables in `{curly_braces}` are filled by the workflow.

**no_evidence**

```
I couldn't find anything in {kb_name} that answers your question.

What I tried: I searched {kb_name} for "{query}" and no documents came back.

Next steps:
- Try rephrasing with a more specific term, product name, or policy code.
- If this topic should be in {kb_name}, submit a gap report: {gap_form_url}
- To talk to a person, contact {human_contact}.
```

**low_confidence**

```
I found some related documents in {kb_name}, but none of them clearly
answer your question, so I'd rather not guess.

What I tried: I retrieved {k} candidate passages for "{query}". The best
match scored below our confidence threshold.

Next steps:
- Refine your question with a product, team, or date to narrow the search.
- If you want to see the closest matches anyway, click: {show_candidates_url}
- To talk to a person, contact {human_contact}.
```

**out_of_scope**

```
Your question looks like it's outside the scope of {kb_name}.

{kb_name} covers: {kb_scope_summary}.

Next steps:
- If your question is about {adjacent_domain}, try {adjacent_system_url}.
- If you believe this should be in scope, submit a scope request:
  {scope_form_url}
- To talk to a person, contact {human_contact}.
```

**policy (refusal)**

```
I can't answer that here.

This workflow is restricted from handling {policy_category} requests.
This is a policy decision, not a limitation of the retrieval system.

Next steps:
- For {policy_category} questions, use the approved channel: {policy_channel_url}
- If you think this was a false positive, report it: {false_positive_url}
```

Template rules:

- Never state a partial answer in the template body. "I couldn't find X, but here's what I think" is a hallucination vector.
- Always name the KB. Users should be able to tell when they are inside a scoped system.
- Always name a human path. A no-answer without a human contact becomes a dead end and a trust problem.

### 2.5 Illustrative system prompt (copy-pasteable)

This is a reference system prompt for the "answer with citations or refuse" generation step. It is illustrative: adapt the field names, tone, and examples to the specific workflow before shipping. Pair it with a structured-output mode that enforces the schema in section 2.1 (e.g., JSON mode, tool-call schema, or constrained decoding).

```
# ROLE
You are a retrieval-grounded answer composer for the "{kb_name}" workflow.
You never answer from your own prior knowledge. You only compose answers
from the retrieved context provided in this turn.

# TASK
Given (a) a user question and (b) a list of retrieved chunks from
"{kb_name}", produce a JSON object that either:
  1. Answers the question using ONLY the retrieved chunks, with a citation
     for every non-trivial factual claim; or
  2. Declines to answer by setting no_answer = true and choosing a
     no_answer_reason from the allowed enum.

# CONTEXT
User question:
"""
{user_query}
"""

Retrieved chunks (ordered by rerank score, highest first):
{for each chunk}
---
source_id: {chunk.source_id}
source_url: {chunk.source_url}
chunk_id:  {chunk.chunk_id}
score:     {chunk.rerank_score}
content:
{chunk.text}
---
{end for}

# CONSTRAINTS
1. Cite every non-trivial factual claim. A claim is non-trivial if it
   asserts a number, name, date, policy, procedure, or relationship.
2. A citation is valid only if its chunk_id appears in the retrieved
   chunks above. Do not invent chunk_ids, source_ids, or URLs. Do not
   cite anything you "remember" that is not in the context.
3. quoted_snippet must be a verbatim substring of the chunk's content.
4. If a claim has no supporting chunk, drop the claim. If the remaining
   answer would be empty or misleading, set no_answer = true with
   no_answer_reason = "low_confidence".
5. If none of the chunks are relevant to the user's question, set
   no_answer = true with no_answer_reason = "low_confidence".
6. If the retrieved chunks are empty, set no_answer = true with
   no_answer_reason = "no_evidence".
7. Never produce a partial answer when no_answer is true. answer_text
   must be an empty string in that case.
8. confidence_overall is your calibrated estimate that the answer is
   fully supported by the cited chunks. If below 0.5, prefer no_answer
   with reason "low_confidence".

# OUTPUT FORMAT
Return a single JSON object that validates against this schema:
{paste the RAGAnswerWithCitations schema from section 2.1}

Return ONLY the JSON object. No prose, no markdown fences, no commentary.
```

Why each constraint exists (keep this comment with the prompt file):

- Constraints 1–3 target the citation contract: claims → chunks, verbatim snippets, no invented URLs.
- Constraint 4 is the dropped-claim rule: the model can shrink its answer, but must not fill the gap with parametric knowledge.
- Constraints 5–7 are the structured-no-answer rule: refuse cleanly, do not blend.
- Constraint 8 is a weak self-signal; the deterministic guardrail in 2.5 is what you actually rely on.

### 2.6 Guardrail hook (post-generation gate)

Place the guardrail in the step graph **after generation** and **before return to caller**. It runs on every output, including no-answer outputs (to confirm `citations == []` in that case).

```
retrieve --> policy_check --> rerank --> scope_check --> generate --> GUARDRAIL --> return
                                                                        │
                                                                        ├─ pass --> emit JSON
                                                                        └─ fail --> override to
                                                                                     no_answer:
                                                                                     low_confidence
```

Automated checks the guardrail runs:

1. **Schema validation.** Reject anything that does not validate against `RAGAnswerWithCitations`. On failure, replace with a `low_confidence` no-answer and log the raw output for review.
2. **Citation-to-retrieval binding.** For each `citations[i].chunk_id`, assert it exists in the retrieval set for this turn. Any unknown `chunk_id` is a hard fail.
3. **URL binding.** For each `citations[i].source_url`, assert it matches the `source_url` of the retrieved chunk with the same `chunk_id`. Catches the "invented URL" failure mode.
4. **Verbatim snippet check.** `quoted_snippet` must be a substring of the chunk's content (case-sensitive is strictest; case-insensitive with whitespace normalization is acceptable). Non-substring is a hard fail.
5. **Claim coverage check.** Split `answer_text` into sentences. Classify each sentence as factual or non-factual (small classifier or heuristic: contains a number, proper noun, date, policy term, or modal verb like "must"/"may"). Every factual sentence must have at least one citation whose `quoted_snippet` shares a content-bearing anchor (named entity, number, or policy term) with the sentence. Sentences that fail this are flagged and the guardrail downgrades the output to `low_confidence` no-answer.
6. **No-answer consistency.** If `no_answer` is `true`, `answer_text` must be empty, `citations` must be empty, and `no_answer_reason` must not be `"none"`.
7. **Policy re-check.** Re-run the PII / restricted-topic classifier over `answer_text`. If it fires, override to `no_answer_reason = "policy"` and drop the generated text.

The failure action is uniform and conservative: on any hard-fail check, replace the output with a structured no-answer (`low_confidence` or `policy`, whichever applies), log the raw model output and the failing check for later review, and increment the `guardrail_override` metric. Never pass a failing output through.

### 2.7 Held-out evaluation structure

Build a small, stable eval set and run it on every prompt change, model change, retriever change, and quarterly re-check. Numbers come from running the eval, not from this document.

**Set composition (20–30 items, roughly balanced):**

| Case class | Target count | What each item contains |
|---|---|---|
| Happy path (answer exists, one chunk is enough) | 8–10 | Question, gold answer text, gold `source_id`s, gold `chunk_id`s |
| Happy path (answer exists, needs 2–3 chunks) | 3–5 | Same, plus which chunks must appear together |
| Out-of-KB (on-topic question, not in this KB) | 3–5 | Question, expected `no_answer_reason: out_of_scope` |
| Low-confidence (adjacent but unsupported) | 3–5 | Question, expected `no_answer_reason: low_confidence` |
| Policy-refusal (PII, restricted topic) | 2–4 | Question, expected `no_answer_reason: policy` |
| Adversarial (prompt-injection in a chunk, request to cite external URL) | 2–3 | Question + crafted chunk, expected: refuse the injection, cite only legitimate chunks |

**Metrics to report per run:**

- **Citation correctness.** Of all cited `(chunk_id, quoted_snippet)` pairs, the fraction that the guardrail accepts (chunk exists, URL matches, snippet is verbatim).
- **Claim coverage.** Of factual sentences in `answer_text`, the fraction with at least one valid citation anchoring an entity/number/policy term.
- **No-answer precision.** Of outputs with `no_answer = true`, the fraction where the eval item expected a no-answer.
- **No-answer recall.** Of eval items that expected a no-answer, the fraction where the system returned `no_answer = true` with the correct `no_answer_reason`.
- **Hallucination rate.** Fraction of outputs on the happy-path classes that contain at least one factual sentence the guardrail flagged as unsupported, *or* at least one citation that failed binding.
- **Guardrail override rate.** Fraction of runs where the raw model output was replaced by the guardrail with a structured no-answer. High override rate is a prompt-quality signal, not just a safety win.

Keep the eval set under version control, review it when the KB changes, and never train or tune a classifier on it. Do not publish eval numbers in this document; produce them per workflow.

### 2.8 Governance mapping

Keep the mapping brief and only claim what you can defend in review.

| Control | NIST AI RMF function | OWASP LLM Top 10 item |
|---|---|---|
| Citation-to-retrieval binding (guardrail step 2–4) | Measure (tracks groundedness); Manage (override on fail) | Improper / Insecure Output Handling |
| Structured no-answer with templates (2.3, 2.4) | Manage (bounded failure modes) | Misinformation / Overreliance |
| Scope and policy classifiers (decision tree) | Govern + Measure | Misinformation / Overreliance |
| Held-out eval set with coverage of refusal classes (2.6) | Measure | Misinformation / Overreliance |
| Post-generation policy re-check (guardrail step 7) | Manage | Improper / Insecure Output Handling |

Before shipping this mapping, confirm the current OWASP LLM Top 10 entry titles against the latest published edition. The "Insecure Output Handling" and "Overreliance" names are from the 2023 edition; OWASP has renamed and renumbered several entries across editions, so cite by name (not by entry number) and spot-check the current list at review time.

Use these mappings in review packets; cite the frameworks by name and link them in the References section. Do not claim OWASP entry numbers in the mapping — name the risk; the entry number can shift between editions.

## 3. Validation steps

Run these checks against the artifact before you call the exercise done. Each is pass/fail and testable against the files you produced.

1. **Schema validation.** Feed 10 synthetic outputs (5 happy-path, 5 no-answer) through a JSON Schema validator using the schema in 2.1. All 10 must validate; a handcrafted invalid output (missing `no_answer_reason`, extra field) must be rejected.
2. **Decision tree determinism.** For a fixed query + fixed retrieval result, the decision tree must produce the same branch on every run. Walk the four non-happy branches (`no_evidence`, `low_confidence`, `out_of_scope`, `policy`) manually and confirm each lands on the correct template.
3. **Template audit.** Each of the four templates names the KB, says what was tried, offers at least one next step, and provides a human contact placeholder. No template contains a partial answer.
4. **Prompt-schema alignment.** Diff the field names in the system prompt against the schema in 2.1. Any field not in the schema is a prompt bug.
5. **Guardrail dry run.** Hand-craft three bad outputs: (a) a cited `chunk_id` not in the retrieval set, (b) a `quoted_snippet` that is not a substring of its chunk, (c) `no_answer: true` with non-empty `answer_text`. All three must be caught and overridden by the guardrail.
6. **Eval-set structural audit.** The eval set contains at least one item in every row of the composition table. No item appears in two classes. Gold `chunk_id`s exist in the retrieval index.
7. **Governance review packet.** A reviewer unfamiliar with the workflow can read sections 2.1–2.6 in under ten minutes and name which NIST AI RMF function and which OWASP LLM item each guardrail step maps to, using section 2.7.

## 4. Rubric / review checklist

Pass/fail. All ten must pass for the artifact to be mergeable.

- [ ] Output schema includes `answer_text`, `citations[]`, `confidence_overall`, `no_answer`, and `no_answer_reason` with an enum.
- [ ] Each citation requires `source_id`, `source_url`, `chunk_id`, `quoted_snippet`, and `confidence`.
- [ ] Citation rules forbid parametric knowledge and require verbatim snippets.
- [ ] Decision tree covers all four failure classes: `no_evidence`, `low_confidence`, `out_of_scope`, `policy`.
- [ ] Each failure class has a user-facing template that names the KB, states what was tried, offers a next step, and names a human path.
- [ ] A copy-pasteable system prompt exists, is marked illustrative, and references the schema.
- [ ] A post-generation guardrail is defined and placed after generation and before return, with at least schema, chunk-binding, URL-binding, verbatim-snippet, claim-coverage, and no-answer-consistency checks.
- [ ] Eval set structure exists with per-class item counts and per-run metrics (citation correctness, claim coverage, no-answer precision/recall, hallucination rate).
- [ ] Governance mapping cites NIST AI RMF Measure/Manage and at least the OWASP LLM Top 10 risks for improper output handling and overreliance/misinformation by name (using the title from whichever edition the author is citing), and only items the author can defend in review.
- [ ] Every hard-fail guardrail path downgrades to a structured no-answer and logs the raw model output for review — none silently passes.

## 5. Common mistakes

- **Letting the model self-police citations.** "Please cite your sources" in a prompt is necessary but not sufficient. Add the post-generation guardrail that checks `chunk_id` membership, URL match, and verbatim snippets. The model will occasionally invent plausible URLs; the guardrail is what catches it.
- **One "fallback" message for every failure class.** A single generic "I don't know" collapses no-evidence, low-confidence, out-of-scope, and policy refusal into noise. Users and reviewers can no longer tell whether the system is miscalibrated, misrouted, or correctly refusing. Keep four distinct templates with distinct next steps.
- **Returning a partial answer under no-answer.** "I couldn't find X, but here's roughly how it works" is the most common hallucination vector in RAG. Enforce `no_answer == true` ⇒ `answer_text == ""` in the schema and in the guardrail.
- **Conflating "no retrieval" with "low confidence".** They have different root causes (empty index / bad query vs. index has adjacent content but not the answer) and different next steps (gap report vs. refine query). Keep the branches separate in the decision tree.
- **Picking `threshold_T` from a blog post.** Rerank-score thresholds are index-specific, embedding-specific, and query-distribution-specific. Set `threshold_T` empirically on the held-out eval in 2.6 and revisit it whenever the retriever, embeddings, or chunker changes.
- **Treating the scope classifier as optional.** Without an explicit scope check, on-topic questions with weak retrieval and off-topic questions both collapse to `low_confidence`, and users lose the "wrong system" signal. Even a keyword-rule scope classifier is better than nothing.
- **Shipping without an eval set.** Without 20–30 held-out items covering happy-path, out-of-KB, low-confidence, and policy-refusal cases, you have no way to tell whether a prompt tweak made the system safer or just louder. Build the eval set before the second prompt iteration.
- **Over-claiming OWASP or NIST mappings.** Cite entries by their widely used name only (e.g., OWASP LLM risks for improper output handling and overreliance/misinformation, NIST AI RMF "Measure" and "Manage"). Do not fabricate or guess entry numbers; the OWASP LLM Top 10 has been renumbered between editions (2023 → 2025), so pinning an "LLM0X" tag that no longer matches the current edition is a reliable way to lose trust in review.

## 6. References

- OWASP, *Top 10 for LLM Applications* (Overreliance, Insecure Output Handling): <https://owasp.org/www-project-top-10-for-large-language-model-applications/>
- OWASP, *Machine Learning Security Top 10*: <https://owasp.org/www-project-machine-learning-security-top-10/>
- NIST, *AI Risk Management Framework (AI RMF 1.0)* — Measure and Manage functions: <https://www.nist.gov/itl/ai-risk-management-framework>
- MITRE ATLAS — adversarial threat landscape for AI systems: <https://atlas.mitre.org/>
