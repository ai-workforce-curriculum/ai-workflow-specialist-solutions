# Exercise 06 — OAuth, Webhook, and SaaS Connector Wiring Drill (Solution)

> Most "AI workflows" are 20% model call and 80% plumbing. This drill wires an event-driven
> Jira -> LLM -> Slack path end-to-end: OAuth at the edges, signed webhook at the trigger,
> structured output in the middle, idempotent write-back at the sink. The workflow specialist
> owns wiring and step logic; secret rotation and scope policy stay with Platform/Security
> and Governance, but the specialist has to apply both correctly.

## Overview

The AI Workflow Specialist rarely builds a connector from scratch — sanctioned workflow
platforms (n8n, Make, Zapier, Workato, Power Automate, Pipedream, Retool Workflows) ship
OAuth apps and webhook receivers already. What the specialist does own:

1. Picking the right trigger (webhook if the SaaS supports it; poll only as a fallback).
2. Requesting the narrowest OAuth scope set that makes the workflow function.
3. Verifying every inbound webhook signature before doing any work.
4. Making every write-back step idempotent so retries do not double-post.
5. Handling 401 / 403 / 429 / 5xx distinctly — a 401 is a consent problem, not a hot-retry.
6. Keeping tokens in the platform vault. Never in prompt context. Never in logs.

This solution walks through those decisions on the concrete scenario:
*"On new Jira ticket created (webhook) -> LLM classifies urgency and drafts a reply ->
post the draft as a Slack DM to the assignee."*

---

## 1. OAuth 2.0 primer for the workflow specialist

