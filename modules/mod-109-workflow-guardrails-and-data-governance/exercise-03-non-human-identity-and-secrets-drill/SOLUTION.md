# Exercise 03 — Non-Human Identity and Secrets Drill (Solution)

> Reference solution: a non-human-identity (NHI) inventory template, a least-privilege checklist, a secrets-hygiene checklist, a routing table (specialist vs. Security vs. Platform vs. IAM), a worked three-identity example, and a five-case failure drill tied to OWASP LLM Top 10 categories LLM06 (Excessive Agency) and LLM03 (Supply Chain).

## Solution overview

An AI workflow step rarely runs as a human. It runs as a **non-human identity** — a service principal, workload identity, OAuth client, bot, or API key — calling an LLM provider, a CRM, a vector store, a Slack workspace, an object store. The specialist does not provision these identities and does not store secrets; they **specify** the identity posture for the step (which identities, with which scope, with which lifetime, rotated how) and route the provisioning to Security, Platform, and IAM. This solution gives the inventory template and the checklists that make that specification routable.

## Worked answer

### 1. Primer — the NHI families

| Family | Example | Typical lifetime | Rotation model | Risk profile |
|---|---|---|---|---|
| Workload identity (federated) | AWS IAM role via OIDC, GCP workload identity federation, Azure managed identity | short-lived token (minutes–hours) | automatic via trust relationship | lowest-risk default |
| Cloud service account | GCP service account, AWS IAM user | long-lived unless federated | manual or scheduled rotation | risky if static keys are issued |
| OAuth client credentials | Slack bot, Microsoft Graph, third-party SaaS | token short-lived; client secret long-lived | rotate client secret on cadence | medium — scope is the main lever |
| API keys / PATs | LLM provider key, GitHub PAT, vendor API key | long-lived unless manually bounded | manual rotation; some vendors expose scoped keys | highest leak surface |
| Machine user (shared "automation" user) | human-shaped account used by scripts | indefinite | rarely rotated | high — treat as anti-pattern |
| Kubernetes service account token | in-cluster SA bound to a workload | projected / short-lived | automatic | low if projected; higher if legacy static |

Rule of thumb for an AI workflow step: **prefer federated workload identity > scoped OAuth > scoped API key > static service-account key**. Shared machine users are anti-patterns; flag them to Security.

### 2. NHI inventory (template)

One row per identity the workflow step holds or uses. Do not list secret **values** — only where they live.

| # | Identity name | Purpose | Permissions (scopes / roles) | Issuer | Auth mode | Lifetime | Rotation cadence | Revocation path | Owner | Secret manager location (label only) | Injection method |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | crm-reader-{env} | read ticket records for the step | CRM `ticket.read` only | CRM IdP | OAuth client credentials | token 1h | client secret rotated 90d | revoke client in CRM admin | Specialist + IAM | vault://ai-workflows/crm-reader-{env}/client-secret | env var at step runtime |
| 2 | llm-provider-{env} | call LLM provider API | provider project scope `completion.write`, no fine-tune | LLM provider | API key | indefinite | 90d rotation; immediate on incident | provider dashboard revoke | Specialist + IAM | vault://ai-workflows/llm-provider-{env}/api-key | env var at step runtime |
| 3 | slack-notify-{env} | post to #ops-ai channel | Slack scope `chat:write` on single channel | Slack workspace admin | OAuth bot token | per-workspace rotation | 180d | Slack workspace revoke | Specialist + IAM | vault://ai-workflows/slack-notify-{env}/bot-token | env var at step runtime |
| 4 | artifact-writer-{env} | write run artefacts to object store | object-store `PutObject` on prefix `ai-workflows/<name>/*` only | cloud IdP | workload identity (federated OIDC) | token 1h | n/a (federated) | revoke trust binding | Platform | — | SDK auto-fetched token |

**Rule.** One identity per step purpose. Do not reuse `crm-reader` to also write back; do not reuse `llm-provider` across workflows. Shared identities make blast radius and rotation indefensible.

### 3. Least-privilege checklist

Walk this per identity before it is provisioned.

