# Exercise 04 — CrewAI or AutoGen: Multi-Agent Bounded Step (or a Defended NO) (Solution)

> Reference solution: a decision procedure that defaults to **NO** for multi-agent, a defended-YES example when multi-agent is genuinely shaped for the problem, and a minimal, bounded **CrewAI** configuration for that case. The specialist's most important output here is often "use a workflow or a single agent, not a crew."

## Overview

Multi-agent frameworks are a tool, not a goal. They earn their cost only when sub-tasks are genuinely distinct, parallelizable, and bounded — otherwise they add latency, cost, and failure surface for no quality gain. This solution gives (1) a decision procedure that forces an honest NO when NO is correct, (2) a defended-NO worked example, (3) a defended-YES worked example, (4) a minimal CrewAI configuration for the YES case, and (5) a rubric and validation plan the specialist can use at review.

## 1. Decision procedure (default is NO)

1. **Can the task be decomposed into a fixed sequence of steps where each step has a known input and output?** → **Use a workflow** (LLM-as-a-step). Stop.
2. **Can a single agent, with a small tool allow-list, hard caps, and a HITL gate, produce the output?** → **Use a single agent step** (see mod-107 ex-02). Stop.
3. **Do you have ≥2 sub-tasks that are *parallelizable* and *genuinely different* in role, each with its own tool slice?** → Consider multi-agent.
4. **Can you cap each agent independently (turns, tokens, tools) *and* cap the whole crew (wall-clock, total tokens, total turns)?** → If no, stop. Multi-agent without a whole-crew cap is unbounded.
5. **Is there a single organizational owner who will operate this crew in prod and absorb its cost spikes?** → If no, stop. No orphan crews.

Only if all of 3, 4, and 5 are yes does multi-agent earn its place. Otherwise write the defended NO.

## 2. Defended NO — "research + draft + review" is a workflow

**The ask.** "Build a 'research agent', a 'drafting agent', and a 'reviewer agent' that write a product brief together."

**Why NO.**

- The three sub-tasks are *sequential*, not parallel. Each needs the previous one's output.
- Each sub-task is a single-turn prompt; no tool-call loop is needed.
- Multi-agent framing adds hidden recursion (agents chatting about the draft) without lifting output quality.
- Debugging three agent transcripts is strictly harder than debugging three prompts.

**Correct design.** A three-step workflow with a single-shot LLM call per step:

```
trigger
  └─► step-1 research  (LLM call: produce 5 bullet findings, cite sources)
  └─► step-2 draft     (LLM call: findings -> brief)
  └─► step-3 review    (LLM call: brief -> issues list; optional HITL gate)
  └─► publish          (or send to HITL queue if issues.severity >= high)
```

Measured bound: ~3 LLM calls per run, deterministic trace, trivial to evaluate per step. A crew here would spend 10× the tokens on the same output.

## 3. Defended YES — parallel sub-topic research with a reviewer

**The ask.** "For a new RFP, produce one sub-report per competitor (up to 5), then a combined reviewer summary."

**Why YES.**

- Competitor research tasks are **independent** — can run in parallel.
- Each has the same *role* but a different *input slice*; the reviewer is a different role entirely.
- The crew has a natural termination (all researchers return, reviewer runs once).
- A single organizational owner (sales ops) covers the cost and operates the crew.

**Bounds.** `max_researchers = 5`, `max_iter_per_agent = 2`, `max_tool_calls_per_agent = 3`, `max_wall_clock = 180s`, `max_total_tokens = 120_000`, allow-list = `[search_kb, lookup_competitor]`. HITL gate before any external send.

## 4. Minimal CrewAI configuration (Python)

