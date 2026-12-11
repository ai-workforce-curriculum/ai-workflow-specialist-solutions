# Exercise 03 — Scheduling and Trigger Pattern Selection (Solution)

## 1. Solution overview

A trigger is the contract between the outside world and your workflow. Pick the
wrong one and you either miss events, duplicate work, melt the LLM bill, or
produce silent failures no operator can reproduce. The job for this exercise is
two parts:

1. Build a decision table that forces a defensible choice across six trigger
   patterns, scored on freshness, back-pressure, idempotency, cost, and
   observability.
2. Implement ONE of those patterns end-to-end for a realistic AI workflow —
   recommended: Slack `message.channels` webhook into n8n, calling an LLM
   summariser and posting to a Zendesk ticket.

Non-goals in this exercise:

- Model selection (covered in mod-104).
- Prompt engineering (covered in mod-105).
- Secrets / IAM hardening (covered in mod-110 exercise-02 and mod-108).

Hard requirements the solution must satisfy:

- Every triggered run carries a propagated trace ID from edge to sink.
- Every triggered run is replay-safe: a replay with the same source event ID
  does not double-side-effect (no duplicate LLM call, no duplicate Zendesk
  comment, no duplicate Slack reply).
- Failures must be visible within one business minute at the operator surface,
  and recoverable without editing production state by hand.
- There is always a manual-rerun path for a single event, even on patterns
  that are nominally automatic.

Alignment with governance baselines:

- NIST AI RMF `MANAGE-2.3` / `MEASURE-2.7`: incident response and continuous
  monitoring of deployed AI. Triggers are the ingress — if you cannot see,
  pause, or replay them, you cannot MANAGE them.
- OWASP LLM Top 10 `LLM04 Model Denial of Service` and `LLM10 Unbounded
  Consumption`: back-pressure and dedup directly reduce exposure.
- MITRE ATLAS `AML.T0051 LLM Prompt Injection` and `AML.T0049 Exploit Public-
  Facing Application`: webhook ingress is attacker-reachable; signature
  verification and idempotency keep a replay attacker from amplifying cost or
  writes.
- OWASP ML Top 10 `ML06 AI Supply Chain Attacks`: a trigger that accepts any
  payload without schema validation is a supply-chain hole.

## 2. Worked answer and implementation

### 2.1 Decision table

Columns: Pattern | When to pick it | Data freshness | Back-pressure behavior |
Idempotency burden | Cost profile | Failure visibility | Platform support
example.

