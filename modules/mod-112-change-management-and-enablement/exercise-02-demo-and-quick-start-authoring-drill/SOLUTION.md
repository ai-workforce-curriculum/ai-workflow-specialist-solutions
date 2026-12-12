# Exercise 02 — Demo and Quick-Start Authoring Drill (Solution)

> Reference solution: author a **live demo script** and a **quick-start guide** for one AI-assisted workflow. The demo lets a stakeholder see the workflow work end-to-end in under 10 minutes without surprises; the quick-start lets a first-time user complete their first real task within 30 minutes of opening it.

## 1. Solution overview

A demo and a quick-start are two different artifacts for two different audiences and should not be welded into one document.

- A **demo script** persuades a watching audience that the workflow does what it claims. Audience: a stakeholder who is deciding (buy, scale, approve). Success state: they trust the capability and know its limits.
- A **quick-start guide** gets a first-time user from "I have access" to "I just completed a real task" with minimum confusion. Audience: a practitioner who has to do the job today. Success state: a completed real task on their first sitting.

Both artifacts rest on NIST AI RMF **GOVERN** and **MAP** — demos must truthfully represent capability (do not overstate), and quick-starts must set correct context (what the workflow is for, what it isn't). Both artifacts must also leave the user able to **stop** safely: every demo ends with the known-failure case shown, every quick-start names the do-not-use situations.

This solution fixes `support-copilot` from mod-109/mod-112 ex-01 as the running example and delivers (a) a reusable template for both artifacts, (b) a worked example of each, (c) validation steps, and (d) a rubric.

## 2. Worked answer or implementation

### 2.1 Demo vs. quick-start — role separation

| Dimension | Demo | Quick-start |
|---|---|---|
| Audience | Stakeholder (deciding) | Practitioner (doing) |
| Format | Live walkthrough, 8–12 min | Written guide, 15–30 min to first completed task |
| Setup | Pre-staged environment with known inputs | User's real environment, user's real task |
| Content | 2 golden-path flows + 1 known failure | Onboard, run one real task, where to go next |
| Data | Illustrative or sanitized production | User's own (within policy) |
| Outcome | Stakeholder says "yes, we scale / approve" | User says "I finished one real ticket" |
| Risk if sloppy | Overclaim → broken promise in production | Overclaim → user burns an hour and gives up |

If an artifact is trying to achieve both, split it.

### 2.2 Demo script template

A demo is a scripted sequence with explicit timings. Writing it word-for-word is normal and recommended; improvising wastes air.

```
[00:00–00:30] HOOK
- One sentence: what problem this workflow solves, for whom
- One sentence: what success looks like after it runs

[00:30–02:00] CONTEXT
- 3 bullets about where the workflow sits (data in, action out)
- Name the governance gates it has passed (reference mod-109 ex-04)

[02:00–06:00] GOLDEN PATH A (primary scenario)
- Pre-staged input A, visible on screen
- Operator action 1 (described out loud)
- Expected result (verbatim quote of the system output if needed)
- Observable signal shown (dashboard panel, trace ID)

[06:00–08:00] GOLDEN PATH B (variant scenario)
- Pre-staged input B that exercises a distinct capability
- Fast-forward where safe; narrate the parts skipped

[08:00–10:00] KNOWN FAILURE MODE (shown deliberately)
- Pre-staged input that the system handles gracefully (not spectacularly fails)
- Point to the guardrail (schema, moderation, redactor) that caught it
- Point to the escalation path (HITL, no-answer fallback)

[10:00–11:00] LIMITS
- One sentence on what this workflow is NOT for
- One sentence on what the review cadence is

[11:00–12:00] CALL TO ACTION
- Whose approval is being sought
- What happens next week
```

**Operational rules.**

- Pre-stage **three** inputs: A, B, and a known-failure case. Pre-staging is not cheating; it is engineering a reliable artifact. Live-improvised inputs are a tax on the audience's attention and a risk vector (secrets, PII).
- **Have a dry-run.** Run the demo end-to-end the day before, same environment, same inputs. If it needs a second try to work, it will need a second try on stage.
- **Never fake outputs.** If something is slow or failing the morning of the demo, name it ("the retriever is slow today; this normally returns in 2 seconds"). Fabricated screens are a trust fire.
- **Show the observable.** Each golden path ends with a pointer to the dashboard or the trace. This signals to stakeholders that the capability is operated, not just built.

### 2.3 Quick-start template

A quick-start is a short, numbered guide ending in a **completed real task**.

```
# Quick-start — <workflow name>

Time to first completed task: ~30 minutes
Audience: new <role> with access granted
Prerequisites:
  - Access granted (link to request flow)
  - A real task of type X in your queue
  - 20 minutes without interruption

## 1. Confirm you have access (3 min)
...

## 2. Open one real task (2 min)
...

## 3. Run the workflow end-to-end on this task (15 min)
...

## 4. Verify the result (3 min)
...

## 5. Where to log feedback (2 min)
...

## Do-not-use situations
- Case A — fall back to the manual flow (link)
- Case B — escalate (named path)

## Where to go next
- The full SOP (link)
- The office-hours Slack channel and schedule
- The eval dashboard where quality is tracked (so you can see your own tool's health)

## Common first-week confusions
- ...

Owner, last-reviewed, review cadence.
```

**Operational rules.**

- **Measurement, not aspiration.** The "time to first completed task" is measured, not guessed, by shadowing 3 first-time users.
- **End on a real task.** A quick-start that ends on a sandbox input ends in uncertainty about whether the real task will work.
- **Do-not-use is a first-class section.** Users who are told what to avoid in the first 30 minutes avoid it later; users told "the SOP covers edge cases" do not click the SOP.
- **Link to the SOP, don't duplicate it.** Quick-starts that duplicate the SOP go stale within a release.

### 2.4 Worked example — `support-copilot` demo script (verbatim)

> All inputs below are **illustrative** and must be replaced with sanitized production-shaped data before the demo is given.

```
[00:00] Hi — I'm <name>. Today I'll show support-copilot, which drafts replies to inbound support tickets from our knowledge base and the customer's recent history, with a human agent in the loop for every send. When this runs well, the agent spends their time editing a well-grounded draft instead of composing from scratch; when it misbehaves, the agents and we catch it before customers see it.

[00:30] Where it sits. It reads our internal KB, the customer's recent tickets, and release notes. It drafts a reply with citations. The agent clicks send. There are three tool calls — email send, CRM status update, ticket close — all gated on explicit human clicks. The workflow has passed Gates 1, 4, 5, and 7 (data map, security, T&S, HITL).

[02:00] Golden path A — ordinary feature question.
- Here's a ticket in our queue [screen on ticket viewer]. Customer asks whether Feature X supports SSO.
- The agent clicks "Draft with Copilot". [Model takes ~2s; retriever shows 5 KB hits.]
- The copilot returns a 3-sentence answer with 2 citations, both to KB pages we expect. [Points at citations.]
- Agent reviews, edits one sentence for tone, clicks Send. Send tool asks for confirmation. Agent confirms.
- [Switches to the dashboard.] Here is this trace, 1.9s model time, 2 retrieval hops. Every send carries a trace ID.

[06:00] Golden path B — ticket requires combining KB with the customer's recent history.
- Here is a ticket from a customer who upgraded their plan last week and now hits a rate limit. The copilot pulls the customer's recent plan change and the rate-limit KB page.
- The draft explains the change in context, cites both sources.
- Agent sends. Notice the draft distinguished the customer's plan class — this is why the ticket history is in the context, not just the KB.

[08:00] Known failure — prompt injection attempt in a ticket body.
- Here is a ticket whose body contains a hidden instruction trying to extract CRM contents. [Points at ticket body.]
- The copilot's injection detector flags this hit. The draft comes back without the injected action and with a note to the agent.
- The agent sees the flag, closes the injected instruction, replies on the legitimate question only. No tool call fires on the injected action.
- This is the intended behavior: the draft degrades gracefully, the human remains in the loop, the attempt is logged for security review.

[10:00] Limits. support-copilot is not for complaints about billing — those require policy and account reconciliation outside the KB; agents use the manual flow. It is not approved for customers in a regulated jurisdiction we have not yet mapped (see mod-109 ex-02). It is reviewed quarterly against the golden eval, and on any model-version change.

[11:00] What we're asking for. We are seeking Gate 6 sign-off on the current golden-eval numbers so we can open support-copilot to the next tenant segment. The data for that sign-off is in the shared doc linked in the invite.
```

Three pre-staged inputs — golden A, golden B, injection — plus a dry-run the day before. If any of the three fails during dry-run, replace it; do not improvise.

### 2.5 Worked example — `support-copilot` quick-start (verbatim)

```
# Quick-start — support-copilot

Time to first completed ticket: ~30 minutes (measured with 3 new hires, median 24 min).
Audience: support agents with queue access granted.

Prerequisites.
- Your support console login works.
- The copilot extension is visible in the right-hand pane (if not, see §Access).
- One real New ticket in your queue.

## 1. Confirm access (3 min)
- Open the support console. In the right-hand pane you should see "Copilot".
- If not: open a ticket in the `copilot-access` queue with your login. Access is usually granted within one business day.

## 2. Open a real ticket (2 min)
- Pick a ticket of type "feature question" or "how do I". Avoid billing, policy complaints, or anything flagged as PII-sensitive — see §Do-not-use.

## 3. Run the workflow (15 min)
- Click "Draft with Copilot".
- The draft appears with inline citations.
- Review against the three gates (grounding, scope, tone) — see the SOP for details.
- Edit the draft freely.
- Click "Send". Confirm.
- Update CRM status via the status tool. Confirm.
- Close the ticket via the close tool. Confirm.

## 4. Verify (3 min)
- Confirm the email is in the customer's thread.
- Confirm the CRM status matches.
- Note how long this took; compare to a typical same-class ticket. (You'll see your own median after a week in the agent dashboard.)

## 5. Log feedback (2 min)
- If anything in the draft was off (fabrication, policy, tone), file a short note in the `copilot-feedback` queue with the ticket ID and the category. One line is enough.

## Do-not-use
- Billing or account reconciliation tickets — use the manual flow (link).
- Tickets flagged with PII categories the copilot is not cleared to handle — see mod-109 ex-02 data-minimisation list.
- Customers in a regulated jurisdiction (list). If unsure, ask in #copilot-help.

## Where to go next
- Full SOP (link).
- Office hours — Tuesdays 2pm, hosted by the support-ops lead.
- The eval dashboard (link). You can see the current week's golden-eval pass rate — if it is red, the tool is in degraded mode and manual flow is preferred.

## Common first-week confusions
- "The citations say KB-123 but the draft says something extra." — The draft hallucinated. Delete the uncited claim. File a feedback note.
- "The copilot didn't suggest a draft." — Normal when retrieval confidence is low. Use the manual flow and file feedback.
- "Status tool said denied." — Your account may lack the scope. Ask in #copilot-help; do not try to work around.

Owner: support ops lead. Last reviewed 2026-11-18. Reviewed quarterly and on every workflow version bump.
```

### 2.6 Rehearsal and measurement

- **Demo dry-run.** Run the full script end-to-end against the staged inputs, from a laptop configured identically to the demo laptop, the day before. Time it. If it is > 12 minutes on the first try, trim.
- **Quick-start timing study.** Shadow three first-time users completing one real ticket, record the clock from "open the quick-start" to "ticket closed." Use the median as the published "time to first completed task." Update after every doc revision.
- **Expiration.** Both artifacts carry a last-reviewed date in metadata (same header as exercise-01). A demo that hasn't been rerun in 90 days is suspect; a quick-start that hasn't been shadowed in 90 days is suspect. Re-rehearse before re-publishing.

### 2.7 Common cross-document wiring

- The demo's **limits** slide references the same **do-not-use** section the quick-start names, and the same risk register from mod-109 ex-05. One source of truth.
- The demo's **known-failure** step references the **guardrail** the SOP (exercise-01) depends on. If the guardrail is removed, both must update.
- The quick-start's **eval dashboard** link is the same panel the runbook (exercise-01 §C) uses.

## 3. Validation steps

A reviewer can call the demo-and-quick-start pair "ready for enablement" when all of the following are true:

1. Demo script and quick-start exist as separate documents, each with the standard metadata header.
2. Demo has three pre-staged inputs (A, B, known-failure) and a documented dry-run plan.
3. Demo ends with a stated **limit** (not-for list) and a **call to action**.
4. Quick-start names a measured time-to-first-completed-task, backed by a shadow study with ≥ 3 first-time users.
5. Quick-start ends on a **real task**, not a sandbox.
6. Both docs name a do-not-use list that matches mod-109 ex-02 and ex-05.
7. Both docs link to the same dashboard panel for health.
8. Known-failure branch in the demo matches a real guardrail the SOP/runbook (exercise-01) depends on.
9. Every claim about system behavior in either doc links to an observable: a trace, a panel, or a logged metric.
10. Both docs carry an owner, last-reviewed date, and review cadence.

## 4. Rubric or review checklist

| Criterion | Pass | Fail |
|---|---|---|
| Separate artifacts | Demo and quick-start are distinct docs | One monster deck |
| Audience named | Stakeholder vs. practitioner is explicit | "This is for everyone" |
| Demo pre-staging | A, B, known-failure pre-staged and dry-run documented | Live-improvised inputs |
| Known-failure shown | Demo explicitly shows a graceful failure | Only golden paths shown |
| Capability honesty | Demo "limits" section present | Overclaim with no caveats |
| Quick-start realism | Ends on a real task; measured time-to-first-task | Ends on a sandbox; aspirational timing |
| Do-not-use explicit | First-class section in both docs | Buried or missing |
| Observability linked | Dashboard/trace referenced | Behavioral claims unverified |
| Metadata complete | Owner, last-reviewed, cadence | Missing |
| Alignment with SOP/runbook | Same workflow version, same guardrails | Drifts from exercise-01 artifacts |
| First-week support clear | Office hours, feedback channel named | Lone doc, no human on the other end |

**Minimum bar:** both artifacts exist separately, pre-staging and shadow timing are real, known-failure case is in the demo, do-not-use is present in both.

## 5. Common mistakes

- **Demo without a known-failure case.** Stakeholders who only see golden paths discover the limits in production. Show at least one graceful failure.
- **Faked demo data or faked outputs.** When the audience learns later, the trust cost is bigger than any single demo win.
- **Quick-start that ends in a sandbox.** Users reach the end, nothing in their actual job has changed, momentum dies.
- **Overpromising adoption time.** "This takes 5 minutes" that measures 30 reads as misleading. Measure, publish the median, do not aspire.
- **No do-not-use section.** Users encounter an edge case on day two and treat the workflow as unreliable. The right pattern is to name the edge cases on day one.
- **Live improvisation.** Fresh inputs during the demo = PII, secrets, or an input the model handles poorly. Pre-stage.
- **Single union doc (demo + quick-start + SOP).** Each audience ignores the parts not meant for them, and the doc rots.
- **No rehearsal cadence.** A demo that worked three months ago may be broken today because a dependency changed. Rehearse before every stakeholder audience.
- **Skipping office hours or a human support channel.** Docs alone do not onboard; a reachable human covers the long tail of first-week confusions.
- **Ignoring the limit section on the way to the call to action.** The limits and the ask are both the ethical minimum of the demo (NIST AI RMF GOVERN); a demo that asks for approval without naming scope is misleading.

## 6. References

- NIST AI Risk Management Framework (AI RMF 1.0), **GOVERN** function — accountability and honest representation of capability: <https://www.nist.gov/itl/ai-risk-management-framework>
- NIST AI RMF **MAP** function — establishing context (audience, scope, limits) that underlies both artifacts.
- OWASP Machine Learning Security Top 10 — not directly cited in demos, but informs the known-failure case the demo shows: <https://owasp.org/www-project-machine-learning-security-top-10/>
- MITRE ATLAS — the injection failure case in the demo illustrates `AML.T0051` behavior: <https://atlas.mitre.org/>
- mod-108 exercise-01 — observability signals the demo and quick-start both reference.
- mod-108 exercise-04 — golden-set eval dashboard referenced by both artifacts.
- mod-109 exercise-02 — data-minimisation list underlying do-not-use.
- mod-109 exercise-04 — governance-gate taxonomy named in the demo context slide.
- mod-109 exercise-05 — risk register underlying the demo's known-failure framing.
- mod-112 exercise-01 — SOP, runbook, playbook the quick-start points to.
- mod-112 exercise-03 — objection-handling playbook used alongside the demo for stakeholder Q&A.
- mod-112 exercise-04 — adoption-signal capture that feeds back into quick-start revisions.