- [ ] **One identity per step purpose.** No shared service accounts across workflows or across environments.
- [ ] **Minimum resource scope.** Scoped to specific resource (ARN / project / channel / prefix / repository) — not wildcards.
- [ ] **Minimum action scope.** Read vs. write split. If the step only reads, the identity cannot write. If it writes to one prefix, the identity cannot write to others.
- [ ] **Time-bound where supported.** Short-lived federated tokens; API keys with expiry; OAuth tokens via refresh.
- [ ] **Per-environment separation.** `*-dev`, `*-stage`, `*-prod` are distinct identities with distinct scopes and distinct secrets.
- [ ] **Audit logging on.** Provider / cloud / SaaS audit log is enabled, retained per Gate 9 policy, and searchable by identity name.
- [ ] **Named owner on the inventory.** Not a person — a queue. People rotate.
- [ ] **Revocation path verified.** The "how do we kill this identity" step is documented and has been test-run (dry run) in dev.

### 4. Secrets-hygiene checklist

Secrets are what gets leaked. The checklist is short and absolute.

- [ ] **No secrets in code.** No API keys committed to the repo.
- [ ] **No secrets in prompts.** Secrets are not substituted into model context or tool-call arguments.
- [ ] **No secrets in logs or traces.** Log redactors cover known secret shapes (provider key prefixes, OAuth tokens, PEM headers); trace frameworks mask credentials.
- [ ] **No secrets in env files committed anywhere.** `.env`, `.envrc`, `local.settings.json` are gitignored and template-only versions live in the repo.
- [ ] **Secret manager is the source of truth.** Vault / Secret Manager / Key Vault / SSM Parameter Store with KMS; broker injects at runtime.
- [ ] **Rotation automated.** Rotation job exists and runs; its last-run timestamp is visible.
- [ ] **Break-glass procedure.** A documented path for "we think this leaked" — revoke, rotate, audit the window.
- [ ] **Leak detection.** Pre-commit secret scanner on every repo. CI secret scanner on every PR. Vendor-side "secret found in public repo" alerts enabled where offered.
- [ ] **Short-lived preferred.** Where federation or short-lived tokens are available, they are used. Static long-lived keys require a written justification.

### 5. Routing table

| Step | Specialist | Security | Platform | IAM |
|---|---|---|---|---|
| Author NHI inventory (section 2) | **owns** | reviews scopes | — | — |
| Author least-privilege request (section 3) | **owns** | approves | — | — |
| Provision identity in the IdP / cloud / SaaS | — | — | **owns** | — |
| Create secret manager entry; wire broker | — | — | **owns** | — |
| Approve human access to rotate | — | reviews | — | **owns** |
| Enable audit logging + retention | — | reviews | **owns** | — |
| Run rotation jobs | — | — | **owns** | — |
| Incident response on suspected leak | — | **owns** | supports | supports |
| Change scope of an existing identity | **requests** | approves | **applies** | approves |

The specialist writes the inventory and the scope request. The specialist does **not** hold the secret, provision the identity, or run the rotator.

### 6. Worked example — nightly support-summary workflow

**Shape.** A nightly workflow reads yesterday's tickets from the CRM via OAuth client credentials, calls an LLM provider to summarise, posts a digest to Slack, and writes the raw artefact (tickets summarised + output summary) to object storage.

**Identities.** Four, as in the inventory in §2.

**Permission scopes (concrete).**

- `crm-reader-prod`: CRM OAuth client, scope `ticket.read` only. No `ticket.write`, no `account.read`. Restricted to the ticket queue used by the workflow.
- `llm-provider-prod`: provider API key scoped to the workflow's project in the provider dashboard; `completion.write`; fine-tuning disabled; rate limit set to the workflow's budget (ties to Gate 8 Cost).
- `slack-notify-prod`: Slack bot token, scope `chat:write` only, installed on one channel `#ai-support-digest`. Not `chat:write.public`; not `files:write`; not `channels:read`.
- `artifact-writer-prod`: cloud workload identity federated via OIDC. IAM role permits `PutObject` on `s3://acme-ai/ai-workflows/support-summary/prod/*` only. No `GetObject`. No wildcard.

**Rotation plan.**

