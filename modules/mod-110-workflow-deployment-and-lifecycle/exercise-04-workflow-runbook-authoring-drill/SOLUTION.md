# Exercise 04 — Workflow Runbook Authoring Drill (Solution)

## 1. Solution overview

A runbook is the single artifact an on-call engineer opens at 02:14 local time when an
AI workflow is burning its error budget. It must be specific enough to execute without
asking questions, and it must have been rehearsed. A runbook that has never been drilled
is a document, not a runbook.

This solution delivers four things:

1. A reusable **template** with eleven mandatory sections.
2. A **fully-worked runbook** for the `invoice_triage` workflow
   (Slack webhook -> classify_intent -> extract_fields -> route_to_queue).
3. A **drill protocol** with three scripted failure injections, each with pre-conditions,
   injection method, expected detection time, expected mitigation, paging target, and
   pass/fail criteria.
4. A **grading rubric** and a **common-mistakes** list that captures the real-world
   failure modes of runbook authoring (vague owners, no kill switch, never drilled).

Scope boundary. This exercise covers the runbook artifact and the drill around it. It
does not cover the CI/CD promotion pipeline (that is exercise-02) or the shadow/canary
rollout math (that is exercise-03). Where this runbook references a rollback, it
assumes the bundle-pinning and promotion mechanics from those exercises are already
in place.

Grounding. Incident response is a MANAGE-function activity in the NIST AI RMF
(see References). OWASP LLM-Top-10 and OWASP ML-Top-10 provide the threat vocabulary
the runbook's "known failure modes" table uses; MITRE ATLAS provides adversarial TTPs
relevant to the kill-switch section.

Success criteria for the deliverable:

- The template has all eleven sections named, each with a one-sentence purpose.
- The worked example fills every section with concrete content specific to
  `invoice_triage`. No placeholder like "fill me in later."
- Each injected failure maps to a concrete first-response action already written into
  the runbook before the drill started.
- The drill is run, timings are captured, and gaps are converted into runbook edits
  the same day.

## 2. Worked answer and implementation

### 2.1 Runbook template — the eleven mandatory sections

Every AI workflow in production uses this template. No deviations without an ADR.

| # | Section | Purpose (what a tired human needs at 02:14) |
|---|---------|----------------------------------------------|
| 1 | Title and bundle identity | Confirm the on-call is reading the correct runbook and knows the exact bundle version pinned in prod. |
| 2 | Owner and escalation path | Name a human in slot one; name a secondary; name the manager. No team aliases. |
| 3 | SLO/SLA | Concrete numbers. Error budget. Breach thresholds. The oncall decides "is this worth waking people" against these. |
| 4 | Architecture at a glance | One paragraph + ASCII diagram. Enough to orient somebody who has never touched this workflow. |
| 5 | Trigger inventory | Every way this workflow starts firing, including cron and webhooks. Needed for the kill switch. |
| 6 | Dependencies | LLM provider, retrieval store, SaaS endpoints. Each has its own fallback stance. |
| 7 | Known failure modes table | Symptom -> first-response -> mitigation link. The core of the artifact. |
| 8 | Dashboards and queries | Named panels and the exact PromQL/SQL/log query text. No "look around in Grafana." |
| 9 | Kill switch | How to fully halt the workflow. Who is authorized. How to confirm it halted. |
| 10 | Rollback procedure | How to pin to the previous bundle. The exact command. |
| 11 | Post-incident template | Fields the oncall must fill in before closing the incident. |

Template, serialized. Save as `runbook.md` next to the workflow bundle:

```text
# Runbook — <workflow_id> @ <bundle_version_in_prod>

## 1. Identity
Workflow id:       <workflow_id>
Bundle in prod:    <semver>+<git-sha-short>
Promoted on:       <YYYY-MM-DD>
Owners of bundle:  <names>

## 2. Owners and escalation
Primary on-call:   <Named Human> (<slack handle>, <phone>)
Secondary:         <Named Human>
Manager:           <Named Human>
Business owner:    <Named Human>
Escalation path:   primary (0-15 min) -> secondary (15-30 min) -> manager (30+ min)

## 3. SLO/SLA
Availability:      <99.x>% over rolling 30d
p95 latency:       <N> seconds end-to-end
Error rate:        <X>% of runs returning validation failure
Error budget:      <Y> minutes of hard failure per 30d

## 4. Architecture
<one paragraph>

<ASCII diagram>

## 5. Triggers
<each trigger: source, cadence, how to pause>

## 6. Dependencies
<each dependency: endpoint, auth mode, fallback stance>

## 7. Known failure modes
| Symptom | First response (explicit action) | Mitigation link |
|---------|----------------------------------|-----------------|

## 8. Dashboards and queries
<panel name, dashboard url, exact query text>

## 9. Kill switch
<how to halt; who may; how to confirm>

## 10. Rollback
<exact commands; previous known-good version>

## 11. Post-incident template
<fields oncall fills in>
```

### 2.2 Worked example — `invoice_triage` runbook

The runbook below is written as if it already lives in the repo. It is the artifact.

```markdown
# Runbook — invoice_triage @ 2.4.1+a1b2c3d

## 1. Identity
Workflow id:       invoice_triage
Bundle in prod:    2.4.1+a1b2c3d
Promoted on:       2026-11-27
Owners of bundle:  AP Automation Pod (Maya L., Ravi P.)

## 2. Owners and escalation
Primary on-call:   Maya Lindqvist (@maya, +1-555-0117)
Secondary:         Ravi Patel (@ravi, +1-555-0192)
Manager:           Dana Okonkwo (@dana, +1-555-0144)
Business owner:    Finance Ops — Sam Chen (@sam.c)
Escalation path:   primary (0-15 min) -> secondary (15-30 min) ->
                   manager (30-60 min) -> business owner (>60 min
                   or when queue backlog > 2000 invoices).

## 3. SLO/SLA
Availability:      99.5% of eligible Slack events produce a routed-queue
                   result within SLA window, rolling 30d.
p95 latency:       8 seconds from Slack webhook receipt to queue enqueue.
Error rate:        <= 2% of runs end in validation failure
                   (invalid JSON, routing fallback).
Error budget:      216 minutes of hard failure per 30d
                   (0.5% of 30d = 216 min).
Business SLA:      invoices land in a queue within 15 minutes of upload;
                   finance SLA is same-business-day human review.

## 4. Architecture
Slack posts an "invoice uploaded" event to the ingestion webhook. The workflow
fetches the attachment, runs classify_intent (LLM call, returns one of
{AP_INVOICE, EXPENSE_REPORT, VENDOR_STATEMENT, UNKNOWN}), then runs
extract_fields (LLM call, returns strict JSON with vendor, total, due_date,
invoice_number), then route_to_queue writes to the appropriate SQS queue
(ap-invoices, expenses, vendor-statements, human-review).

                   +----------------+
   Slack webhook ->| ingestion edge | -> fetch_attachment -> classify_intent
                   +----------------+                          |
                                                               v
                                                        extract_fields
                                                               |
                                                               v
                                                        route_to_queue -> SQS

## 5. Triggers
- Slack Events API subscription `app_mention` + `file_shared` on channel
  `#ap-inbox`. Cadence: event-driven, average 40/hour weekday, 4/hour weekend.
- No cron trigger. No manual trigger except via `scripts/replay.py`.
- Pause mechanism: feature flag `invoice_triage.enabled` in LaunchDarkly;
  flipping to false stops the n8n workflow from running new executions but
  keeps the webhook endpoint returning 200 (so Slack does not disable the app).

## 6. Dependencies
- LLM provider: Anthropic Claude (primary), model pinned to
  `claude-sonnet-4-5-20250929`. Fallback: route to human-review queue on any
  non-2xx after 3 retries. Do not silently swap models.
  Reference: https://docs.anthropic.com/
