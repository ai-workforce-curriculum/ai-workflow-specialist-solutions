# Exercise 07 — Vendor-Neutral Routing With Portkey or LiteLLM (Solution)

> Put a router in front of your workflow step. Model availability, pricing, and policy change weekly.
> If a step imports `openai` directly and hard-codes `gpt-4o`, every one of those changes becomes a code
> change. A vendor-neutral gateway converts those changes into config edits and preserves an
> OpenAI-compatible call shape your workflow code already speaks.

## Overview

As an AI Workflow Specialist you do not own model procurement or the approved-provider list, but you do
own the step-level call: which alias is invoked, how it falls back, how it is tagged for observability,
and how it degrades when a provider is sick. This solution shows the two mainstream options — LiteLLM
(open-source, self-host-friendly, OpenAI-compatible proxy or SDK) and Portkey (hosted gateway with a
managed dashboard) — then walks a worked LiteLLM proxy config, a worked Portkey config, the observability
contract every call must emit, and the governance overlay (APPROVED-PROVIDER LIST, fail-closed, caching
rules) that keeps routing from turning into a policy incident.

Routing is a platform affordance. Your job is to consume it correctly: aliases instead of raw model IDs,
metadata on every call, and a fallback chain that only lists approved providers.

---

## 1. Why vendor-neutral routing

Five concrete reasons the step should not talk to a provider SDK directly:

1. **Zero-downtime failover.** When a provider is degraded or rate-limiting, the router retries the next
   approved provider in the chain. The workflow step sees a slower response, not an error.
2. **Cost arbitrage within a tier.** Models of roughly equivalent capability are priced differently.
   Routing `workflow-cheap` to whichever approved small model is cheapest this quarter is a config change,
   not a code change.
3. **Policy-driven routing.** EU-residency workflows go to an EU-region provider; US workflows go
   elsewhere. Same alias, different routing rule, no `if region ==` branches in the step.
4. **One SDK surface.** The step uses the OpenAI SDK pointed at the router's `base_url`. Swapping
   `claude-sonnet-4-5` for `gpt-4o` is a config edit; the call site is unchanged.
5. **Centralized observability and cost tracking.** The router emits provider, model, tokens, latency,
   and cost in one place per workflow, so Finance and SRE do not have to reconstruct them from vendor
   dashboards.

Anti-reasons (do not use the router for these):
- Bypassing the approved-provider list by adding a "clever" fallback.
- Hiding which provider processed a tenant's data from the audit log.
- Caching across tenants to lower cost (see governance section).

---

## 2. Portkey vs LiteLLM — side-by-side

| Dimension                | Portkey                                                  | LiteLLM                                                    |
| ------------------------ | -------------------------------------------------------- | ---------------------------------------------------------- |
| Deployment model         | Hosted gateway + SDK (self-host option available)        | Open-source proxy you self-host, or Python SDK in-process  |
| Call shape               | OpenAI-compatible endpoint; Portkey SDK; headers         | OpenAI-compatible proxy endpoint; LiteLLM Python SDK       |
| Routing config           | Config object: `strategy.mode = fallback / loadbalance`  | `config.yaml` with `model_list` and `router_settings`      |
| Virtual keys / tenanting | Virtual keys per vendor, per tenant, per budget          | Virtual keys via proxy (`virtual_keys`), team budgets      |
| Observability            | Managed dashboard: cost, latency, errors per provider    | Logs, Prometheus metrics, callback hooks to your stack     |
| Guardrails / caching     | Built-in guardrails, caching, request mutation           | Caching (Redis/in-memory), callbacks, external guardrails  |
| Data path                | Traffic transits Portkey (check their data-handling)     | Traffic stays in your VPC when self-hosted                 |
| Operational overhead     | Low — managed                                            | Higher — you run and monitor the proxy                     |
| Licensing                | Commercial, with free tier                               | Open-source core (MIT) + commercial enterprise features    |

**When to pick which:**

- **Portkey** if you want a managed gateway with built-in observability, and your data-handling review
  is comfortable with traffic transiting a third-party gateway. Check Portkey's data-processing terms
  against your workflow's data class.
- **LiteLLM** if you need full self-host, OSS code you can read, and a gateway you fully control inside
  your VPC. Preferable when the workflow handles data classes that cannot leave your perimeter.

Both expose an OpenAI-compatible surface, so your step code stays nearly identical across the two. The
switching cost is the config file and the deployment, not the application.

---

## 3. Worked implementation — LiteLLM proxy

### 3.1 `config.yaml`

