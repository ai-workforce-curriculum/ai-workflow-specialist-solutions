# Exercise 01 — Trace Instrumentation on LangSmith or Langfuse (Solution)

> Reference solution: a runnable Python workflow (`retrieve → rerank → generate → verify`) wired up with distributed tracing so each step is a named span carrying model, token, cost, retrieval-id, and workflow-version attributes. The deliverable is one file that works with **LangSmith** and one that works with **Langfuse**, so the specialist can pick a stack without rewriting the step code.

## Solution overview

The specialist's job is not "turn tracing on." It is to make every production run answerable from the trace UI without crawling logs: *which workflow version, which step, which model, how many tokens, how much, did it fail, who ran it*. This solution produces two short, drop-in instrumented versions of the same 4-step workflow — one using the LangSmith SDK, one using the Langfuse SDK — both aligned with the OpenTelemetry **GenAI semantic conventions** on span attribute names. All external calls are stubbed so the code is runnable top-to-bottom without a live LLM key.

## Implementation

The five subsections below are the full implementation: (1) the attribute contract every span must carry; (2) the shared, instrumentation-free workflow skeleton; (3) the LangSmith instrumentation that wraps it; (4) the Langfuse instrumentation that wraps it; (5) PII and sampling defaults. Pick one SDK and implement it, then layer the second only if the stack you ship on is still open.

## 1. What every span must carry (the attribute contract)

Every LLM span SHOULD carry these attributes. Keep names aligned with the OpenTelemetry GenAI semantic conventions where the vendor supports them, otherwise use the vendor-native field.

| Field | OTel GenAI attr | LangSmith metadata key | Langfuse field | Required? |
|---|---|---|---|---|
| Model provider | `gen_ai.system` | `metadata.provider` | `model` (provider prefix) | MUST |
| Model name | `gen_ai.request.model` | `metadata.model` | `model` | MUST |
| Input tokens | `gen_ai.usage.input_tokens` | `metadata.input_tokens` | `usage.input` | MUST |
| Output tokens | `gen_ai.usage.output_tokens` | `metadata.output_tokens` | `usage.output` | MUST |
| Cost (USD) | — (not standardised) | `metadata.cost_usd` | `cost_details.total` | MUST |
| Workflow version | — | `tags: ["wf_v=<x>"]` + `metadata.workflow_version` | `tags`, `metadata.workflow_version` | MUST |
| Retrieval doc ids | — | `metadata.retrieval_doc_ids` | `metadata.retrieval_doc_ids` | SHOULD |
| Session / user id (hashed) | `gen_ai.conversation.id` | `metadata.session_id` | `session_id`, `user_id` | SHOULD |
| Error status | span status + event | `error: true`, `metadata.error` | `level=ERROR`, `status_message` | MUST on error |

**OTel GenAI ingest coverage (verified Dec 2025):** Langfuse's OTel ingest parses the `gen_ai.usage.input_tokens` / `gen_ai.usage.output_tokens` / `gen_ai.request.model` / `gen_ai.system` attributes natively and maps them to its usage and model fields. LangSmith's direct Python SDK uses its own field names (shown in the LangSmith column above) and performs the mapping at export when runs are shipped over OTLP. For queries authored *inside* each product's UI, use the vendor-native key in that column; for cross-stack portability, emit the OTel GenAI attribute names on the span and let each backend map on ingest. Re-verify against the current LangSmith and Langfuse docs when you pin a new SDK minor version — mappings have shifted at least once per minor release in 2025.

## 2. The shared workflow (4 steps, instrumentation-free skeleton)

Below is the plain workflow. Sections 3 and 4 add LangSmith and Langfuse instrumentation on top of it.