| Pattern | When to pick it | Data freshness | Back-pressure behavior | Idempotency burden | Cost profile | Failure visibility | Platform support example |
|---|---|---|---|---|---|---|---|
| Cron / time-based | Batch recompute, nightly digest, periodic eval, RAG reindex. Source has no push and freshness tolerance is >= schedule interval. | Interval-bounded (minute to day). Stale between runs. | None natural: a long run overlaps the next tick unless you enforce single-flight. | Low per tick, but each tick must be idempotent against the window it processes (use window boundaries as the dedup key). | Predictable: N runs/day * cost-per-run. Easy to budget. | Missed-tick detection needs a heartbeat / dead-man switch; otherwise silent. | n8n Schedule Trigger; Power Automate Recurrence; cron on the runner. |
| Event-driven webhook | SaaS source emits a push (Slack message, Salesforce record update, Zendesk ticket create, Stripe event) and freshness target is < 60 s. | Near real-time (sub-second to seconds). | Weak: the sender fires and forgets. You MUST buffer (queue in front of the handler) or you shed load under burst. | High: senders retry on 5xx and timeouts. Dedup on `event_id` is mandatory. | Pay per event. Burst-sensitive if LLM call is expensive. | Good: sender shows delivery status; your edge should log 2xx per event. | n8n Webhook node; Slack Events API; Zapier Webhooks; Power Automate HTTP trigger. |
| Message queue consumer | Decoupled fan-in from multiple producers, or when you need durable buffering, ordering, or replay. | Seconds. Bounded by consumer lag. | Natural: queue absorbs bursts; consumer pulls at its rate. Visibility timeout + DLQ built in. | Medium: at-least-once delivery is the default; dedup on message attribute or body hash. | Pay for broker + per-message; usually cheap vs. LLM cost. | Strong: queue depth, oldest-message-age, DLQ size are first-class metrics. | AWS SQS; Google Pub/Sub; Kafka; Azure Service Bus (conceptual — n8n consumes via a trigger node). |
| On-demand / manual | Human-in-the-loop operations, one-off reruns, canary tests, approvals. Freshness is operator-paced. | On click. | N/A — single invocation. | Low if the operator UI prevents double-click (submit lock + client-side nonce). | Pay per click. Usually negligible. | Excellent: the operator sees the result directly; attach the run ID to the button. | n8n Manual Trigger; Zapier "Run Zap" button; Power Automate "Instant cloud flow". |
| Polling | Last resort: source has no webhook, no queue, and no CDC. Also used as a belt-and-suspenders catch-up for webhooks. | Interval-bounded; same tradeoff as cron plus API quota. | Poor: you pay quota whether or not there is new data; bursts in source become bursts in handler on the next poll. | High: you must track a cursor (last-seen ID or timestamp) and dedup on it; cursor loss causes replay storms. | Quota-heavy on the source API; often the dominant cost. | Mediocre: a stuck cursor looks like "no new data"; needs a cursor-age alarm. | n8n Schedule + HTTP Request; Zapier polling trigger; Power Automate "When an item is created" on sources without push. |
| CDC / database trigger | You own the database and the workflow is a reaction to a row change; or you consume a CDC stream (Debezium, DMS). | Seconds to sub-second. | Natural when fronted by a log/stream; weak when using raw DB triggers (synchronous). | Medium: dedup on `(table, pk, lsn)` or the CDC offset. | Pay for CDC infra; per-row cost is low. | Strong when streamed to Kafka/Pub/Sub; weak when it's just a Postgres trigger function. | Debezium -> Kafka -> n8n consumer; Supabase Realtime; n8n Postgres Trigger node. |

Tie-breakers when two patterns look equal:

1. If the source already emits a webhook, prefer webhook over polling always.
2. If the LLM step costs > $0.01 per call, prefer a queued consumer over a
   raw webhook handler so you can rate-limit and dedup before paying.
3. If the workflow writes to a system of record, idempotency burden is the
   deciding axis — pick the pattern where dedup is cheapest to prove.
4. If freshness tolerance is > the cheapest poll interval allowed by the
   source's quota, cron/polling wins on cost.

### 2.2 Chosen pattern — Slack message webhook into n8n

Scenario: a Slack channel `#support-triage` receives customer messages.
Workflow must (a) classify, (b) draft a reply with an LLM, (c) attach the
draft as an internal note to the matching Zendesk ticket, (d) react on the
Slack message with an emoji to show status.

Why webhook: Slack Events API pushes on new messages, freshness target is
< 30 s, and Slack retries on non-2xx which makes dedup mandatory. Polling
Slack's `conversations.history` would burn quota and miss edits.

Architecture:

```
Slack Events API
    -> n8n Webhook node (edge: verify signature, dedup, 200 fast)
        -> SQS-style queue (n8n Queue mode / Redis) [buffer + retries]
            -> Worker flow (classify + LLM + Zendesk write + Slack react)
                -> DLQ on N failed attempts
```

### 2.3 n8n trigger configuration

Exported, minimum viable trigger node. The edge flow does three things and
nothing else: verify the Slack signature, write the raw event to the queue
with a trace ID, respond `200 {"ok":true}` within Slack's 3-second budget.

