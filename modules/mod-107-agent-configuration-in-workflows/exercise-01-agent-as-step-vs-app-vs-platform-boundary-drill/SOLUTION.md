# Exercise 01 — Agent-as-Step vs App vs Platform: Boundary Drill (Solution)

> Reference solution: a sharpened boundary drill specific to **agents**. The specialist must classify any new "agentic ask" as **agent-as-a-step**, **agent-as-an-app**, or **agent-as-a-platform**, and route accordingly. Builds on the broader workflow/app/agent/platform drill (mod-101 exercise-03) and the deferral contract (mod-101 exercise-01).

## Overview

This solution gives the specialist a three-way classifier for agentic asks so that scope is settled before design begins. Section 1 pins the three definitions; section 2 is the boundary table; section 3 is the five-step decision procedure; section 4 is five worked examples; section 5 lists the mis-classifications; section 6 ties each classification to the deferral contract. The deliverable is a one-page classifier that lives in the intake queue.

## 1. Three definitions, said sharply

- **Agent-as-a-step** — a bounded agent that lives inside one workflow step. The caller is a workflow orchestrator; the agent is given a goal, a fixed tool allow-list, a hard budget (tokens, tool calls, wall-clock), and a human review gate for any irreversible action. Lifecycle is one workflow run. Specialist **owns** this case end-to-end.
- **Agent-as-an-app** — a user-facing autonomous surface. A human interacts with the agent as a product (chat panel, in-product copilot, standalone experience). Lifecycle is a session. Product engineering owns the surface and interaction model; the specialist may own the engine (prompt, tool list, retrieval) if explicitly scoped.
- **Agent-as-a-platform** — the shared agent *runtime, tool catalog, policy engine, memory store*, and observability plane that many agents (across many teams) run on. Lifecycle is multi-tenant and long-lived. Platform engineering owns it; the specialist is a consumer.

## 2. Boundary table

| Dimension | Agent-as-a-step | Agent-as-an-app | Agent-as-a-platform |
|---|---|---|---|
| Primary unit | One workflow run | One user session | Many agents, many tenants |
| Controller | Agent, inside a step | Agent, inside a UI | N/A (hosts the agents) |
| Trigger | Upstream workflow step | User interaction | Infra lifecycle |
| Budget | Hard caps per run (tokens, tool calls, time, $) | Soft caps per session + rate limits | SLOs, quotas, policy limits |
| State | Scratchpad + per-run memory | Per-user conversation + profile | Catalog, policies, audit log |
| Tool set | Fixed allow-list, small | Larger, but still curated | Catalog of tools; governance plane |
| Human gate | Required for any irreversible action | Depends on action class | N/A (governance primitive) |
| Who edits it | Workflow specialist | Product engineer (surface) + specialist (engine) | Platform engineer |
| Change cadence | Days–weeks | Weeks–months | Months–quarters |
| Failure mode | Budget blown, wrong goal, injection via tool output | Broken UX, unsafe reply, hallucinated action | Outage, policy breach, noisy neighbor |
| Default boundary for this role | **Owned** | Engine may be owned; surface is not | **Not owned**; consume |

## 3. Decision procedure (use on every agentic ask)

> Read in order. Stop at the first "yes" — that answer classifies the ask.

1. **Does success require a shared runtime, tool catalog, policy engine, or memory store that will host *multiple* teams' agents?**
   → **Agent-as-a-platform.** Route to platform engineering. Specialist contributes requirements, not a build.
2. **Does a user drive the thing through a surface (chat panel, standalone UI, in-product copilot), with session state and its own interaction model?**
   → **Agent-as-an-app.** Product engineering owns the surface. If the engine is in scope, the specialist owns *only* the engine (prompt, tool set, retrieval, safety bounds).
3. **Is the goal open-ended enough that the step graph cannot be pre-drawn, but the ask is *bounded* (one workflow, one owner, fixed tool set, hard caps, HITL for irreversibles)?**
   → **Agent-as-a-step.** Owned.