```yaml
# litellm_config.yaml
# Approved providers only. Alias-first naming so step code never hard-codes a vendor model.

model_list:
  # --- workflow-cheap: small, fast, cheap. Used for classification / extraction. ---
  - model_name: workflow-cheap
    litellm_params:
      model: openai/gpt-4o-mini
      api_key: os.environ/OPENAI_API_KEY
  - model_name: workflow-cheap
    litellm_params:
      model: anthropic/claude-haiku-4-5
      api_key: os.environ/ANTHROPIC_API_KEY

  # --- workflow-balanced: mid-tier reasoning. Used for the main step. ---
  - model_name: workflow-balanced
    litellm_params:
      model: azure/gpt-4o
      api_base: os.environ/AZURE_OPENAI_ENDPOINT
      api_key: os.environ/AZURE_OPENAI_API_KEY
      api_version: "2024-10-21"
  - model_name: workflow-balanced
    litellm_params:
      model: anthropic/claude-sonnet-4-5
      api_key: os.environ/ANTHROPIC_API_KEY
  - model_name: workflow-balanced
    litellm_params:
      model: openai/gpt-4o
      api_key: os.environ/OPENAI_API_KEY

router_settings:
  # Fallback chain is ordered. Router tries primary, then each fallback on retryable failure.
  fallbacks:
    - workflow-balanced:
        - azure/gpt-4o
        - anthropic/claude-sonnet-4-5
        - openai/gpt-4o
    - workflow-cheap:
        - openai/gpt-4o-mini
        - anthropic/claude-haiku-4-5
  num_retries: 2            # retry budget per provider before falling through
  timeout: 30               # seconds; router-level timeout, not provider-level
  allowed_fails: 3          # trip the circuit after N consecutive failures
  cooldown_time: 60         # seconds to park a bad provider before retrying it

litellm_settings:
  # Emit structured logs and token/cost accounting on every call.
  success_callback: ["prometheus", "langfuse"]   # swap for your stack
  failure_callback: ["prometheus", "langfuse"]
  drop_params: false                              # fail loudly if a param is unsupported
  set_verbose: false

general_settings:
  master_key: os.environ/LITELLM_MASTER_KEY       # admin key; create virtual keys off it
  database_url: os.environ/LITELLM_DATABASE_URL   # Postgres for virtual-key accounting
```

Key points:
- Every entry in `model_list` is on the APPROVED-PROVIDER LIST. If a provider is removed from the list,
  delete its row; routing cannot fall through to an unapproved provider that is not configured.
- `fallbacks` is an ordered chain, not a load-balancer. Order matters: cheapest and most-preferred first.
- `num_retries` + `cooldown_time` form a simple circuit breaker so a sick provider stops being hammered.

### 3.2 Launch the proxy

```bash
# Local dev
export OPENAI_API_KEY=...
export ANTHROPIC_API_KEY=...
export AZURE_OPENAI_API_KEY=...
export AZURE_OPENAI_ENDPOINT=https://<your-resource>.openai.azure.com
export LITELLM_MASTER_KEY=sk-litellm-master-...
export LITELLM_DATABASE_URL=postgresql://...

litellm --config litellm_config.yaml --port 4000
```

In production the proxy runs as a service (container in your VPC, behind an internal LB). The step
does not reach the public internet for model calls; it reaches the proxy.

### 3.3 Workflow step code

The step speaks OpenAI. The only change from calling OpenAI directly is `base_url` and a proxy-managed
key (not your vendor keys — those live in the proxy).

```python
# step_call_llm.py
import os
import uuid
from openai import OpenAI

client = OpenAI(
    base_url=os.environ["LITELLM_BASE_URL"],   # e.g. http://litellm.internal:4000
    api_key=os.environ["LITELLM_VIRTUAL_KEY"], # proxy-managed virtual key, scoped to this workflow
)

def run_step(prompt: str, workflow_id: str, step_id: str, tenant_id: str) -> dict:
    correlation_id = str(uuid.uuid4())

    resp = client.chat.completions.create(
        model="workflow-balanced",             # alias, not a vendor model id
        messages=[
            {"role": "system", "content": "You are a workflow step."},
            {"role": "user", "content": prompt},
        ],
        temperature=0.2,
        max_tokens=800,
        # LiteLLM forwards `metadata` and `extra_headers` to callbacks + logs.
        extra_body={
            "metadata": {
                "workflow_id": workflow_id,
                "step_id": step_id,
                "tenant_id": tenant_id,
                "cost_center": "ops-automations",
                "correlation_id": correlation_id,
            }
        },
        extra_headers={
            "x-correlation-id": correlation_id,
        },
    )

    # The proxy's response includes provider/model actually used in resp.model and usage counts.
    return {
        "correlation_id": correlation_id,
        "provider_model_used": resp.model,     # e.g. "anthropic/claude-sonnet-4-5" if primary failed
        "text": resp.choices[0].message.content,
        "usage": resp.usage.model_dump() if resp.usage else None,
    }
```