```json
{
  "name": "slack-events-edge",
  "nodes": [
    {
      "parameters": {
        "httpMethod": "POST",
        "path": "slack/events",
        "responseMode": "responseNode",
        "options": {
          "rawBody": true,
          "allowedOrigins": "https://slack.com"
        }
      },
      "name": "Slack Webhook",
      "type": "n8n-nodes-base.webhook",
      "typeVersion": 1,
      "position": [240, 300],
      "webhookId": "slack-events-prod"
    },
    {
      "parameters": {
        "functionCode": "const crypto = require('crypto');\nconst ts = $input.first().headers['x-slack-request-timestamp'];\nconst sig = $input.first().headers['x-slack-signature'];\nconst body = $input.first().body.toString('utf8');\nif (Math.abs(Date.now()/1000 - Number(ts)) > 60*5) {\n  throw new Error('stale_slack_request');\n}\nconst base = `v0:${ts}:${body}`;\nconst mac = 'v0=' + crypto.createHmac('sha256', $env.SLACK_SIGNING_SECRET).update(base).digest('hex');\nif (!crypto.timingSafeEqual(Buffer.from(mac), Buffer.from(sig))) {\n  throw new Error('bad_slack_signature');\n}\nconst evt = JSON.parse(body);\nif (evt.type === 'url_verification') {\n  return [{ json: { challenge: evt.challenge, _respond: true } }];\n}\nconst traceId = $input.first().headers['x-trace-id'] || crypto.randomUUID();\nreturn [{ json: { trace_id: traceId, event_id: evt.event_id, event_time: evt.event_time, team_id: evt.team_id, event: evt.event } }];"
      },
      "name": "Verify + Normalize",
      "type": "n8n-nodes-base.function",
      "typeVersion": 1,
      "position": [480, 300]
    },
    {
      "parameters": {
        "operation": "sendMessage",
        "queue": "slack-events-prod",
        "message": "={{ JSON.stringify($json) }}",
        "options": {
          "messageAttributes": {
            "trace_id": "={{ $json.trace_id }}",
            "event_id": "={{ $json.event_id }}",
            "source": "slack"
          }
        }
      },
      "name": "Enqueue",
      "type": "n8n-nodes-base.awsSqs",
      "typeVersion": 1,
      "position": [720, 300]
    },
    {
      "parameters": {
        "respondWith": "json",
        "responseBody": "={{ { ok: true, trace_id: $json.trace_id } }}"
      },
      "name": "200 OK",
      "type": "n8n-nodes-base.respondToWebhook",
      "typeVersion": 1,
      "position": [960, 300]
    }
  ],
  "connections": {
    "Slack Webhook": { "main": [[{ "node": "Verify + Normalize", "type": "main", "index": 0 }]] },
    "Verify + Normalize": { "main": [[{ "node": "Enqueue", "type": "main", "index": 0 }]] },
    "Enqueue": { "main": [[{ "node": "200 OK", "type": "main", "index": 0 }]] }
  }
}
```

Operational constraints encoded in the config:

- `rawBody: true` — HMAC requires the exact bytes Slack signed.
- 5-minute timestamp window rejects replay attacks using a stale captured
  request.
- The 200 response is emitted after enqueue, not after the LLM call, so
  Slack does not time out and retry (Slack's retry triples the load within
  seconds).

### 2.4 Idempotency scheme

Contract: for the same `event_id`, the worker performs the side-effecting
steps exactly once over the TTL window. A second delivery is acknowledged
but short-circuits.

Design:

- Dedup key = `slack:{team_id}:{event_id}`.
- TTL = 24 h. Slack retries up to 3 times within ~1 hour, so 24 h is a
  generous safety margin that also absorbs operator-driven replays.
- Store = Redis `SET key value NX EX 86400`. If `NX` returns null, we have
  seen this event; emit a structured `duplicate_event` log and exit.
- The dedup record also holds the first `trace_id` so duplicate logs can
  cross-reference the original run.

n8n Function node snippet (runs as the first step of the worker flow):

```javascript
// Worker: dedup gate
const redis = $getWorkflowStaticData('global').redis; // injected client
const key = `slack:${$json.team_id}:${$json.event_id}`;
const stored = await redis.set(key, JSON.stringify({
  trace_id: $json.trace_id,
  first_seen: new Date().toISOString()
}), 'NX', 'EX', 86400);

if (stored === null) {
  const prior = JSON.parse(await redis.get(key));
  return [{
    json: {
      duplicate: true,
      original_trace_id: prior.trace_id,
      current_trace_id: $json.trace_id,
      event_id: $json.event_id
    }
  }];
}
return [{ json: { ...$json, duplicate: false } }];
```