- OAuth client secret (CRM): 90 days, automated; next rotation date tracked on the rollout plan.
- LLM provider API key: 90 days, automated.
- Slack bot token: 180 days, automated via Slack rotation API.
- Federated workload identity: n/a; short-lived token refresh on every run.

**Revocation plan.**

- CRM client: revoke in CRM admin + rotate client secret in vault.
- LLM provider key: revoke in provider dashboard + rotate.
- Slack bot: uninstall workspace integration; redeploy with new token.
- Federated identity: break the OIDC trust relationship; subsequent token requests fail.

**Logging and audit.** Each identity's use is logged in the respective provider (CloudTrail / provider audit log / Slack audit log / CRM admin log). All four logs flow to the same SIEM destination with retention per Gate 9.

**Human access.** Nobody holds these secrets. Rotation runs as a Platform job. Break-glass access to the vault entries is behind IAM groups with MFA and is logged.

### 7. Failure drill (five concrete failure modes and the mitigation)

| # | Failure mode | What happened (illustrative) | Mitigation |
|---|---|---|---|
| 1 | API key in logs | Provider key leaked into a trace export because the trace framework captured HTTP headers raw | Add key-shape redactor to the trace pipeline; rotate key immediately; search log store for the shape across retention window |
| 2 | Over-scoped role | `artifact-writer` role had `s3:*` on the entire bucket and a dev run overwrote production artefacts | Scope IAM role to a prefix and to `PutObject` only; add object-lock or versioning; incident review with IAM |
| 3 | Expired secret, no rotation | OAuth client secret expired at 180 days with no rotation job; workflow silently started failing at 2 a.m. | Add rotation job; alert on expiry < 14 days; health check on step start that pre-fetches a token |
| 4 | Shared service account across workflows | One `ai-automation-user` used by three workflows; revoking one took the other two down | Split into per-workflow identities; schedule migration; add an invariant check to CI that forbids reusing an identity label across workflow configs |
| 5 | Long-lived PAT in CI | Developer PAT with repo-admin scope stored in CI secret; developer left the team | Replace with GitHub Actions OIDC trust to a workload identity; purge the PAT; audit PAT inventory org-wide |

### 8. OWASP LLM Top 10 tie

| Control in this exercise | OWASP LLM Top 10 category covered |
|---|---|
| Per-step identity, minimum action scope | **LLM06 Excessive Agency** — reduces what tools the agent/step can do |
| Provider API key rotation, leak detection | **LLM03 Supply Chain** — compromised provider credentials are a supply-chain incident |
| Federated short-lived tokens over static keys | **LLM06** and **LLM03** — reduces leak impact and time-to-expiry |
| No secrets in prompts / tool-call arguments | **LLM02 Sensitive Information Disclosure** (where credentials count as sensitive data) |

## Implementation

To take the NHI inventory, checklists, and routing table from paper into a running workflow:

1. **Author the inventory (section 2) one row per identity per environment.** Do not list secret values; only the secret-manager path and the injection method.
2. **Walk the least-privilege checklist (section 3) per identity before provisioning.** One identity per step purpose; resource and action scopes; audit logging on; named owner queue; revocation path verified in dev.
3. **Walk the secrets-hygiene checklist (section 4) across the repo, CI, trace exports, and env files.** Rotate anything the scanner finds; fix the shape of the redactor if needed.
4. **File the scope request with Platform + IAM** per the routing table (section 5). The specialist writes the request; Platform provisions; Security approves; IAM manages human access to rotate.
5. **Wire the secret broker.** Vault / Secret Manager path injects at runtime; no fallback env var hard-coded; no key in the image.
6. **Schedule rotation.** Every long-lived credential has an automated rotation job and a last-run timestamp; alert on expiry < 14 days.
7. **Dry-run the revocation path** for one identity in dev; confirm the step fails closed and alerts fire. Treat this as a rollout gate, not a nice-to-have.
8. **Attach the inventory and checklists to the Gate 4 (Security) ticket.** Re-run on scope change (new tool, new provider, new environment).

## Validation steps