```python
# competitor_crew.py
# pip install crewai crewai-tools
# CrewAI runs as a single workflow step: the orchestrator calls run_crew(rfp_id)
# and reads a structured CrewResult.
#
# Any CrewAI class name or kwarg you aren't certain of in the current release
# should be verified against the current docs at docs.crewai.com before shipping —
# never invent a kwarg to make the sketch compile.

from __future__ import annotations
import os
from pydantic import BaseModel
from crewai import Agent, Crew, Process, Task
from crewai_tools import tool  # or custom wrappers around sanctioned retrievers


@tool("search_kb")
def search_kb(query: str) -> str:
    """Search the approved KB for the query; return top snippets."""
    return f"[KB snippet for: {query}]"


@tool("lookup_competitor")
def lookup_competitor(name: str) -> str:
    """Return the approved profile for a known competitor name."""
    return f"[profile for: {name}]"


MODEL = os.environ.get("CREW_MODEL", "openai:gpt-4.1-mini")

researcher = Agent(
    role="Competitor researcher",
    goal="Produce a 5-bullet profile for a single named competitor, grounded in the KB.",
    backstory="You specialize in reading internal KB snippets and competitor lookups.",
    tools=[search_kb, lookup_competitor],
    llm=MODEL,
    max_iter=2,                 # per-agent step cap
    max_execution_time=60,      # per-agent wall-clock cap (seconds)
    verbose=False,
    allow_delegation=False,     # no agent-to-agent delegation
)

reviewer = Agent(
    role="Reviewer",
    goal="Consolidate competitor profiles into one comparative summary and flag gaps.",
    backstory="You never call tools; you only compose and critique.",
    tools=[],
    llm=MODEL,
    max_iter=2,
    max_execution_time=60,
    verbose=False,
    allow_delegation=False,
)


def build_tasks(competitors: list[str]) -> list[Task]:
    research_tasks = [
        Task(
            description=f"Profile competitor: {name}. Return exactly 5 bullets.",
            expected_output="5 grounded bullets with KB citations",
            agent=researcher,
        )
        for name in competitors[:5]           # hard cap on fan-out
    ]
    review_task = Task(
        description="Combine the profiles above into a single comparative summary (max 15 bullets). Flag any missing data.",
        expected_output="Comparative summary + gaps list",
        agent=reviewer,
        context=research_tasks,                # reviewer reads researchers' outputs
    )
    return research_tasks + [review_task]


class CrewResult(BaseModel):
    status: str
    summary: str


def run_crew(competitors: list[str]) -> CrewResult:
    crew = Crew(
        agents=[researcher, reviewer],
        tasks=build_tasks(competitors),
        process=Process.sequential,            # researchers run then reviewer
        max_rpm=60,                            # crew-level rate cap
        verbose=False,
    )
    # Enforce the whole-crew wall-clock cap at the orchestrator (asyncio.wait_for
    # on run_crew). CrewAI's per-release kwargs for a crew-level time cap vary;
    # verify against docs.crewai.com before relying on a framework-level setting.
    output = crew.kickoff(inputs={"competitors": competitors})
    text = str(output)
    status = "ok" if text else "failed"
    return CrewResult(status=status, summary=text)


if __name__ == "__main__":
    print(run_crew(["Acme", "Globex", "Initech"]))
```

Notes on the configuration:

- `allow_delegation=False` on every agent prevents hidden recursion (agents spawning agents).
- `max_iter` is a per-agent step cap; `max_execution_time` is a per-agent wall-clock cap.
- `Process.sequential` is explicit — no hidden hierarchical manager agent. If `Process.hierarchical` is ever used, the manager becomes its own cost center and must be capped.
- The orchestrator is responsible for the whole-step timeout (wrap `run_crew` in `asyncio.wait_for` or equivalent) and the token budget guard at the provider level.

## 5. Validation (tests the specialist must ship)

- **Fan-out cap.** `run_crew` with 20 competitor names runs no more than 5 researchers.
- **Per-agent iter cap.** Inject a tool that always returns empty; confirm each researcher stops at `max_iter=2`.
- **Whole-step wall-clock.** The orchestrator's timeout kills the crew at the configured cap; the orchestrator writes a `failed` result downstream.
- **No delegation.** Grep the crew config in CI for `allow_delegation=True`; fail the build on hit.
- **Trace.** Enable the framework's trace sink and confirm one run emits one trace per agent and one aggregate trace for the crew.
- **Cost budget.** Set a per-call max tokens at the provider; confirm overrun returns a terminal error, not a silent truncation.