Write-side idempotency for the Zendesk step: pass the dedup key as the
`external_id` on the ticket comment create call, so even if Redis is wiped
the downstream system rejects a duplicate.

### 2.5 Back-pressure and retry

Queue sits between the edge and the worker. The edge never does the LLM
call. Retry policy is applied at the worker, not at Slack.

```yaml
queue:
  name: slack-events-prod
  type: sqs            # or Pub/Sub, Redis Streams; same semantics
  visibility_timeout_s: 120
  max_in_flight: 20     # cap concurrent LLM calls; tune to provider rate limit
  message_retention_s: 1209600   # 14 days, matches DLQ forensic window

retry:
  max_attempts: 5
  backoff:
    strategy: exponential
    base_ms: 2000
    cap_ms: 60000
    jitter: full        # uniform(0, min(cap, base * 2^attempt))
  retry_on:
    - http_5xx
    - rate_limited_429
    - provider_timeout
    - transient_network_error
  do_not_retry_on:
    - http_4xx_except_429
    - schema_validation_error
    - bad_slack_signature

dead_letter:
  queue: slack-events-prod-dlq
  move_after_attempts: 5
  alert:
    on_first_message: true          # page on any DLQ entry
    sustained_rate_per_min: 1       # any DLQ growth is an incident
```

Rate-limiting pattern: the worker consults a token bucket (e.g. Redis
`INCR` with a per-minute key) keyed on the LLM provider. If the bucket is
empty, the worker throws a `rate_limited_429` and the message returns to
the queue after `visibility_timeout_s`. This converts provider pressure
into queue depth instead of failed messages.

### 2.6 Observability

Trace-ID propagation:

- Generated at the edge if the caller did not supply `X-Trace-Id`.
- Carried as an SQS message attribute (so you can see it without decoding
  the body), as a top-level JSON field in every log line, and as a header
  on every outbound HTTP call (`X-Trace-Id` to Zendesk, to the LLM gateway,
  and back to Slack via `metadata.event_payload`).

Structured log schema (one line per log, JSON):

```json
{
  "ts": "2026-12-10T14:03:11.482Z",
  "level": "info",
  "svc": "n8n-worker",
  "flow": "slack-triage",
  "node": "zendesk-create-comment",
  "trace_id": "6f3a9c4e-...",
  "event_id": "Ev08X...",
  "team_id": "T0...",
  "attempt": 1,
  "duration_ms": 842,
  "outcome": "ok",
  "llm_tokens_in": 1104,
  "llm_tokens_out": 213,
  "llm_cost_usd": 0.0041
}
```

Alert thresholds (tune to your traffic; baseline targets):

| Signal | Threshold | Action |
|---|---|---|
| Edge 5xx rate | > 0.5% over 5 min | Page on-call; Slack will retry and amplify. |
| Edge p95 latency | > 1500 ms over 5 min | Warn; Slack hard-times-out at 3 s. |
| Queue oldest-message-age | > 300 s | Warn; investigate consumer lag. |
| DLQ depth | >= 1 | Page; replay or quarantine. |
| Duplicate rate | > 5% of inbound | Warn; indicates retry storm or dedup TTL misconfigured. |
| LLM cost / hour | > 2x 7-day rolling baseline | Page; possible prompt-injection amplification (ATLAS AML.T0051). |

### 2.7 Manual-rerun path

Operators must be able to replay a single event without SSHing anywhere.
Provide an n8n Manual Trigger flow that accepts `event_id` as input,
re-fetches the Slack message via `conversations.replies` (or reads the
queued raw payload from an S3 archive), clears the dedup key, and injects
into the worker queue with a fresh `trace_id` tagged `replay_of=<orig>`.

Guardrails on the replay flow:

- Requires operator SSO; no shared secret.
- Logs every replay with the operator identity.
- Refuses to clear a dedup key younger than 60 seconds (prevents racing a
  live delivery).

## 3. Validation steps