Virtual keys are issued per workflow (or per tenant) from the proxy admin API. They scope rate limits,
spend caps, and model allow-lists per key, so a runaway workflow cannot drain the whole budget.

---

## 4. Worked implementation — Portkey

### 4.1 Config object

Portkey configs are JSON/YAML stored in your Portkey account and referenced by ID (`config_id`) or
inlined as a header. The same fallback chain in Portkey:

```json
{
  "strategy": { "mode": "fallback" },
  "targets": [
    {
      "virtual_key": "vk-azure-openai-prod",
      "override_params": { "model": "gpt-4o" }
    },
    {
      "virtual_key": "vk-anthropic-prod",
      "override_params": { "model": "claude-sonnet-4-5" }
    },
    {
      "virtual_key": "vk-openai-prod",
      "override_params": { "model": "gpt-4o" }
    }
  ],
  "retry": { "attempts": 2 },
  "request_timeout": 30000
}
```

`strategy.mode` can be `fallback` (ordered chain, used here) or `loadbalance` (weighted distribution).
For a workflow step you almost always want `fallback` — load-balancing across providers makes your SLA
tracking and cost attribution noisy.

Virtual keys (`vk-*`) are Portkey's per-vendor credential handles. They isolate vendor API keys from
your app, let you set per-key budgets and rate limits, and keep per-tenant accounting clean (one
virtual key per tenant per vendor if you need strict isolation).

### 4.2 Step code using the OpenAI SDK + Portkey headers

```python
# step_call_llm_portkey.py
import os
import uuid
from openai import OpenAI

client = OpenAI(
    base_url="https://api.portkey.ai/v1",
    api_key="not-used-but-required",           # Portkey auths via headers below
    default_headers={
        "x-portkey-api-key": os.environ["PORTKEY_API_KEY"],
        "x-portkey-config": os.environ["PORTKEY_CONFIG_ID"],  # the config above
    },
)

def run_step(prompt: str, workflow_id: str, step_id: str, tenant_id: str) -> dict:
    correlation_id = str(uuid.uuid4())

    resp = client.chat.completions.create(
        model="workflow-balanced",             # resolved by Portkey config overrides
        messages=[
            {"role": "system", "content": "You are a workflow step."},
            {"role": "user", "content": prompt},
        ],
        temperature=0.2,
        max_tokens=800,
        extra_headers={
            # Portkey picks these up for its dashboard and exposes them per request.
            "x-portkey-trace-id": correlation_id,
            "x-portkey-metadata": (
                f'{{"workflow_id":"{workflow_id}",'
                f'"step_id":"{step_id}",'
                f'"tenant_id":"{tenant_id}",'
                f'"cost_center":"ops-automations"}}'
            ),
        },
    )
    return {
        "correlation_id": correlation_id,
        "text": resp.choices[0].message.content,
        "usage": resp.usage.model_dump() if resp.usage else None,
    }
```

Equivalent using the Portkey SDK (thin wrapper, same semantics):

```python
# step_call_llm_portkey_sdk.py
from portkey_ai import Portkey

pk = Portkey(
    api_key=os.environ["PORTKEY_API_KEY"],
    config=os.environ["PORTKEY_CONFIG_ID"],
)
resp = pk.chat.completions.create(
    model="workflow-balanced",
    messages=[...],
    metadata={"workflow_id": ..., "step_id": ..., "tenant_id": ..., "cost_center": ...},
    trace_id=correlation_id,
)
```

### 4.3 What the Portkey dashboard gives you

- Per-request provider used, model used, tokens in/out, latency, cost estimate.
- Per-virtual-key spend and rate-limit hit rate.
- Error and fallback rates per target in a config (so you can see when the primary is tripping).
- Filtering by the `metadata` fields you set (`workflow_id`, `tenant_id`, `cost_center`).

Equivalent surfaces in LiteLLM come from the `success_callback` / `failure_callback` sinks you wire up
(Prometheus, Langfuse, OTel, etc.). They are not inferior, they are just not managed-for-you.

---

## 5. Observability contract

Every workflow LLM call — regardless of router — must emit the following fields into your workflow
telemetry, keyed by `correlation_id`:

| Field               | Source                                | Notes                                                      |
| ------------------- | ------------------------------------- | ---------------------------------------------------------- |
| `correlation_id`    | step code                             | UUID; also propagated as `x-correlation-id` header         |
| `workflow_id`       | step code (metadata)                  | Required for per-workflow cost attribution                 |
| `step_id`           | step code (metadata)                  | Required to debug which step is expensive / slow           |
| `tenant_id`         | step code (metadata)                  | Required for per-tenant cost and data-residency audits     |
| `cost_center`       | step code (metadata)                  | Required for Finance chargeback                            |
| `alias_requested`   | step code                             | e.g. `workflow-balanced`                                   |
| `provider_used`     | router response (`resp.model`) / logs | May differ from primary if fallback fired                  |
| `model_used`        | router response                       | Exact vendor model id                                      |
| `latency_ms`        | step code wall-clock, or router logs  | Measure end-to-end from the step's perspective             |
| `prompt_tokens`     | `resp.usage.prompt_tokens`            | Provider-reported; counts differ across providers          |
| `completion_tokens` | `resp.usage.completion_tokens`        | Same caveat                                                |
| `cost_estimate`     | router (Portkey) or callback (LiteLLM)| Per-provider pricing table; estimate, not an invoice       |
| `fallback_fired`    | derived (alias_requested != primary)  | Boolean; useful SLO signal                                 |
| `retry_count`       | router logs                           | Count of provider-level retries                            |
| `outcome`           | step code                             | `ok` / `error` / `degraded`                                |

Minimal step-side log line (Python):

```python
log.info("llm_call", extra={
    "correlation_id": correlation_id,
    "workflow_id": workflow_id,
    "step_id": step_id,
    "tenant_id": tenant_id,
    "cost_center": "ops-automations",
    "alias_requested": "workflow-balanced",
    "provider_model_used": resp.model,
    "latency_ms": int((t1 - t0) * 1000),
    "prompt_tokens": resp.usage.prompt_tokens,
    "completion_tokens": resp.usage.completion_tokens,
    "outcome": "ok",
})
```

Router-side logs (Portkey dashboard rows, or LiteLLM callbacks) carry the vendor-side truth; step-side
logs carry the workflow-side truth. You need both to reconcile when a request looks slow or expensive.

---

## 6. Governance overlay

Routing is an availability and cost tool. It is not a policy escape hatch. The following constraints
are non-negotiable regardless of which router you pick:

1. **APPROVED-PROVIDER LIST is authoritative.** Only providers on the list may appear in `model_list`
   or `targets`. Routing to an unapproved fallback — even to save a workflow — is a policy violation,
   not an availability win. The list is owned by governance/platform, not by the workflow specialist.
2. **Fail closed.** If every approved provider in the chain fails, the router must return an error to
   the workflow. It must not fall through to an unapproved provider "because it was faster". Configure
   `fallbacks` to only list approved providers; do not leave an implicit default.
3. **Virtual keys per vendor per tenant (when data class demands it).** Shared vendor keys across
   tenants make per-tenant revocation and cost attribution impossible. Issue a virtual key per tenant
   (or per workflow) through the router so revocation is a key delete.
4. **Caching rules.**
   - Only cache idempotent, non-PII prompts. A step that summarizes a customer record should not be
     cached; a step that classifies a public help-center article can be.
   - Cache keys must include `tenant_id` and `workflow_id`. Caching only on `(model, prompt)` leaks
     data across tenants. This is OWASP LLM06 (Sensitive Information Disclosure) territory.
   - Set TTLs; stale answers are their own hazard.
5. **Audit log retention.** Router logs showing provider_used per correlation_id must be retained to
   satisfy "which vendor processed tenant X's data on date Y" questions. Coordinate retention with
   platform/security.
6. **Supply-chain hygiene (OWASP LLM05).** The router itself is a supply-chain dependency. Pin its
   version, review its release notes, and track CVEs. A compromised router sees every prompt and every
   response across every workflow it fronts.

---

## 7. Pitfalls

- **Cross-tenant cache leakage.** The most common vendor-neutral-gateway bug. Cache key must include
  `tenant_id` and workflow context, or caching must be disabled for data-touching steps.
- **Model-specific features that do not round-trip.** Structured outputs (JSON schema), tool-call
  shapes, `system` vs `instructions` placement, `max_tokens` vs `max_output_tokens` semantics, image
  input formats — these differ across providers. A fallback can deliver a response in a shape your
  parser does not accept. Treat the parser as part of the contract and test it against each provider
  in the fallback chain.
- **Token-count differences.** The same prompt tokenizes to different counts across providers, so a
  prompt budget calibrated for one provider can overflow on another. Budget on the worst case, not the
  primary.
- **Rate-limit header inconsistency.** Each provider surfaces rate-limit remaining / reset differently.
  Do not parse these yourself; rely on router retries. If you need adaptive backpressure, consume the
  router's own rate-limit signals, not the upstream provider's.