```python
# workflow_core.py — no tracing yet
from dataclasses import dataclass, field
from typing import Any

@dataclass
class RunInput:
    question: str
    session_id: str          # already hashed by the caller
    workflow_version: str    # e.g. "v2025-12-10"

@dataclass
class RunOutput:
    answer: str
    verdict: str             # "ok" | "needs_review" | "failed"
    docs_used: list[str] = field(default_factory=list)

# --- Stubbed step implementations (replace in production) ---------------------
def retrieve(question: str) -> list[dict[str, Any]]:
    return [
        {"id": "doc_1", "text": "snippet A"},
        {"id": "doc_2", "text": "snippet B"},
        {"id": "doc_3", "text": "snippet C"},
    ]

def rerank(docs: list[dict[str, Any]], question: str) -> list[dict[str, Any]]:
    return docs[:2]  # top-2

def generate(question: str, docs: list[dict[str, Any]]) -> dict[str, Any]:
    # Stub: pretend we called an LLM and got back usage data
    return {
        "text": f"[draft answer to: {question}]",
        "model": "claude-haiku-4-5-20251001",
        "provider": "anthropic",
        "input_tokens": 850,
        "output_tokens": 120,
        "cost_usd": 0.0024,  # computed from a price table at call time
    }

def verify(answer: str, docs: list[dict[str, Any]]) -> str:
    return "ok" if answer and docs else "needs_review"
```

## 3. LangSmith instrumentation (hosted)

Install and env setup:

```bash
pip install -U "langsmith>=0.1.80"
export LANGSMITH_TRACING=true
export LANGSMITH_API_KEY=ls__...
export LANGSMITH_PROJECT=wf-support-copilot
```

```python
# workflow_langsmith.py
import os
from langsmith import traceable
from langsmith.run_trees import RunTree  # for root run control

from workflow_core import RunInput, RunOutput, retrieve, rerank, generate, verify

PROJECT = os.environ["LANGSMITH_PROJECT"]

@traceable(run_type="retriever", name="retrieve")
def step_retrieve(question: str, workflow_version: str):
    docs = retrieve(question)
    return {"docs": docs, "doc_ids": [d["id"] for d in docs]}

@traceable(run_type="chain", name="rerank")
def step_rerank(docs: list, question: str):
    kept = rerank(docs, question)
    return {"docs": kept, "doc_ids": [d["id"] for d in kept]}

@traceable(run_type="llm", name="generate")
def step_generate(question: str, docs: list, workflow_version: str):
    out = generate(question, docs)
    # Attach GenAI-shaped metadata so the trace UI can show cost + tokens.
    from langsmith import get_current_run_tree
    rt = get_current_run_tree()
    if rt is not None:
        rt.extra = rt.extra or {}
        rt.extra["metadata"] = {
            **(rt.extra.get("metadata") or {}),
            "provider": out["provider"],
            "model": out["model"],
            "input_tokens": out["input_tokens"],
            "output_tokens": out["output_tokens"],
            "cost_usd": out["cost_usd"],
            "workflow_version": workflow_version,
            "retrieval_doc_ids": [d["id"] for d in docs],
        }
    return out

@traceable(run_type="chain", name="verify")
def step_verify(answer: str, docs: list):
    return {"verdict": verify(answer, docs)}

@traceable(run_type="chain", name="support_copilot_run",
           tags=["entrypoint"])
def run(run_input: RunInput) -> RunOutput:
    # Tag root run with the workflow version — makes UI filtering cheap.
    from langsmith import get_current_run_tree
    rt = get_current_run_tree()
    if rt is not None:
        rt.tags = (rt.tags or []) + [f"wf_v={run_input.workflow_version}"]
        rt.extra = rt.extra or {}
        rt.extra["metadata"] = {
            **(rt.extra.get("metadata") or {}),
            "session_id": run_input.session_id,
            "workflow_version": run_input.workflow_version,
        }
    try:
        r1 = step_retrieve(run_input.question, run_input.workflow_version)
        r2 = step_rerank(r1["docs"], run_input.question)
        g = step_generate(run_input.question, r2["docs"], run_input.workflow_version)
        v = step_verify(g["text"], r2["docs"])
        return RunOutput(answer=g["text"], verdict=v["verdict"], docs_used=r2["doc_ids"])
    except Exception as e:
        # LangSmith records the exception on the active run automatically,
        # but we add structured context so the trace UI surfaces the cause.
        if rt is not None:
            rt.error = str(e)
        raise

if __name__ == "__main__":
    out = run(RunInput(
        question="How do I reset my seat?",
        session_id="hash_abc123",
        workflow_version="v2025-12-10",
    ))
    print(out)
```

**UI filter recipes (LangSmith):**

- Compare v1 vs v2: filter on tag `wf_v=v2025-12-10` vs `wf_v=v2025-12-03`.
- Find regressions by step: filter root runs, group by `extra.metadata.workflow_version`, sort by error rate.