- Retrieval store: none in this workflow (no RAG step).
- Slack API: files.info and chat.postMessage. Fallback: if Slack API is down
  but event arrived, continue with cached metadata; drop confirmation message.
- AWS SQS: queues are regional (us-east-1). Fallback: write to dead-letter
  queue `invoice-triage-dlq` and page primary.

## 7. Known failure modes

| Symptom (what you see first) | First response (specific action) | Mitigation |
|------------------------------|----------------------------------|------------|
| Error-rate panel > 2% for 10 min | Open Dashboard "invoice_triage/overview", filter by error_code; if `llm_429` dominates, go to mitigation M-01 | M-01 |
| p95 latency > 20s | Check Dependencies panel; if Anthropic p95 is also elevated, go to M-02 | M-02 |
| classify_intent returns invalid JSON > 5% | Open log query LQ-03; verify schema violations are new; go to M-03 | M-03 |
| Slack events per minute = 0 for > 10 min | Open Dashboard "invoice_triage/ingress"; verify from Slack side (admin.apps.events); go to M-04 | M-04 |
| route_to_queue 5xx from SQS | Check AWS Health Dashboard; go to M-05 | M-05 |
| Workflow executions never start despite events | Verify LaunchDarkly flag; go to M-06 | M-06 |
| DLQ depth > 50 | Drain DLQ with `scripts/replay_dlq.py`; go to M-07 | M-07 |
| Bundle just promoted and errors > baseline | Rollback (section 10) before investigating | M-08 |

Mitigations:

- M-01: LLM 429 rate-limit spike.
  1. Confirm in Dashboard "llm/providers" that Anthropic `429` is the dominant
     status. 2. Reduce concurrency on the workflow from 20 to 5 via
     `scripts/set_concurrency.sh invoice_triage 5`. 3. If > 15 min, flip
     `invoice_triage.fallback_to_human` flag to true, which short-circuits the
     LLM step and routes directly to human-review. 4. Page provider via
     Anthropic status subscription if provider-wide.
- M-02: LLM latency elevated.
  1. Switch to streaming off (already off; verify). 2. Reduce max_tokens from
     1024 to 512 via workflow config `max_tokens_classify=512` and republish
     bundle hotfix. 3. If sustained, escalate to M-01 concurrency reduction.
- M-03: Invalid JSON from classify_intent.
  1. Pull last 10 bad examples via LQ-03. 2. If the prompt changed in the last
     24h (check bundle git log), rollback (section 10). 3. If prompt is stable
     and provider output drifted, enable `strict_json_retry=true` (one bounded
     retry with a corrective system message). 4. If drift > 20%, flip
     `invoice_triage.fallback_to_human` and open a model-regression ticket.