- **Cost-estimate is an estimate.** Per-provider price tables drift. Treat router cost fields as
  signals, reconcile against vendor invoices monthly.
- **Latency SLA tracked against the primary instead of the router's worst case.** If your fallback is
  slower than your primary (common), your p95 lives on the router, not on the primary. Set SLOs
  against the router's measured distribution.
- **Dropping metadata on fallback.** Some router configurations forward metadata only to the primary.
  Verify that `workflow_id` / `tenant_id` land in logs even when the fallback fires.
- **Hard-coding model IDs in the step.** Defeats the point. Always call an alias.

---

## Validation

A learner's submission passes when all of the following are demonstrable:

- [ ] Writes down which router they chose (Portkey or LiteLLM) and why, referencing deployment model,
      data path, and dashboard needs.
- [ ] Produces a router config with at least one alias (`workflow-balanced` or equivalent) backed by at
      least two providers, both on the APPROVED-PROVIDER LIST, in an explicit fallback order.
- [ ] Configures a retry budget and a timeout at the router level (not just at the SDK level).
- [ ] Step code calls the router, not the provider SDK directly, and uses the alias — not a vendor
      model id.
- [ ] Step code attaches `workflow_id`, `step_id`, `tenant_id`, `cost_center`, and `correlation_id` on
      every call, via metadata and/or headers appropriate to the router.
- [ ] Demonstrates a forced-failover test: primary provider key invalidated, request still succeeds,
      logs show the fallback provider was used.
- [ ] Demonstrates a fail-closed test: all approved providers unavailable, request returns an error to
      the step, no unapproved provider is invoked.
- [ ] Emits every field in the observability contract table into workflow telemetry.
- [ ] Documents the caching policy for the step (off, or keyed on `tenant_id` + `workflow_id` with a
      TTL) and the data-class justification.
- [ ] Notes at least two cross-provider pitfalls the step's parser or prompt had to be hardened against.

## Rubric

| Criterion                                                  | Weight |
| ---------------------------------------------------------- | ------ |
| Rationale for router choice (Portkey vs LiteLLM)           | 10%    |
| Config correctness: approved providers, ordered fallback   | 15%    |
| Retry / timeout / circuit-breaker settings                 | 10%    |
| Step code uses alias + OpenAI-compatible call shape        | 10%    |
| Metadata tagging on every call                             | 15%    |
| Forced-failover test evidence                              | 10%    |
| Fail-closed test evidence                                  | 10%    |
| Observability contract fields present in telemetry         | 10%    |
| Caching policy documented and defensible                   | 5%     |
| Pitfalls / cross-provider hardening notes                  | 5%     |

## Common mistakes

1. **Routing to unapproved providers as a "temporary" fallback.** This is a policy violation. The
   router must only list approved providers; "temporary" becomes permanent and invisible.
2. **Hard-coding vendor model IDs in step code.** Defeats the router. Call aliases only.
3. **Omitting `tenant_id` from cache keys.** Cross-tenant data leakage (OWASP LLM06).
4. **No fail-closed behavior.** Router silently continues past the approved chain to whatever upstream
   it can reach. Configure explicit fallbacks only.
5. **Trusting primary-provider token counts as a universal budget.** Token counts differ; budget for
   the worst case in the chain.
6. **Treating router cost fields as invoices.** They are estimates. Reconcile monthly.
7. **Tracking SLOs against the primary instead of the router.** When fallbacks fire, your real latency
   is the router's p95, not the primary's.
8. **Pinning nothing.** The router is a supply-chain dependency (OWASP LLM05). Pin and track it.

## References

- Portkey documentation. <https://portkey.ai/docs>
- Portkey configs, strategies, and fallbacks. <https://portkey.ai/docs/product/ai-gateway/configs>
- Portkey virtual keys. <https://portkey.ai/docs/product/ai-gateway/virtual-keys>
- LiteLLM documentation. <https://docs.litellm.ai>
- LiteLLM proxy quickstart. <https://docs.litellm.ai/docs/proxy/quick_start>
- LiteLLM routing, fallbacks, and reliability. <https://docs.litellm.ai/docs/routing>
- LiteLLM virtual keys and budgets. <https://docs.litellm.ai/docs/proxy/virtual_keys>
- OpenAI Python SDK. <https://platform.openai.com/docs/libraries>
- OWASP Top 10 for LLM Applications. <https://owasp.org/www-project-top-10-for-large-language-model-applications/>
  - LLM05: Supply Chain Vulnerabilities.
  - LLM06: Sensitive Information Disclosure.