Follow in order. Each step has a precise pass condition.

1. Signature verification.

   ```bash
   # Send a payload with a wrong signature. Edge must reject with 401.
   curl -sS -o /dev/null -w "%{http_code}\n" \
     -H 'X-Slack-Request-Timestamp: '$(date +%s) \
     -H 'X-Slack-Signature: v0=deadbeef' \
     -H 'Content-Type: application/json' \
     -d '{"type":"event_callback","event_id":"Ev_test_bad","event":{"type":"message","text":"hi"}}' \
     https://n8n.example.com/webhook/slack/events
   ```

   Pass: HTTP 401 (or 500 from the Function node), no queue message, one
   `bad_slack_signature` log line.

2. Happy path.

   Post a signed test event with a fresh `event_id`. Pass: HTTP 200 within
   1.5 s, one queue message, one worker run, one Zendesk internal note,
   one Slack reaction, one `outcome=ok` log with a non-null `trace_id`.

3. Replay / dedup.

   Re-post the exact same signed payload (same `event_id`). Pass: HTTP
   200, one queue message, worker run emits `duplicate_event` log with
   `original_trace_id` matching run 2, no Zendesk comment created, no new
   Slack reaction.

4. Back-pressure.

   Fire 200 distinct events in 10 s. Pass: all 200 return 200 at the
   edge within 3 s each, queue depth spikes then drains, no 5xx at the
   edge, worker concurrency capped at `max_in_flight`.

5. Retry + DLQ.

   Inject a failure: temporarily point the Zendesk credential at a bad
   token so the Zendesk node returns 401 (which we DO retry only if the
   policy says so — update the policy to retry 401 for this test, OR
   simulate a 500). Send one event. Pass: 5 attempts observed in logs
   with exponential delays ~2 s, 4 s, 8 s, 16 s, 32 s (+ jitter); after
   attempt 5, message appears in `slack-events-prod-dlq`; an alert fires
   on the first DLQ message.

6. Manual rerun.

   From the Manual Trigger flow, replay the failed event. Pass: dedup
   key cleared, new `trace_id` emitted with `replay_of` set, worker
   succeeds end-to-end, DLQ depth returns to 0.

7. Trace propagation.

   Grep the logs for a single `trace_id` from step 2. Pass: at least one
   log line from each of `edge`, `worker`, `llm-gateway`, `zendesk`,
   `slack-react`; the same `trace_id` appears on the Zendesk comment's
   `external_id`.

8. Cost guardrail.

   Confirm the LLM cost / hour alert exists and is wired to pager. Pass:
   test alert resolves within SLA, dashboard shows the `llm_cost_usd`
   series populated.

## 4. Rubric and review checklist

| Criterion | Pass | Fail |
|---|---|---|
| Decision table covers all six patterns with all eight columns, concrete answers | Each row names a real support example and a specific tradeoff per column | Marketing phrases, "it depends", missing columns |
| Pattern choice is justified against freshness, cost, and dedup burden | At least three sentences of tradeoff reasoning naming the alternatives considered | "Webhook is modern" or similar hand-wave |
| Trigger config is executable, not pseudocode | Config loads into n8n (or equivalent) without edits beyond env vars | Snippets with `...` elisions in load-bearing fields |
| Signature / auth verification on the edge | HMAC check with timing-safe compare and timestamp window | Signature field read but not verified, or verified without timestamp check |
| Idempotency key and TTL specified | Key format, store, TTL, and NX semantics all shown; write-side has `external_id` or equivalent | "We dedup somehow" or TTL unspecified |
| Back-pressure via durable queue between edge and worker | Queue named, visibility timeout and max-in-flight set | Edge calls LLM directly |
| Retry policy with explicit numbers | Max attempts, base, cap, jitter, retryable vs. non-retryable classes | "Retry a few times" |
| Dead-letter queue + alert on first message | DLQ named, move-after N, page on first message | DLQ mentioned but no alert |
| Trace ID generated or honored at edge and propagated to every downstream call | Trace ID appears in logs at edge, worker, LLM, sink | Trace only logged locally |
| Manual-rerun path exists with operator audit | Manual trigger documented, SSO required, replay tagged `replay_of` | No way to replay a single event |
| Validation covers signature, dedup, back-pressure, DLQ, replay, trace, cost | All seven checks present with concrete pass conditions | Smoke test is "it runs" |

