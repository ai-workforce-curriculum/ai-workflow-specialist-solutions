# Exercise 03 — Workflow vs App vs Agent vs Platform: Boundary Drill (Solution)

> Reference solution: a four-way boundary table and a decision procedure for classifying any new ask as a **workflow**, an **app**, an **agent**, or a **platform** — and routing it accordingly.

## Overview

This solution gives the specialist a sharp four-way classifier — **workflow / app / agent / platform** — so that every new ask can be routed in under two minutes. The boundary table in section 2 is the reference, the five-step decision procedure in section 3 is the operational tool, and the worked examples in section 4 exercise both on realistic asks. The classifier is tied back to the deferral contract (exercise 01) so a correct classification also tells the specialist whether to build, hand off, or ask for scope.

## 1. Four definitions, said sharply

- **Workflow** — a *bounded*, *trigger-driven* sequence of steps that moves one business artifact from input to output. The graph of steps is known in advance. AI, if present, is a *step*, not the controller.
- **App** — a user-facing surface (UI or embedded panel) with its own state, auth, and interaction model. A user *uses* an app; a workflow *runs on* data.
- **Agent** — a component that chooses its own next action from a tool set to achieve a goal, within a bounded loop and budget. A workflow can contain an agent-as-a-step; a standalone agent is a different beast.
- **Platform** — the shared substrate that hosts, secures, observes, and governs workflows, apps, and agents for the organization. The platform is owned by platform engineering; workflow specialists are *consumers* of it.

## 2. Boundary table

| Dimension | Workflow | App | Agent | Platform |
|---|---|---|---|---|
| Primary unit | A run (one artifact end-to-end) | A session (one user) | A loop (goal → action → observation) | A tenant (many of the above) |
| Control flow | Author-defined DAG / BPMN | Event-loop + routes | Model-decided, within bounds | N/A (hosts the above) |
| Trigger | Schedule, event, webhook, form | User interaction | Goal handed in by caller | Infra lifecycle |
| Success metric | Business outcome per run | User task completion / NPS | Goal achieved within budget | SLOs + policy compliance |
| State | Per-run, usually ephemeral | Per-user, persistent | Scratchpad + memory, bounded | Multi-tenant catalog |
| Who edits it | Workflow specialist (+ business owner) | Product engineer | Agent engineer / specialist (bounded case) | Platform engineer |
| Change cadence | Days–weeks | Weeks–months | Weeks (bounded) / months (free) | Months–quarters |
| Failure mode | Step fails, retries, dead-letters | Broken UX, 5xx | Loops, exceeds budget, wrong goal | Outage, policy breach |
| Default boundary for this role | **Owned** | Not owned (consume as a trigger/step) | **Owned only as a bounded step** | **Not owned** (consume) |

## 3. Decision procedure (use on every new ask)

> Read each question in order. Stop at the **first** "yes" — that answer classifies the ask.

1. **Does a user stand in front of a UI and drive the thing?**
   → **App.** Not your build (unless your role explicitly owns the embedded panel).
2. **Does success require a shared runtime, policy engine, or catalog for many workflows / apps?**
   → **Platform.** Route to platform engineering.
3. **Is the goal open-ended enough that we cannot pre-write the step graph, and must let a model choose tools until done?**
   → **Agent.** If bounded (single tool set, budget, time cap) and lives inside one workflow step → own it; otherwise defer.
4. **Is there a trigger, a bounded set of steps, and a business artifact that comes out?**
   → **Workflow.** Own it.
5. **If none of 1–4 cleanly fit** — the ask is underspecified. Return it with 3 clarifying questions before building.

## 4. Worked examples

### 4a. "We want the sales team to summarize new RFPs into a Slack digest every morning."
- UI? No — scheduled job. (not App)
- Platform? No — one workflow. (not Platform)
- Open-ended? No — the step graph is known: pull RFPs → extract → summarize → post. (not Agent)
- Trigger + bounded steps + artifact? Yes. → **Workflow.** Owned.

### 4b. "We want a copilot inside the CRM that answers rep questions about accounts."
- UI? Yes — panel inside the CRM. → **App.**
- Specialist's role: own the retrieval + model step(s) the app calls; do not own the panel.

### 4c. "We want an assistant that researches a prospect, drafts an outreach email, books time, and follows up until booked."
- Open-ended goal, model chooses actions, long-running. → **Agent.**
- Bounded case? Only if scoped to: known tools (CRM, calendar, email), hard budget (≤ N tool calls, ≤ $X, ≤ T minutes), and a human review gate before sending. Otherwise → defer.

### 4d. "We want every team to be able to build AI workflows self-serve, governed, with one audit log."
- Many consumers, shared governance, catalog. → **Platform.** Defer to platform engineering; contribute a workflow-specialist requirements doc.

### 4e. "Legal wants to replace a manual contract-review step with an AI step."
- Trigger (new contract) + bounded steps (extract clauses → compare → flag) + artifact (review memo). → **Workflow.**
- Note: data class (contracts) likely triggers a deferral to Legal / Governance (exercise 01, trigger 2).