- M-04: Slack event volume = 0.
  1. Verify webhook endpoint health (`curl /healthz` on ingestion edge).
  2. Verify Slack Events API subscription in the Slack app admin console
     (https://api.slack.com/apps/<app_id>/event-subscriptions). 3. If
     subscription shows "Request URL verification failed", re-run
     `scripts/verify_slack_webhook.sh`. 4. If subscription is healthy but
     zero events, check Slack platform status; contact Slack support with
     app id `A0XXXXXX` if Slack-side.
- M-05: SQS 5xx.
  1. Check AWS Health Dashboard for us-east-1 SQS. 2. If regional outage,
     flip workflow to write to the DLQ (`route_to_queue.target=dlq`) via
     config hot-reload; this preserves work for replay. 3. Open AWS support
     case severity "production system down" if customer-impacting.
- M-06: Workflow not executing despite events.
  1. Check LaunchDarkly `invoice_triage.enabled` -> must be true.
  2. Check n8n workflow status in UI -> must be "Active".
  3. Check n8n executions UI for errors on the trigger node.
     Reference: https://docs.n8n.io/
  4. If stuck in "queued", restart worker via `scripts/restart_worker.sh`.
- M-07: DLQ draining.
  1. Inspect top 5 DLQ messages for root cause. 2. If root cause is already
     mitigated upstream, run `scripts/replay_dlq.py --limit 100 --dry-run`
     then without `--dry-run`. 3. If a subset is poison-pill, move them to
     `invoice-triage-quarantine` and open a bug.
- M-08: Post-promotion regression.
  1. Rollback (section 10). 2. File a bug with the bundle diff. 3. Do not
     attempt forward-fix during the incident.

## 8. Dashboards and queries

- Panel "invoice_triage/overview" (Grafana dashboard id `wf-invoice-triage`,
  URL `https://grafana.internal/d/wf-invoice-triage`).
  PromQL:
  ```
  sum by (status) (rate(workflow_run_total{workflow="invoice_triage"}[5m]))
  ```
- Panel "invoice_triage/ingress" (same dashboard).
  PromQL:
  ```
  sum(rate(slack_events_received_total{channel="ap-inbox"}[5m]))
  ```
- Panel "llm/providers" (dashboard `llm-providers`).
  PromQL:
  ```
  sum by (status_code) (
    rate(llm_request_total{provider="anthropic",workflow="invoice_triage"}[5m])
  )
  ```
- Log query LQ-03 (Loki):
  ```
  {app="invoice_triage",step="classify_intent"}
    | json | error_code="invalid_json"
    | line_format "{{.ts}} {{.run_id}} {{.raw_output}}"
  ```
- Alert routes: PagerDuty service `invoice_triage_oncall`. Alert rules live
  in `monitoring/alerts/invoice_triage.yaml`.

## 9. Kill switch
Full halt in under 60 seconds:

1. Flip LaunchDarkly flag `invoice_triage.enabled` -> false.
2. Set n8n workflow to "Inactive" in the n8n UI (belt and suspenders).
3. Verify in Dashboard "invoice_triage/overview" that run rate drops to 0
   within 2 minutes.
4. Post in `#incident-ap` with "invoice_triage halted at <timestamp> by
   <name>, reason: <one line>."

Authorized to pull: primary on-call, secondary on-call, manager, Director of
Platform. Any of these may pull without further approval. Business owner must
be notified within 10 minutes of a pull.

Confirmation signal: Prometheus counter
`workflow_run_total{workflow="invoice_triage"}` must stop increasing. Slack
webhook endpoint continues returning 200 (do not break the Slack app).

## 10. Rollback
Previous known-good bundle: `2.4.0+9f8e7d6`.

Commands:
```bash
git -C workflows/invoice_triage checkout 2.4.0
scripts/publish_bundle.sh invoice_triage 2.4.0+9f8e7d6
scripts/pin_prod.sh invoice_triage 2.4.0+9f8e7d6
scripts/verify_pin.sh invoice_triage  # expect: 2.4.0+9f8e7d6
```

Rollback SLA: 10 minutes from decision to verified pin.

## 11. Post-incident template
Oncall must fill before closing the incident:

- Incident id:
- Started (UTC):
- Detected (UTC):           # from alert firing time
- Mitigated (UTC):
- Fully resolved (UTC):
- Customer impact (invoices not routed, duration, dollar value if known):
- First responder:
- Mitigation action taken (reference M-0x):
- Was the correct mitigation already in the runbook? (yes/no + evidence)
- If no, what was the gap? What runbook edit is required?
- Did the kill switch work as documented? (yes/no + notes)
- Rollback used? (yes/no + bundle versions)
- Follow-ups (owner + due date):
```

### 2.3 Drill protocol — three scripted failure injections

Drill cadence: every 30 days. Duration budget: 90 minutes. Observers: engineering
manager + one SRE who is not on this workflow. Chatops channel: `#drill-invoice-triage`.
Drills run in staging against a replay of the last 48 hours of Slack events, with the
same monitoring stack as production.

Opening ritual before any injection:

1. Announce drill start in `#drill-invoice-triage` with the sentence
   "DRILL in progress on invoice_triage — any pages between <start> and <end> UTC
   are drill-generated."
2. Verify the runbook that will be used is the one currently pinned in prod
   (not a draft branch).
3. Start a shared timer and a shared doc for timings.

#### Injection 1 — LLM provider 429 rate-limit spike for 10 minutes

- Pre-conditions.
  - Staging is healthy (error rate < 1%).
  - A stub provider adapter is available in staging that can be toggled to
    return `429 Too Many Requests` on a configurable percentage of calls.
  - Dashboards "invoice_triage/overview" and "llm/providers" are open.
- Injection.
  1. In staging, set `LLM_STUB_429_RATIO=0.6` and `LLM_STUB_DURATION_MIN=10`.
  2. Restart the LLM adapter so the setting takes effect.
  3. Log injection timestamp in the shared doc.
- Expected detection time. Alert "invoice_triage: error-rate > 2% (5m)" fires
  within 5 minutes. Target: detect in <= 5 minutes.
- Expected mitigation from runbook. Section 7 points the oncall to M-01:
  reduce concurrency to 5, and if the spike continues, flip
  `invoice_triage.fallback_to_human`.
- Who should be paged. PagerDuty `invoice_triage_oncall` -> Maya Lindqvist
  (primary). Secondary is paged if primary does not ack in 10 minutes.
- Pass/fail.
  - PASS if detection <= 5 min AND primary applies M-01 step 2 within 10 min
    of ack AND error rate returns below 2% within 15 min after mitigation.
  - FAIL if oncall opens Slack search or asks "where is the runbook".
  - FAIL if concurrency change requires >1 round trip to find the command.

#### Injection 2 — Slack webhook silent failure (zero events for 15 minutes)

- Pre-conditions.
  - Replay stream is actively producing Slack events into staging at normal
    rate (~40/hour).
  - Dashboard "invoice_triage/ingress" is open and shows non-zero.
- Injection.
  1. Pause the replay stream (`scripts/replay.py pause`).
  2. Do not touch the workflow itself, the LLM, or SQS. The failure is silent:
     no error, no alert for the workflow's output pipeline, only the absence
     of input.
  3. Log injection timestamp.
- Expected detection time. Alert "invoice_triage: no events in 10m during
  business hours" fires within 10-11 minutes. Target: detect in <= 11 minutes.
  If no such alert exists, the drill has already surfaced a runbook gap — log
  it and page the alert owner to add one before the next drill.
- Expected mitigation from runbook. Section 7 points to M-04: check webhook
  health, check Slack app subscription state, re-verify webhook URL if needed.
- Who should be paged. Primary on-call. Business owner notified at the
  10-minute mark because finance SLA (15 min to queue) is at risk.
- Pass/fail.
  - PASS if the absence-of-events alert fires in <= 11 min AND primary follows
    M-04 steps in order AND business owner is pinged.
  - FAIL if detection relies on the business owner noticing missing invoices.
  - FAIL if there is no alert for "input rate = 0 during business hours".
    (This is the most common hidden gap this injection exposes.)

#### Injection 3 — classify_intent returns invalid JSON on 20% of calls

- Pre-conditions.
  - Stub LLM adapter can inject malformed JSON responses on a configurable
    ratio of classify_intent calls.
  - LQ-03 (Loki query) is loaded and the log volume for `invoice_triage`
    `classify_intent` step is non-zero.
- Injection.
  1. Set `LLM_STUB_INVALID_JSON_RATIO=0.2` scoped to step `classify_intent`.
  2. Leave extract_fields untouched so the problem is localized.
  3. Log injection timestamp.
- Expected detection time. Alert "invoice_triage: invalid_json > 5% (10m)"
  fires within 10-12 minutes. Target: detect in <= 12 minutes.
- Expected mitigation from runbook. M-03: check whether the prompt changed
  in the last 24 hours. In this drill it has not, so the oncall should
  enable `strict_json_retry=true`. If drift persists above 20%, flip
  `fallback_to_human`.
- Who should be paged. Primary. Bundle owner (Ravi) looped in as subject
  matter expert within 20 minutes.
- Pass/fail.
  - PASS if oncall opens LQ-03 directly from the runbook link, identifies
    classify_intent as the sole offending step, enables strict_json_retry,
    and sees invalid_json rate drop below 5% within 10 minutes of the fix.
  - FAIL if oncall rolls back the bundle without checking the git log
    (over-eager rollback is a real failure mode).
  - FAIL if oncall cannot find LQ-03 and composes an ad-hoc log query.

### 2.4 Running the drill end to end

1. 09:00 — Pre-brief. Manager reads the opening ritual. Oncall confirms they
   have not opened the runbook in the last 24 hours (so the drill tests
   recall-under-pressure, not fresh-read recall).
2. 09:10 — Injection 1 starts.
3. 09:35 — Injection 1 ends; 10-minute debrief; capture timings.
4. 09:50 — Injection 2 starts.
5. 10:15 — Injection 2 ends; debrief.
6. 10:30 — Injection 3 starts.
7. 11:00 — Injection 3 ends; debrief.
8. 11:10 — Overall debrief. Every gap found becomes a runbook PR, authored
   before anybody leaves the room. The PR must merge the same day.

Artifacts produced by the drill:

- Timing sheet (per-injection: injection time, alert fire time, ack time,
  mitigation time, recovery time).
- Runbook diff (PR) addressing every gap.
- A dated line in the runbook footer: "Drilled 2026-12-10 by Maya L., observed
  by Dana O., gaps filed as PR #324."

## 3. Validation steps

Execute these checks before declaring the runbook production-ready.

1. Section completeness check. All eleven template sections are present and
   non-empty for the concrete workflow. No "TBD", no "see Slack."
2. Named-human check. `grep -i "team\|group\|alias\|@channel" runbook.md`
   returns zero hits in the Owners section. Every escalation slot names a
   person and includes a reachable handle plus a phone number.
3. First-response specificity check. Every row of the failure-modes table has
   at least one imperative sentence that an engineer can execute without
   asking another human. The word "investigate" alone is not an action.
4. Query-exists check. Every PromQL/Loki/SQL query in section 8 is copied
   into the actual dashboarding tool and returns data on a recent window.
   A referenced panel that does not exist is a FAIL.
5. Kill-switch dry run. In staging, pull the kill switch and verify
   `workflow_run_total` stops increasing within 2 minutes. Then re-enable.
6. Rollback dry run. In staging, run the rollback commands verbatim from
   section 10. Verify the pin changes and the next run uses the previous
   bundle. Then forward-fix back to current.
7. Drill run. Execute all three injections. Capture timings. Open PRs for
   every gap. Merge before close of business.
8. Post-incident template dogfood. Open a mock incident, paste the template,
   verify that filling in every field is possible with information available
   from logs and dashboards alone.
9. Access check. On-call rotation members can reach every system referenced:
   LaunchDarkly, Grafana, Loki, PagerDuty, the n8n UI, the LLM provider
   console (https://docs.anthropic.com/ and https://platform.openai.com/docs/
   for credentials/console entry points). Missing access is a FAIL even if
   the runbook is perfect.
10. Freshness clock. Runbook footer records last-drilled date. If > 45 days
    since last drill, the runbook is considered stale and the workflow is
    not promotable further.

## 4. Rubric and review checklist

| Criterion | Pass | Fail |
|-----------|------|------|
| Template completeness | All 11 sections present and non-empty for the concrete workflow. | Any section missing or stubbed. |
| Owner identification | A named human in escalation slot one with Slack handle and phone. | Team alias, @channel, or "the oncall rotation" with no name. |
| SLO/SLA concreteness | Numeric availability, latency, error rate, and error budget. | Prose like "highly available" or "low latency." |
| Failure-modes table | Each row has a specific first-response imperative tied to a mitigation. | Any row whose first-response is "see Slack", "ask the team", or "investigate." |
| Dashboards and queries | Panels named, URLs present, exact query text included and verified against the monitoring tool. | Panels referenced only by vibe ("the usual dashboard"). |
| Kill switch | Explicit mechanism (flag/UI/script), authorized roles, confirmation signal, and dry-run proof. | No kill switch, or "ask SRE to turn it off." |
| Rollback procedure | Exact commands, previous version pinned, rollback SLA numeric, dry-run proof. | Narrative-only rollback or "revert the PR." |
| Post-incident template | Present inline with every required field and references to mitigation ids. | Missing, or exists in another doc nobody opens. |
| Drill executed | All three injections run; timings captured; gaps filed same day. | Runbook authored but not drilled. |
| Dependency fallbacks | Each dependency has its own fallback stance written out. | Generic "retry with exponential backoff" or no fallback. |
| Freshness | Last-drilled date within the last 45 days, written in the footer. | No date, or > 45 days old. |
| Access verified | Every tool referenced is reachable by every rotation member. | Rotation member cannot log in to a referenced system. |

## 5. Common mistakes

1. **"See Slack for details" as the entire runbook.** Slack history disappears
   behind retention limits. A runbook that is a pointer to a chat is a
   pointer into a black hole. Every mitigation must be self-contained.
2. **Team-alias owner instead of a named person.** `@ap-team` paged at 02:14
   wakes up nobody because Slack group pages in many configurations do not
   actually ring phones. A named human with a phone number is non-negotiable
   in slot one; secondary and manager cover the diffusion problem.
3. **No kill switch, or a kill switch that nobody is authorized to pull.**
   If the only person who can halt the workflow is the author who is
   asleep, the kill switch does not exist. Authorize multiple roles and
   publish the list in the runbook.
4. **Runbook written but never drilled.** Un-drilled runbooks rot. Mitigation
   commands drift out of date. Dashboards get renamed. The only proof a
   runbook works is a dated drill log with timings.
5. **Mitigations use "investigate" as a verb.** "Investigate the issue" is
   not an action. Every mitigation step must be executable:
   "set concurrency to 5 with `scripts/set_concurrency.sh invoice_triage 5`."
6. **Alert for errors, no alert for silence.** Injection 2 is the canonical
   example: zero input is not an error state in most monitoring setups, so
   it goes undetected. Every input source needs an absence-of-events alert
   with a business-hours schedule.
7. **Rollback written as prose instead of commands.** "Revert to the previous
   bundle" is not a rollback procedure. The exact `scripts/pin_prod.sh`
   command, with the previous version string, is.
8. **Dashboards referenced but not verified.** Panels get renamed when
   dashboards are refactored. Every panel and every query in the runbook
   is copied into the tool during the validation step; broken references
   fail the review.
9. **Dependency fallback is "retry."** Retrying a provider that is
   rate-limiting you makes it worse (OWASP LLM-Top-10 and ATLAS note
   provider-exhaustion as an availability concern). Each dependency needs
   a thought-through fallback: fall through to human-review, write to DLQ,
   degrade to cached result, etc.
10. **Post-incident template lives in a different doc.** If the template is
    one click away, oncall skips it. Inline it at section 11 of the runbook.

## 6. References

- NIST AI Risk Management Framework — MANAGE function covers incident
  response and ongoing monitoring of AI systems in production.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- OWASP Top 10 for Large Language Model Applications — threat vocabulary
  for the failure-modes table (prompt injection, model DoS, supply-chain).
  <https://owasp.org/www-project-top-10-for-large-language-model-applications/>
- OWASP Machine Learning Security Top 10 — complementary ML-specific risks
  covered under the dependency and failure-mode sections.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- MITRE ATLAS — adversarial TTPs relevant to the kill-switch and detection
  sections (availability attacks, model evasion).
  <https://atlas.mitre.org/>
- Anthropic documentation — provider console, status, and model identifiers
  referenced in the worked example.
  <https://docs.anthropic.com/>
- OpenAI documentation — alternate-provider console reference for the
  access-check validation step.
  <https://platform.openai.com/docs/>
- n8n documentation — workflow activation/deactivation UI referenced in
  M-06 and in the kill-switch confirmation.
  <https://docs.n8n.io/>