## 5. Common mistakes

1. Cron-ing something that should be event-driven. If the source emits a
   webhook, do not poll on a schedule — you will miss edits, double-process
   on cursor resets, and burn source-API quota. Cron is correct only when
   freshness tolerance exceeds the schedule interval and the source has no
   push option.
2. No idempotency key. Slack retries on any non-2xx and on timeouts.
   Without `event_id`-based dedup you will create duplicate Zendesk
   comments, duplicate Slack replies, and duplicate LLM spend during any
   edge blip. A dedup key alone is also not enough — the write to the sink
   must carry it through as `external_id` or equivalent so the sink is the
   last line of defence.
3. No dead-letter queue. A worker that retries forever is indistinguishable
   from a worker that silently drops. Without a DLQ and an alert on its
   first message, a bad credential or a schema change is invisible until a
   user complains.
4. No manual-rerun path. Teams build automatic triggers and then edit
   production state by hand when one event fails. Replay must be a
   first-class flow, SSO-gated, audit-logged, with `replay_of` tagging so
   downstream systems can see the lineage.
5. Doing the LLM call inside the webhook handler. Slack times out at ~3 s.
   A synchronous LLM call blows the budget on the first slow response and
   Slack retries, tripling cost. The edge must enqueue and 200 within the
   SLA; the worker does the expensive work.
6. Missing HMAC timestamp window. Verifying the signature but not the
   timestamp lets an attacker replay a captured request indefinitely,
   exploiting your LLM budget (OWASP LLM10, ATLAS AML.T0051 amplification
   path).
7. Trace ID generated per node instead of per event. If every node mints
   its own correlation ID you cannot stitch a single request across the
   edge, worker, LLM, and sink. Generate once at the edge, propagate
   everywhere, log everywhere.
8. Retrying 4xx. Non-429 4xx responses mean the request is wrong, not that
   the sink is sad. Retrying them burns cost and delays the DLQ signal
   that would have told you about the schema break.

## 6. References

- NIST AI Risk Management Framework — https://www.nist.gov/itl/ai-risk-management-framework
  (MANAGE-2.3 incident response; MEASURE-2.7 continuous monitoring apply
  directly to trigger ingress and DLQ handling.)
- OWASP Top 10 for LLM Applications — https://owasp.org/www-project-top-10-for-large-language-model-applications/
  (LLM04 Model Denial of Service and LLM10 Unbounded Consumption motivate
  back-pressure, dedup, and cost guardrails on event-driven triggers.)
- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
  (ML06 AI Supply Chain Attacks: schema-validate every trigger payload
  before it reaches the model.)
- MITRE ATLAS — https://atlas.mitre.org/
  (AML.T0049 Exploit Public-Facing Application and AML.T0051 LLM Prompt
  Injection: webhook ingress is attacker-reachable; signature verification,
  timestamp windows, and idempotency reduce amplification.)
- n8n documentation — https://docs.n8n.io/
  (Webhook node, Schedule Trigger, queue mode, Function node.)
- Slack API documentation — https://api.slack.com/
  (Events API, request signing, retry semantics.)
- Zapier documentation — https://zapier.com/docs
  (Polling vs. instant triggers, Webhooks by Zapier.)
- Microsoft Power Automate documentation — https://learn.microsoft.com/en-us/power-automate/
  (Instant, scheduled, and automated cloud flow trigger taxonomy.)

<!-- needs-research: exact current Slack Events API retry count and backoff schedule; treat the "~3 retries within 1 hour" figure as approximate until re-verified against api.slack.com. -->
<!-- needs-research: n8n queue-mode exact concurrency knobs for the worker flow in the deployed version; map max_in_flight to the correct env var (EXECUTIONS_MODE / N8N_CONCURRENCY_* ) at implementation time. -->