4. **Is the ask open-ended but *not* bounded (no fixed tool set, no caps, free-roaming, long-running)?**
   → Not currently in scope. Defer per the deferral contract — either narrow it to case 3 or route to platform/product.
5. **If 1–4 don't cleanly fit** — the ask is underspecified. Return it with up to three clarifying questions before scoping.

## 4. Worked examples

### 4a. "Summarize new RFPs into a Slack digest every morning."

- Shared runtime for many teams? No. (not platform)
- User-facing UI? No — scheduled job. (not app)
- Open-ended goal? No — fixed graph: fetch → extract → summarize → post. → This is a **workflow** with LLM-as-a-step, not an agent at all. Reclassify; do not force "agent" into the picture.

### 4b. "Agent that drafts outbound sales emails. The rep reviews, edits, and sends."

- Platform? No.
- User-facing surface? Yes, but only *after* the agent produces output — the agent runs in a workflow step; the rep reviews from an inbox. → **Agent-as-a-step** (with mandatory HITL gate before send). Owned.

### 4c. "Autonomous sales SDR that researches a prospect, drafts an email, books time, and follows up until booked."

- Platform? No.
- User-facing surface? Partially (the rep configures it and sees activity).
- Bounded? Only if constrained to: fixed tool set (CRM, calendar, email), hard caps (≤N tool calls, ≤T minutes, ≤$X), and a human gate before external send. If those hold → **Agent-as-a-step**. If not → **Agent-as-an-app** (and even then, only engine is in scope) or defer.

### 4d. "A copilot inside the CRM that answers rep questions about accounts."

- Platform? No.
- User-facing surface in the CRM? Yes, with session + chat. → **Agent-as-an-app.** Product engineering owns the panel. Specialist owns engine: retrieval over account data, grounded prompt, tool allow-list, safety bounds.

### 4e. "Give every team a self-serve way to build, run, and govern their own agents with one audit log."

- Many teams, shared runtime, catalog, governance, audit. → **Agent-as-a-platform.** Not owned. Specialist contributes a requirements doc (what a workflow-step agent needs from the platform: tool allow-list primitive, HITL primitive, budget primitive, trace export).

## 5. Common mis-classifications (and the correction)

| Wrong call | Why it's tempting | Correct call |
|---|---|---|
| "It's agent-as-a-platform because three teams will use it." | Multi-tenant *use* of one agent ≠ a platform. A platform provides a *runtime and governance plane*. | **Agent-as-a-step** reused by multiple callers. |
| "It's agent-as-an-app because it eventually posts to Slack." | A Slack message is a sink, not a user surface with session state. | **Agent-as-a-step.** |
| "It's agent-as-a-step because we gave it tools." | Tools alone don't bound an agent. No cap + no HITL + no fixed allow-list = out of scope. | **Not in scope** — defer or narrow. |
| "It's agent-as-an-app because users talk to it." | The engine behind a chat UI can be a workflow, a single LLM call, or an agent. Classify the engine separately. | **App surface + engine** (classify engine on its own). |
| "It's agent-as-a-platform because we need shared evals." | Shared evals are a platform *feature request*, not a platform build. | Raise as a gap; classify the agent itself as step or app. |

## 6. Routing rubric (back to the deferral contract)

| Classification | Owned? | Deferral triggers that still apply (mod-101 ex-01) |
|---|---|---|
| Agent-as-a-step (bounded) | Yes, end-to-end | #2 (data class), #6 (irreversible actions → HITL), #7 (missing guardrail), #8 (budget overrun) |
| Agent-as-a-step (unbounded) | No | Defer per #8 (budget) + #6 (HITL) until it can be bounded |
| Agent-as-an-app (engine only) | Engine yes, surface no | #1 (new vendor), #2 (data class), #3 (SLA/error), #7 (guardrails) |
| Agent-as-an-app (full) | No | Route to product engineering |
| Agent-as-a-platform | No | Route to platform engineering + contribute requirements |

## Implementation

To put this classifier into day-to-day intake:

1. **Copy sections 1, 2, 3, and 6** into a one-page document in the workflow-specialist repo (or team wiki). Sections 4 and 5 live below as supporting examples.
2. **Wire the five-step procedure (section 3) into the intake template.** Every new agentic ask carries a required field for the stopping-step number and the resulting classification.
3. **For every "agent-as-a-step" classification**, add the four bounded-case checkboxes (fixed tool allow-list, hard caps, HITL for irreversibles, single owner) to the ticket. All four must be `yes` before scoping begins.
4. **Route per section 6** at intake: step → specialist owns end-to-end; app → confirm engine-only scope with product engineering; platform → hand to platform engineering with a requirements doc.
5. **Log reclassifications.** If scope shifts during build (new irreversible action, new tool class, new tenants), re-run section 3 and record the move on the ticket.
6. **Review quarterly.** If "agent-as-a-step (unbounded)" shows up more than twice in a quarter, raise the pattern as a platform or policy gap, not as a per-ask negotiation.

## Validation

The classification is correct when:

- The ask lands in **exactly one** of the three categories; no "it's kind of both."
- The classification was reached by the **five-step procedure** in section 3, and the stopping step was recorded on the intake ticket.
- For every "agent-as-a-step" classification, the **four bounded-case criteria** (fixed tool allow-list, hard caps, HITL for irreversibles, single owner) are each answered yes/no with evidence. Any no → reclassify or defer.
- The routing from section 6 determines who else signs on the intake before build starts.
- Each worked example in section 4 can be re-derived by a new reader using only sections 1–3.
- Reclassification during build is allowed, but the trigger and new classification are logged.

## Rubric alignment

- **Three categories, mutually exclusive:** sections 1 and 2 define them without overlap.
- **Decision procedure stops at first "yes":** section 3 is five questions, operational, not academic.
- **Bounded-case criteria are testable:** fixed tool allow-list / hard caps / HITL / single owner — each is a yes/no.
- **Tied back to deferral contract:** section 6 names the specific triggers that still apply per classification.
- **Fits on one page:** sections 1, 2, 3, 6 are the deliverable; 4, 5 are supporting examples.

## Common mistakes

- **Calling every LLM thing an agent.** An LLM-as-a-step inside a known DAG is a *workflow*, not an agent. If the model doesn't choose the next step, it isn't an agent.
- **Owning an unbounded agent-as-a-step.** The four bounded-case criteria (tool allow-list, hard caps, HITL, single owner) are mandatory. One missing → defer or narrow.
- **Confusing multi-tenant use with platform ownership.** Many callers of the same agent is fine; a *platform* means a shared runtime and governance plane.
- **Letting the surface drag in the engine.** When the ask is agent-as-an-app, the specialist's seat (if any) is the engine. Do not accept scope creep into the UI, session, or auth layer.
- **Skipping the HITL question for irreversible actions.** External sends, payments, deletes, and production writes require a human gate even when the agent is otherwise perfectly bounded.
- **Treating the classifier as one-shot.** Scope changes during build (adding an irreversible action, adding tools, adding tenants) can move an artifact across the boundary. Re-classify when scope moves.

## References

- Anthropic, *Building Effective Agents*: <https://www.anthropic.com/research/building-effective-agents>
- OpenAI, *A practical guide to building agents*: <https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf>
- LangChain, *LangGraph high-level concepts (workflows vs agents)*: <https://langchain-ai.github.io/langgraph/concepts/high_level/>
- Microsoft, *Copilot Studio — fundamentals*: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/fundamentals-what-is-copilot-studio>
- Google Cloud, *Vertex AI Agent Builder*: <https://cloud.google.com/products/agent-builder>
- NIST, *AI Risk Management Framework (AI RMF 1.0)*: <https://www.nist.gov/itl/ai-risk-management-framework>
- OWASP, *Machine Learning Security Top 10*: <https://owasp.org/www-project-machine-learning-security-top-10/>
- MITRE, *ATLAS (Adversarial Threat Landscape for AI Systems)*: <https://atlas.mitre.org/>