Reference: [RFC 6749](https://datatracker.ietf.org/doc/html/rfc6749).

### 1.1 Flow (authorization code, the only one you should use for SaaS connectors)

1. **Authorize URL** — platform redirects the admin to the SaaS auth page with
   `response_type=code`, `client_id`, `redirect_uri`, `scope`, `state` (CSRF).
2. **User consents** — SaaS shows the exact scopes being granted.
3. **Redirect with code** — SaaS redirects back to the platform's `redirect_uri` with `?code=...&state=...`.
4. **Token exchange** — platform POSTs `code`, `client_id`, `client_secret`, `redirect_uri` to the token endpoint and
   gets back `access_token`, `refresh_token`, `expires_in`, `scope`.
5. **Refresh** — before (or on) expiry, platform POSTs `grant_type=refresh_token` to get a new access token.
   Some providers rotate the refresh token on every refresh; store the new one.

### 1.2 What the specialist must get right

| Concern                | Correct behaviour                                                                   |
|------------------------|--------------------------------------------------------------------------------------|
| `client_secret`        | Lives only in the platform's encrypted vault. Never in workflow JSON, never logged.  |
| `access_token`         | Platform-managed. Referenced by connector ID, not pasted into step configs.          |
| `refresh_token`        | Encrypted at rest. Rotated on refresh if the provider rotates.                       |
| Scopes                 | Minimum viable. Request `read:jira-work`, not `read:jira-work read:jira-user admin`. |
| State parameter        | Verified on callback; mismatch -> reject.                                            |
| PKCE                   | Enabled when the platform supports it (required for public clients, good hygiene for confidential). |
| Scope upgrades         | Trigger a re-consent. Never silently widen.                                          |
| Tokens in prompt       | Never. Treat them like passwords. Pass them to connector steps, not to the LLM.      |

### 1.3 Scopes for this scenario (least privilege)

| Provider | Scope                      | Why                                                         |
|----------|----------------------------|-------------------------------------------------------------|
| Jira     | `read:jira-work`           | Read the ticket payload on webhook (summary, description).  |
| Jira     | `manage:jira-webhook`      | Register / rotate the inbound webhook.                      |
| Slack    | `chat:write`               | Post the drafted message.                                   |
| Slack    | `users:read`               | Resolve the Jira assignee email to a Slack user id.         |
| Slack    | `users:read.email` (opt)   | Only if resolving by email; skip if the mapping is external. |

What we explicitly do **not** request: `admin`, `write:jira-work`, `channels:read`,
`groups:read`, `chat:write.public`, `files:read`. Each unused scope is extra blast radius.

---

## 2. Webhook triggers vs polled triggers

| Dimension           | Webhook                                             | Poll                                                |
|---------------------|-----------------------------------------------------|-----------------------------------------------------|
| Latency             | Seconds                                             | Minutes (poll interval)                             |
| Cost                | Pay per event                                       | Pay per poll regardless of activity                 |
| Event ordering      | Provider pushes in order (usually)                  | You reconstruct order from timestamps / cursors     |
| Duplicates          | Provider may retry on non-2xx -> you need idempotency | You may re-see rows across windows -> you need idempotency |
| Backpressure        | You must 2xx fast and defer work async              | Natural — you control the pace                      |
| Fits when           | SaaS supports webhooks for the event you care about | SaaS has no webhook or signatures you cannot verify |

**Rule:** webhook if available and signed; poll only when webhooks do not exist
or cannot be verified. Document the choice in the workflow README.

For this scenario Jira Cloud exposes webhooks on `jira:issue_created`, so webhook wins.

---

## Implementation — Worked scenario: Jira new ticket -> LLM -> Slack DM

### 3.1 Wiring diagram

```mermaid
flowchart LR
    J[Jira Cloud<br/>issue_created webhook] -- signed POST --> R[Platform webhook receiver]
    R -- verify signature + replay guard --> Q[Internal queue / async step]
    Q --> C1[Connector: Jira<br/>fetch full issue w/ OAuth]
    C1 --> L[LLM step<br/>structured output:<br/>urgency + reason + draft_reply]
    L --> C2[Connector: Slack<br/>users.lookupByEmail]
    C2 --> P[Connector: Slack<br/>chat.postMessage<br/>idempotency guard]
    P --> O[Observability<br/>step traces + audit]
```

### 3.2 Step-by-step

1. **Register the Jira webhook** (one-time, via platform admin).
   - Endpoint: platform receiver URL, HTTPS only.
   - Event filter: `jira:issue_created`.
   - JQL filter: `project = SUPPORT` (keep scope tight).
   - Store signing secret (if provided) in platform vault.
   Confirm the current Jira Cloud webhook signing scheme at
   developer.atlassian.com/cloud/jira/platform/webhooks/ before wiring the verifier
   in section 4 — the signing scheme has changed between platform versions.
2. **Receive and verify** the inbound POST. Return 200 within ~3s.
3. **Enqueue** the event with a stable event id for idempotency.
4. **Fetch the issue** via the Jira connector using the stored OAuth token.
5. **LLM step** with structured output (see snippet 3).
6. **Resolve Slack user** by email (connector: `users.lookupByEmail`).
7. **Post Slack DM** via `chat.postMessage` with an idempotency guard keyed on
   `(jira_issue_id, step_version)`.
8. **Emit** step trace + audit record (who was DM'd, which prompt version, model id, token counts).

### 3.3 LLM step contract

```json
{
  "urgency": "P1 | P2 | P3 | P4",
  "reason": "string, 1-2 sentences",
  "draft_reply": "string, markdown, <= 800 chars, no PII beyond ticket summary"
}
```

Model choice: `claude-haiku-4-5` or `gpt-4o-mini` is sufficient for triage + short drafting.
Use `claude-sonnet-4-5` or `gpt-4o` only if drafting quality is insufficient in evals.

---

## 4. Webhook signature verification

Reference: [Slack — Verifying requests from Slack](https://api.slack.com/authentication/verifying-requests-from-slack).

Slack's scheme (canonical example because it is well documented and widely copied):

1. Read headers `X-Slack-Request-Timestamp` and `X-Slack-Signature`.
2. Reject if `|now - timestamp| > 300s` (replay window).
3. Compute `sig_basestring = f"v0:{timestamp}:{raw_body}"`.
4. Compute `my_sig = "v0=" + hmac_sha256(signing_secret, sig_basestring).hexdigest()`.
5. Compare with `hmac.compare_digest(my_sig, header_sig)` (constant-time).
6. On mismatch: respond `401`, log, do not retry, do not alert per-request.

### 4.1 Python: verify a Slack signature

```python
import hmac
import hashlib
import time

def verify_slack(signing_secret: str, timestamp: str, body: bytes, header_sig: str) -> bool:
    # 1. Replay window.
    try:
        ts = int(timestamp)
    except (TypeError, ValueError):
        return False
    if abs(time.time() - ts) > 60 * 5:
        return False

    # 2. HMAC-SHA256 over "v0:{ts}:{body}".
    basestring = b"v0:" + timestamp.encode("ascii") + b":" + body
    mac = hmac.new(signing_secret.encode("utf-8"), basestring, hashlib.sha256)
    expected = "v0=" + mac.hexdigest()

    # 3. Constant-time compare.
    return hmac.compare_digest(expected, header_sig or "")
```

Apply the same pattern to Jira (or any other provider) using *their* documented
basestring and digest algorithm. Never hand-roll with `==` string comparison.

### 4.2 Webhook security checklist

- [ ] Verify signature on **every** inbound call (not just the first).
- [ ] Enforce a timestamp replay window (<= 5 min).
- [ ] Deduplicate by event id or compute a content hash as an idempotency key.
- [ ] Return 2xx within ~3s; defer real work to an async worker / queue.
- [ ] On signature failure: respond 401, log one line, drop the event.
- [ ] Alert on **threshold** of signature failures (e.g. >10/min), never per-event.
- [ ] HTTPS-only receiver, cert pinned if the platform supports it.
- [ ] Rotate signing secrets with Platform; keep an overlap window during rotation.

---

## 5. OAuth security checklist (what the specialist must apply)

- [ ] **Scopes of least privilege** — the table in section 1.3 is the whole list; nothing more.
- [ ] **No tokens in prompts, logs, or workflow JSON exports.** Reference by connector id.
- [ ] **Refresh tokens encrypted at rest** in the platform vault (Platform owns this; verify it is true).
- [ ] **Rotation path tested** — trigger a manual rotation at least once; make sure the workflow recovers.
- [ ] **Revocation path tested** — revoke the token in the SaaS admin UI; the next workflow run should
      fail cleanly with a 401 and surface a re-consent prompt, not silently loop.
- [ ] **No scope upgrade without re-consent.** Widening scopes is a governance event.
- [ ] **PII classification first.** If the scoped resource contains personal data,
      file a DPIA before switching the connector on in production.
- [ ] **Approved-connector list.** Only connectors sanctioned by Security are usable;
      shadow connectors route through Governance.

### 5.1 Python: OAuth call with refresh on 401

```python
import httpx

class OAuthClient:
    def __init__(self, vault, connector_id: str, token_url: str, client_id: str, client_secret: str):
        self.vault = vault                       # platform secret-store adapter
        self.connector_id = connector_id
        self.token_url = token_url
        self.client_id = client_id
        self.client_secret = client_secret

    def _tokens(self) -> dict:
        return self.vault.get(self.connector_id)  # {"access_token", "refresh_token", "expires_at"}

    def _refresh(self) -> dict:
        t = self._tokens()
        r = httpx.post(
            self.token_url,
            data={
                "grant_type": "refresh_token",
                "refresh_token": t["refresh_token"],
                "client_id": self.client_id,
                "client_secret": self.client_secret,
            },
            timeout=10.0,
        )
        r.raise_for_status()
        new = r.json()
        # Some providers rotate refresh tokens; persist whatever came back.
        updated = {
            "access_token": new["access_token"],
            "refresh_token": new.get("refresh_token", t["refresh_token"]),
            "expires_at": new["expires_in"],  # convert to abs time in your real impl
        }
        self.vault.put(self.connector_id, updated)
        return updated

    def request(self, method: str, url: str, **kw) -> httpx.Response:
        tok = self._tokens()["access_token"]
        headers = {**kw.pop("headers", {}), "Authorization": f"Bearer {tok}"}
        resp = httpx.request(method, url, headers=headers, timeout=15.0, **kw)
        if resp.status_code == 401:
            # Single refresh attempt; a second 401 means consent is dead.
            tok = self._refresh()["access_token"]
            headers["Authorization"] = f"Bearer {tok}"
            resp = httpx.request(method, url, headers=headers, timeout=15.0, **kw)
            if resp.status_code == 401:
                raise PermissionError("re-consent required for connector " + self.connector_id)
        return resp
```

Key points:

- Exactly **one** refresh attempt per call. Two 401s in a row means the user revoked or the
  refresh token is dead; raise and route to the re-consent path.
- Always persist a rotated refresh token.
- Never log the token values. Log the connector id and the HTTP status only.

---

## 6. LLM step — structured output

```python
import json
import anthropic

client = anthropic.Anthropic()  # ANTHROPIC_API_KEY in platform vault, injected as env

SYSTEM = (
    "You are a support triage assistant. "
    "Given a Jira ticket, return STRICT JSON with keys: "
    "urgency (one of P1,P2,P3,P4), reason (<= 2 sentences), "
    "draft_reply (markdown, <= 800 chars, no apologies, no internal links). "
    "Do not include any text outside the JSON object."
)

def triage(summary: str, description: str) -> dict:
    msg = client.messages.create(
        model="claude-haiku-4-5",
        max_tokens=600,
        system=SYSTEM,
        messages=[{
            "role": "user",
            "content": f"SUMMARY:\n{summary}\n\nDESCRIPTION:\n{description}",
        }],
    )
    raw = msg.content[0].text
    data = json.loads(raw)             # fail loudly if the model drifts
    assert data["urgency"] in {"P1", "P2", "P3", "P4"}
    assert isinstance(data["draft_reply"], str) and len(data["draft_reply"]) <= 1200
    return data
```

Notes:

- `claude-haiku-4-5` is cheap and fast enough for triage; swap to `claude-sonnet-4-5`
  or `gpt-4o` only if an eval shows the draft quality is insufficient.
- Validate the schema. A malformed JSON from the model should fail the step and go to DLQ,
  not post garbage to Slack.
- Do **not** include the OAuth token or signing secret in the prompt. The LLM only sees the
  ticket body. Credentials move through the connector, not through the context.

---

## 7. Idempotency for the Slack write-back

The webhook may be re-delivered. The workflow engine may retry. Both can cause a duplicate
Slack DM, which is embarrassing and, for a P1, actively confusing.

**Pattern:** derive a deterministic idempotency key from inputs + step version, check a
small key-store before POSTing, and record success after.

```python
import hashlib
import httpx

def idempotency_key(jira_issue_id: str, step_version: str) -> str:
    h = hashlib.sha256()
    h.update(jira_issue_id.encode())
    h.update(b"|")
    h.update(step_version.encode())
    return "slack-dm:" + h.hexdigest()[:32]

def post_slack_dm(kv, token: str, user_id: str, text: str, jira_issue_id: str,
                  step_version: str = "v1") -> str:
    key = idempotency_key(jira_issue_id, step_version)
    existing = kv.get(key)
    if existing:
        return existing  # cached Slack ts; nothing to do

    resp = httpx.post(
        "https://slack.com/api/chat.postMessage",  # Slack chat.postMessage endpoint
        headers={"Authorization": f"Bearer {token}"},
        json={"channel": user_id, "text": text},
        timeout=10.0,
    )
    resp.raise_for_status()
    body = resp.json()
    if not body.get("ok"):
        raise RuntimeError(f"slack error: {body.get('error')}")

    ts = body["ts"]
    kv.set(key, ts, ttl_seconds=7 * 24 * 3600)
    return ts
```

Reference: [Slack chat.postMessage](https://api.slack.com/methods/chat.postMessage).

Why `step_version` is in the key: if you intentionally change the prompt or template
and want to re-send a corrected draft, bump the version. Otherwise the key is stable.

---

## 8. Error handling table

| Status / event            | Handling                                                                                       |
|---------------------------|------------------------------------------------------------------------------------------------|
| `200-299`                 | Success. Record idempotency key + audit row.                                                   |
| `400`                     | Client bug. Fail the step, DLQ. Do not retry.                                                  |
| `401`                     | Attempt **one** refresh. If still 401 -> re-consent flow. Never hot-retry past that.           |
| `403`                     | Scope insufficient or resource forbidden. Raise to connector owner / Governance. Do not retry. |
| `404`                     | Resource gone (ticket deleted, user deactivated). Fail the step soft; emit audit.              |
| `409`                     | Conflict. Treat as success if idempotency key already recorded; otherwise fail step.           |
| `429`                     | Exponential backoff honouring `Retry-After`. Cap total wait (e.g. 60s).                        |
| `5xx`                     | Bounded retry (3 attempts, jittered backoff). Alert on exhaustion.                             |
| Webhook signature fail    | Respond 401. Log one line. Alert only on threshold (e.g. >10/min).                             |
| Replay (stale timestamp)  | Respond 401. Log. Do not alert.                                                                |
| LLM schema validation fail| Fail the step, DLQ with raw model output. Do **not** forward to Slack.                         |
| LLM safety / refusal      | Fail step with an "LLM refused" reason code; escalate to human review.                         |

---

## 9. Governance overlay

The specialist is not the policy owner, but is accountable for applying policy correctly.

| Area                         | What the specialist does                                                      | Owner             |
|------------------------------|-------------------------------------------------------------------------------|-------------------|
| Data classification          | Looks up the resources reached via scopes; refuses to wire if classified above the connector's allowed level. | Data Governance   |
| DPIA                         | Files one when scopes grant access to personal data (ticket descriptions, email addresses). | Privacy / DPO     |
| Approved-connector list      | Only wires connectors already on the list; files an exception otherwise.      | Security          |
| Secret rotation              | Implements workflows that survive rotation; does not define rotation cadence. | Platform/Security |
| Scope upgrades               | Opens a governance ticket; never silently widens.                             | Governance        |
| Model + prompt version       | Pins model id and prompt version; records them in every audit row.            | AI Governance     |

Relevant external references for the governance conversation:

- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)
  (LLM05 Supply Chain, LLM06 Sensitive Information Disclosure, LLM08 Excessive Agency).
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework).

---

## Validation

- [ ] Jira webhook is registered with event filter `jira:issue_created` and a JQL project filter.
- [ ] Webhook receiver verifies signature + rejects timestamps older than 5 minutes.
- [ ] 2xx is returned within ~3s; real work runs asynchronously.
- [ ] OAuth scopes requested match the table in section 1.3 — no extras.
- [ ] `client_secret`, access tokens, and refresh tokens live in the platform vault; grep of the
      workflow export returns zero hits.
- [ ] LLM step enforces the JSON schema; a schema violation DLQs instead of posting to Slack.
- [ ] `post_slack_dm` returns the cached `ts` on replay — manual retry does not double-post.
- [ ] 401 triggers one refresh; a second 401 routes to re-consent, not an infinite loop.
- [ ] 429 honours `Retry-After` and caps total wait.
- [ ] Audit trail records: event id, connector ids, model id, prompt version, token counts, outcome.
- [ ] Revoking the Jira connector in the SaaS admin UI causes the next run to fail with a
      re-consent message rather than a silent hang.

---

## Rubric

| Criterion                                                                 | Weight |
|----------------------------------------------------------------------------|-------:|
| OAuth flow explained correctly + scopes-of-least-privilege applied         |    15% |
| Webhook vs poll trade-off articulated and justified for this scenario      |    10% |
| Signature verification is constant-time, has replay window, drops on fail  |    15% |
| LLM step enforces a structured-output schema and fails safely on drift     |    10% |
| Write-back step is idempotent on retry                                     |    15% |
| Error handling distinguishes 401 / 403 / 429 / 5xx with correct responses  |    10% |
| Tokens never leave the vault (no prompt, no log, no workflow JSON)         |    10% |
| Governance overlay: classification, DPIA, approved-connector list cited    |    10% |
| Observability: audit record includes model id + prompt version + event id  |     5% |

---

## Common mistakes

1. **Pasting the access token into a prompt or an HTTP step's visible config.**
   Treat tokens like passwords. They belong in the connector, not the context.
2. **Skipping signature verification "because we're behind a VPN."** Verify anyway. The
   receiver should refuse to do work on an unsigned payload.
3. **Requesting broad scopes "to future-proof."** Each unused scope is extra blast radius
   and blocks the governance review.
4. **Hot-retrying on 401.** A 401 is a consent problem; retrying it will not fix it and
   may lock the account. Refresh once, then re-consent.
5. **No idempotency on the Slack post.** Workflow retries + webhook re-delivery double-DM
   the assignee. Key on `(jira_issue_id, step_version)` and cache the result.
6. **Accepting the LLM's output verbatim.** Enforce the JSON schema; a drifted model can
   emit markdown with the token, extra keys, or a refusal. Validate before you post.
7. **Alerting on every signature failure.** You will burn out the on-call. Alert on a
   threshold; log everything.
8. **Treating webhook signing secrets as static.** Rotate them with Platform on a
   schedule and keep an overlap window so in-flight requests do not break.

---

## References

- OAuth 2.0 — [RFC 6749](https://datatracker.ietf.org/doc/html/rfc6749).
- OAuth 2.0 PKCE — [RFC 7636](https://datatracker.ietf.org/doc/html/rfc7636).
- Slack — [Verifying requests from Slack](https://api.slack.com/authentication/verifying-requests-from-slack).
- Slack — [chat.postMessage](https://api.slack.com/methods/chat.postMessage).
- Slack — [users.lookupByEmail](https://api.slack.com/methods/users.lookupByEmail).
- Jira Cloud — [Webhooks](https://developer.atlassian.com/cloud/jira/platform/webhooks/).
- Jira Cloud — [OAuth 2.0 (3LO) for apps](https://developer.atlassian.com/cloud/jira/platform/oauth-2-3lo-apps/).
- OWASP — [Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/).
- NIST — [AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework).
- Anthropic — [Messages API](https://docs.anthropic.com/en/api/messages).
- OpenAI — [Chat Completions API](https://platform.openai.com/docs/api-reference/chat).