## 5. Common mis-classifications (and the correction)

| Wrong call | Why it's tempting | Correct call |
|---|---|---|
| "It's an app because it has a Slack message." | Any UX touchpoint ≠ app. Slack is a trigger + sink. | **Workflow.** |
| "It's an agent because it uses an LLM." | LLM-as-a-step ≠ agent. The step graph is still fixed. | **Workflow.** |
| "It's a platform because it serves multiple teams." | Multi-tenant *use* of one workflow is fine. Platform = shared *runtime/governance*. | **Workflow** (with multi-tenant inputs). |
| "It's a workflow because we can draw boxes." | If the model picks the next box at runtime, it isn't a pre-drawn graph. | **Agent.** |
| "It's an agent because the user talks to it." | Chat UI alone is an **app** surface. The engine behind it may be workflow or agent. | **App** (+ engine classified separately). |

## 6. What the specialist owns at each boundary

- **Workflow owned end-to-end:** intake → build → prompt → eval → rollout → ROI.
- **App:** own only the AI steps the app calls; hand the UI to product engineering.
- **Agent:** own only the **bounded single-agent step** inside a workflow (fixed tool set, budget, review gate). Multi-agent, open-ended, or long-running agents → defer.
- **Platform:** never owned by this role. Produce requirements, consume approved features, raise gaps.

## 7. Rubric alignment

- **Four categories, mutually exclusive:** sections 1 and 2 define them without overlap.
- **Decision rule is operational, not academic:** section 3 is a five-step procedure stopping at the first yes.
- **Validated against realistic asks:** section 4 covers one of each plus an ambiguous case.
- **Tied back to scope:** section 6 reconnects classification to the deferral contract from exercise 01.

## Implementation

To apply this classifier in practice:

1. **Pin the four definitions** (section 1) and the boundary table (section 2) somewhere visible to the specialist's intake queue.
2. **Walk the five-step procedure** (section 3) for every new ask, in order, stopping at the first yes.
3. **Record the classification** in the intake ticket before any scoping work. Classification changes later are allowed but must be logged.
4. **Pair the classification with a routing decision** from section 6 (owned end-to-end / owned only as a step / not owned).
5. **If the classification is "agent"** check the bounded-case criteria (fixed tool set, hard budget, time cap, human review gate). If any fails → defer per exercise 01, trigger 8.
6. **If 1–4 don't fit cleanly** return the ask with up to three clarifying questions rather than guessing.
7. **Review the classifier quarterly** against the asks that actually came in. If three or more asks had to be reclassified mid-build, the definitions or decision procedure need tightening.

## Validation

The classification is correct when all of the following hold:

- The ask falls into **exactly one** of the four categories; no "it's kind of both."
- The classification was reached by the **five-step procedure** in section 3, with the stopping step logged.
- The boundary table in section 2 can be used to **justify the call** on any dimension a sponsor asks about (control flow, success metric, state, who edits).
- The classification **determines the routing** per section 6 — if the specialist does not know who builds the thing after classifying it, the classifier has not been used.
- Agent classifications carry a **written bounded-case check** or an explicit deferral.
- Each worked example in section 4 can be re-derived by a new reader using only sections 1–3.

## Common mistakes

- **Treating "has an LLM step" as "is an agent."** LLM-as-a-step inside a known DAG is a **workflow**; the model only becomes the controller if it chooses the next step.
- **Calling a chat UI an agent platform.** Chat UI alone is an **app** surface; the engine behind it may be workflow or agent and must be classified separately.
- **Confusing multi-tenant use with platform ownership.** Many teams consuming the same workflow is fine; "platform" means a shared *runtime, catalog, and governance plane*, not shared users.
- **Owning an open-ended agent.** The bounded single-agent step is in scope; multi-agent, long-running, or free-roaming agents are not. Section 6 names this explicitly.
- **Skipping the clarifying questions.** When none of 1–4 cleanly fit, guessing produces rework; three well-chosen questions back to the sponsor almost always collapse the ambiguity.
- **Classifying once and never revisiting.** Scope changes during build (e.g., adding an irreversible action) can move an artifact across the boundary and change the owner.

See also section 5 above, which enumerates the most common *mis-classifications* observed in real intakes and the correction for each.

## References

- Anthropic, *Building Effective Agents* (workflow vs agent definitions): <https://www.anthropic.com/research/building-effective-agents>
- OpenAI, *A practical guide to building agents*: <https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf>
- Google Cloud, *Vertex AI Agent Builder — agents vs workflows*: <https://cloud.google.com/products/agent-builder>
- LangChain, *LangGraph: when to use graphs vs agents*: <https://langchain-ai.github.io/langgraph/concepts/high_level/>
- Microsoft, *Copilot Studio agents vs Power Automate flows*: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/fundamentals-what-is-copilot-studio>
- Microsoft, *AI platform shared-responsibility model*: <https://learn.microsoft.com/en-us/azure/ai-services/responsible-ai-shared-responsibility>