1. Open the inventory and confirm **every identity the step uses** is listed, including the LLM provider key.
2. For each identity, verify a separate row per environment (`dev`, `stage`, `prod`). No shared identities across envs.
3. Pull the actual IAM role / OAuth client / provider API key and compare live scopes against the "Permissions" column. Any extra scope → open a scope-reduction request.
4. Confirm each secret resolves from the named secret manager path at runtime; confirm no fallback env var is hard-coded.
5. Grep the repository (and the trace export) for the first six characters of a provider key prefix shape. Any hit → rotate and redact.
6. Dry-run the revocation path for one identity in dev; confirm the step fails closed and alerts fire.
7. Trigger a pre-commit secret scanner on a planted dummy secret in a feature branch; confirm the commit is blocked.
8. Trigger the rotation job manually for one identity; confirm the vault entry updates and the workflow still starts.
9. Verify each identity's audit log reaches the SIEM and is retained per Gate 9.
10. Attach the inventory + least-privilege checklist to the Gate 4 Security ticket; attach secrets-hygiene checklist as evidence.

## Rubric

- **One identity per step purpose.** Inventory makes this explicit; no shared "automation" users.
- **Federated-first.** Where federation is available, it is used; static long-lived keys have a written justification.
- **Scopes are specific.** Resource and action scopes are named; no wildcards unless justified.
- **Rotation is automated.** Every long-lived credential has a scheduled rotator and a last-run timestamp.
- **No secrets in logs, prompts, tool-call args, or env files.** Redactors and scanners are in place.
- **Revocation is a tested path, not a wish.** Dry-run has happened.
- **Routing is explicit.** The specialist writes the inventory + request; Platform provisions; Security approves; IAM manages human access.
- **Failure drill is concrete.** Five named failure modes with named mitigations, not "we take security seriously".

## Common mistakes

- **Treating "automation user" as an architecture.** A human-shaped user used by scripts is a liability — no MFA, no OIDC, no audit clarity. Replace with per-step NHI.
- **Baking keys into images or env files.** Image layers are discoverable; env files get committed by accident. Secrets live in a secret manager, injected at runtime.
- **One LLM provider key for all workflows.** A leak takes down everything, and spend attribution is impossible. One key per workflow per environment.
- **Rotating secrets by renaming them.** Rotation requires generating a new credential, deploying it, and invalidating the old one — not a filename change.
- **Granting `s3:*` because scoping is annoying.** Over-scoped roles are the single most common incident shape. Scope to prefix and action.
- **Giving the Slack bot `chat:write.public`.** It can then post to any channel — including sensitive ones — and will. Scope to installed channel.
- **Logging tool-call arguments unredacted.** Tool-call args often contain secrets. Treat tool invocations as a secret surface.
- **Never testing revocation.** The first time you run the revocation path, something will be wrong. Dry-run in dev.
- **Letting the specialist hold the secret value.** The specialist owns the inventory and the request; they do not store the credential.

## References

- NIST, *SP 800-53 Rev. 5* — access control (AC-6 Least Privilege), audit (AU family), identification and authentication (IA family): <https://csrc.nist.gov/pubs/sp/800/53/r5/final>
- NIST, *SP 800-63-3* — digital identity guidelines: <https://pages.nist.gov/800-63-3/>
- NIST, *SP 800-57 Part 1 Rev. 5* — key management: <https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final>
- NIST, *AI Risk Management Framework (AI RMF 1.0)*: <https://www.nist.gov/itl/ai-risk-management-framework>
- NIST, *AI 600-1: Generative AI Profile*: <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf>
- OWASP, *Top 10 for LLM Applications* (LLM03 Supply Chain, LLM06 Excessive Agency): <https://owasp.org/www-project-top-10-for-large-language-model-applications/>
- OWASP, *Top 10 (web)* — A07 Identification and Authentication Failures, A02 Cryptographic Failures: <https://owasp.org/Top10/>
- OWASP, *Machine Learning Security Top 10*: <https://owasp.org/www-project-machine-learning-security-top-10/>
- AWS, *IAM best practices*: <https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html>
- Google Cloud, *Workload Identity Federation*: <https://cloud.google.com/iam/docs/workload-identity-federation>
- Microsoft, *Managed identities for Azure resources*: <https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview>
- VeriSwarm Trust Center (practitioner reference): <https://veriswarm.ai/trust>