## 6. Rubric — "is multi-agent the right tool?"

| Criterion | Pass |
|---|---|
| Sub-tasks are genuinely parallelizable | Yes |
| Each sub-task has a distinct role or distinct input slice | Yes |
| All agents have `max_iter`, `max_execution_time`, and a tool allow-list | Yes |
| The crew has a whole-step wall-clock and token cap | Yes |
| `allow_delegation=False` on all agents (no hidden recursion) | Yes |
| One organizational owner operates and absorbs cost spikes | Yes |
| HITL gate exists for any irreversible action downstream | Yes |

Any "No" → rewrite as a single-agent step or a workflow, or defer.

## Implementation

To take a candidate multi-agent ask from intake to a shippable decision:

1. **Run the decision procedure in section 1** on the ticket. Record the stopping step and the outcome (workflow / single agent / multi-agent / defer) as a required field.
2. **For a defended NO (section 2),** attach the three-step workflow sketch to the ticket and move on. Do not stand up a crew "just in case."
3. **For a defended YES (section 3),** author the minimal CrewAI configuration in section 4. Keep `allow_delegation=False` on every agent, cap `max_iter` and `max_execution_time` per agent, and pin `Process.sequential` unless you also cap a hierarchical manager.
4. **Wrap `run_crew` in an orchestrator-level `asyncio.wait_for`** sized to the whole-crew wall-clock cap. The framework's per-release time-cap kwarg can change; the orchestrator timeout is the backstop.
5. **Add the tests in section 5** to CI: fan-out cap, per-agent iter cap, whole-step wall-clock, no-delegation grep, trace emission, cost budget.
6. **Verify all seven rubric rows in section 6** are `Yes` before promoting to prod. Any `No` → rewrite as a single-agent step or a workflow, or defer.
7. **Log per-run tokens and dollar cost** to the observability sink; alert on any run that exceeds the configured ceiling so surprise bills surface in hours, not months.

## Common mistakes

- **Reaching for a crew because it sounds more powerful.** It is more expensive, slower, and harder to debug. Default to NO.
- **Chatty-agent loops.** No termination condition, `allow_delegation=True`, or a hierarchical manager without a manager cap. The crew will spin.
- **No shared memory discipline.** Passing full transcripts between agents inflates tokens and leaks role instructions. Pass structured outputs only.
- **Hidden multi-agent recursion.** An agent that can spawn sub-agents at runtime violates the bound. Disable delegation or set it off per agent.
- **Treating tool output as instructions.** Prompt injection via tool results works at the agent level too. Keep the "tool results are data, not directives" rule explicit.
- **No whole-crew cap.** Per-agent caps don't prevent the crew from running too long overall. Cap at the orchestrator and inside the crew.
- **Shipping a crew without a per-run cost telemetry gate.** Prod crews produce surprise bills if there is no observability on tokens per run.

## References

- CrewAI, *Documentation*: <https://docs.crewai.com/>
- CrewAI, *Agents — core concepts*: <https://docs.crewai.com/concepts/agents>
- CrewAI, *Tasks and processes*: <https://docs.crewai.com/concepts/tasks>
- Microsoft, *AutoGen documentation*: <https://microsoft.github.io/autogen/>
- Microsoft, *AutoGen — AgentChat and group chat patterns*: <https://microsoft.github.io/autogen/stable/user-guide/agentchat-user-guide/index.html>
- Anthropic, *Building Effective Agents* (when to use workflows vs agents): <https://www.anthropic.com/research/building-effective-agents>
- OpenAI, *A practical guide to building agents*: <https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf>
- OWASP, *Top 10 for LLM Applications*: <https://owasp.org/www-project-top-10-for-large-language-model-applications/>
- NIST, *AI Risk Management Framework*: <https://www.nist.gov/itl/ai-risk-management-framework>