## 4. Langfuse instrumentation (hosted or self-hosted OSS)

Install and env setup:

```bash
pip install -U "langfuse>=2.50"
export LANGFUSE_PUBLIC_KEY=pk-lf-...
export LANGFUSE_SECRET_KEY=sk-lf-...
export LANGFUSE_HOST=https://cloud.langfuse.com   # or your self-hosted URL
```

```python
# workflow_langfuse.py
from langfuse import Langfuse
from langfuse.decorators import observe, langfuse_context

from workflow_core import RunInput, RunOutput, retrieve, rerank, generate, verify

lf = Langfuse()   # uses env vars

@observe(name="retrieve", as_type="retriever")
def step_retrieve(question: str) -> dict:
    docs = retrieve(question)
    langfuse_context.update_current_observation(
        metadata={"retrieval_doc_ids": [d["id"] for d in docs]},
    )
    return {"docs": docs}

@observe(name="rerank")
def step_rerank(docs: list, question: str) -> dict:
    kept = rerank(docs, question)
    langfuse_context.update_current_observation(
        metadata={"retrieval_doc_ids": [d["id"] for d in kept]},
    )
    return {"docs": kept}

@observe(name="generate", as_type="generation")
def step_generate(question: str, docs: list) -> dict:
    out = generate(question, docs)
    langfuse_context.update_current_observation(
        model=out["model"],
        input=question,
        output=out["text"],
        usage_details={
            "input": out["input_tokens"],
            "output": out["output_tokens"],
        },
        cost_details={"total": out["cost_usd"]},
        metadata={"provider": out["provider"]},
    )
    return out

@observe(name="verify")
def step_verify(answer: str, docs: list) -> dict:
    return {"verdict": verify(answer, docs)}

@observe(name="support_copilot_run")
def run(run_input: RunInput) -> RunOutput:
    langfuse_context.update_current_trace(
        name="support_copilot_run",
        user_id=run_input.session_id,          # already hashed
        session_id=run_input.session_id,
        tags=[f"wf_v={run_input.workflow_version}"],
        metadata={"workflow_version": run_input.workflow_version},
    )
    try:
        r1 = step_retrieve(run_input.question)
        r2 = step_rerank(r1["docs"], run_input.question)
        g = step_generate(run_input.question, r2["docs"])
        v = step_verify(g["text"], r2["docs"])
        return RunOutput(
            answer=g["text"],
            verdict=v["verdict"],
            docs_used=[d["id"] for d in r2["docs"]],
        )
    except Exception as e:
        langfuse_context.update_current_observation(level="ERROR", status_message=str(e))
        raise

if __name__ == "__main__":
    out = run(RunInput(
        question="How do I reset my seat?",
        session_id="hash_abc123",
        workflow_version="v2025-12-10",
    ))
    lf.flush()
    print(out)
```

**UI filter recipes (Langfuse):**

- Compare v1 vs v2: filter traces by tag `wf_v=v2025-12-10`. Group traces by `metadata.workflow_version` in the dashboard.
- Cost slice: traces list → group by model, sort by `total_cost` desc.

## 5. PII and sampling defaults

- **Never put raw user IDs** in `user_id` or metadata. Hash in the caller (SHA-256 of a stable identifier + per-env salt), and record the hash. Both SDKs accept this transparently.
- **Redact sensitive prompts** before they land on a span. The safest pattern is a thin wrapper that scrubs known PII fields (emails, phone, account numbers) from `input` / `output` on the generation span before it's exported. Wire the redactor at the boundary where the trace leaves the process.
- **Sampling:** head-based sampling is fine for high-volume workflows — e.g. 10% for successful runs, 100% for errored or `needs_review` runs. In LangSmith use `@traceable(..., process_inputs=...)` + a sampler wrapper; in Langfuse set `sample_rate` on the client or filter in the collector. Keep 100% for the first two weeks after any prompt or model change.
- **Retention:** confirm the retention tier against the tenant data class. Default to 30 days for prod traces unless you have a reason to keep longer; longer retention is a data-governance decision, not an observability one.

## Validation steps

You are done when all of the following are true for the workflow you instrumented:

1. **Shape check.** Opening a single trace in the UI shows a tree with root `support_copilot_run` and children `retrieve → rerank → generate → verify`. No "chain-1" or anonymous nodes.
2. **Attribute check.** The `generate` span carries `model`, `provider`, input/output token counts, and `cost_usd`. Hover tooltip or detail panel shows all four without you opening raw JSON.
3. **Version filter.** Filtering by tag `wf_v=v2025-12-10` returns only the expected runs. Changing the version string and re-running produces a second bucket cleanly.
4. **Error visibility.** Forcing a step to raise produces a red span with the exception message attached, and the root run is marked failed.
5. **PII check.** No raw email, phone, or unhashed user id appears in any span field. Grep a sample trace JSON for known PII patterns.
6. **Comparison query.** You can answer "what is the p95 latency and median cost per run for `wf_v=v2025-12-10` vs `wf_v=v2025-12-03`?" from the UI in under a minute.
7. **Sampling check.** At the configured sample rate, every errored run still lands in the backend (sampler must not drop errors).

## Rubric or review checklist

| # | Item | Level |
|---|---|---|
| 1 | Every step is a named span (`retrieve`, `rerank`, `generate`, `verify`) | MUST |
| 2 | `generate` span carries model, provider, input tokens, output tokens, cost_usd | MUST |
| 3 | Root run tagged with workflow_version AND version in span metadata | MUST |
| 4 | Errors are captured (exception message + span status / level) | MUST |
| 5 | Session / user id is hashed at the caller, never raw | MUST |
| 6 | Retrieval doc ids attached to the retrieval/rerank span | SHOULD |
| 7 | OTel GenAI attribute names used where the vendor supports them | SHOULD |
| 8 | Sampler keeps 100% of errored and `needs_review` runs | MUST |
| 9 | Retention tier matches the tenant data class (documented) | MUST |
| 10 | Trace export does not block the critical path (async flush) | SHOULD |

## Common mistakes

- **Instrumenting only the LLM call.** If `retrieve` and `verify` are not spans, you cannot localise regressions — the trace just says "it was slower today" with no finger to point.
- **Dumping raw prompts and responses onto spans.** Spans are data at rest in a third-party system. Redact PII at the boundary, not later.
- **Using unique run names per request** (`generate_for_user_123`). Names are dimensions — if they're unique, nothing aggregates. Put identifiers in `metadata` / `user_id`, not in the span name.
- **Forgetting to tag the workflow version.** Without a version tag, every prompt change contaminates historical baselines and `wf_v=v2` vs `wf_v=v1` A/B comparisons become impossible.
- **Logging cost from a global price constant in SQL.** Cost per model drifts; pricing tables belong next to the code that computes `cost_usd` before it lands on the span. See exercise 03.
- **Treating OTel GenAI as complete.** The spec does not yet standardise cost, retrieval attributes, or guardrail-outcome fields. Use vendor-native keys for those, OTel keys where coverage exists, and flag gaps with a tracked research-followup note tied to the SDK version you pin.
- **Sampling errors.** Head-based sampling that drops errored runs defeats the purpose. Always 100% keep failures and human-review cases.
- **Flushing on process exit only.** A crashed step means traces for that run never leave the host. Prefer async flush + a short periodic flush (every 1–2s).

## References

- OpenTelemetry — *Semantic conventions for Generative AI*: <https://opentelemetry.io/docs/specs/semconv/gen-ai/>
- LangSmith docs — *Trace with the LangSmith SDK*: <https://docs.smith.langchain.com/observability/how_to_guides/trace_with_langsmith>
- LangSmith docs — *Add metadata and tags to traces*: <https://docs.smith.langchain.com/observability/how_to_guides/add_metadata_tags>
- Langfuse docs — *Python decorators (`@observe`)*: <https://langfuse.com/docs/sdk/python/decorators>
- Langfuse docs — *OpenTelemetry compatibility*: <https://langfuse.com/docs/opentelemetry/get-started>
- NIST — *AI Risk Management Framework (AI RMF 1.0)*, MEASURE function: <https://www.nist.gov/itl/ai-risk-management-framework>
- OWASP — *Machine Learning Security Top 10*: <https://owasp.org/www-project-machine-learning-security-top-10/>
- MITRE — *ATLAS (Adversarial Threat Landscape for AI Systems)*: <https://atlas.mitre.org/>
