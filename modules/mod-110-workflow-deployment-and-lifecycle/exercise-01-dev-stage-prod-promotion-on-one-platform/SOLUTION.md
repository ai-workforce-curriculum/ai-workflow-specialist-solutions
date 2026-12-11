# Exercise 01 — Dev to Stage to Prod Promotion on One Platform (Solution)

## 1. Solution overview

Scope: design a repeatable dev to stage to prod promotion path for a single AI workflow on one platform. Anchor platform is **n8n** because it exposes workflow definitions as JSON, supports Git-backed source control, and keeps credentials in a per-environment store that is never bundled into the exported definition. The same pattern maps onto other platforms with light adjustments — mention these only as alternatives:

- **Microsoft Power Automate** — promotion is done via **solution packages** (managed/unmanaged) exported from a source environment and imported into target. Environment variables and connection references cover the env-specific swaps.
- **Microsoft Copilot Studio** — promotion is done across **environments** (Dev / Test / Prod) using the same Dataverse solution packaging model as Power Automate.

The target workflow used in the worked runbook is `invoice_triage`: an inbound email arrives with an invoice attachment, an LLM classifies it (new vendor / known vendor / not an invoice), extracts fields, and either (a) routes to AP automation for known vendors under a threshold, or (b) opens a human-review ticket.

What must differ across the three environments, at minimum:

1. **Credentials** — separate credential IDs in n8n for each env; prod secrets never exist in dev.
2. **Data sources and routing endpoints** — dev reads a synthetic fake inbox and writes to a scratch ticket queue; stage reads a frozen historical replay; prod reads the real mailbox and writes real tickets.
3. **Model tier** — dev uses a cheap small model for fast iteration; stage uses the exact model and settings prod will use; prod is pinned.
4. **Rate limits and concurrency** — dev is capped low to protect budgets; prod is sized to real volume.
5. **Approval gates** — dev has none; stage requires a green eval report; prod requires a named human approver plus eval gate.
6. **Observability** — dev logs verbosely to stdout; stage adds structured logs; prod adds structured logs plus alerting plus sampling of model outputs for review.

Guardrails come from OWASP Top 10 for LLM Applications (prompt injection, sensitive information disclosure, supply chain), OWASP Machine Learning Security Top 10 (model and data lineage), MITRE ATLAS (adversary tactics against AI), and the NIST AI RMF Govern/Map/Measure/Manage functions applied to the release lifecycle. Versioning follows SemVer 2.0.0 and the changelog follows Keep a Changelog.

## 2. Worked answer and implementation

### 2.1 Environments and what differs

Concrete per-environment configuration table for `invoice_triage` on n8n:

| Concern | dev | stage | prod |
|---|---|---|---|
| n8n instance | `n8n-dev.internal` | `n8n-stage.internal` | `n8n-prod.internal` |
| Inbound trigger | IMAP, mailbox `ap-dev@example.com` | IMAP, mailbox `ap-stage@example.com` (replay feeder) | IMAP, mailbox `ap@example.com` (live) |
| Attachment store | local volume `/data/dev/inbox` | S3 `s3://ap-stage/invoices` | S3 `s3://ap-prod/invoices` |
| Ticket sink | HTTP mock at `http://localhost:8080` | staging ticket API | prod ticket API |
| AP automation webhook | disabled (logged only) | sandbox endpoint | prod endpoint |
| LLM provider credential | `openai-dev` (shared budget key) | `openai-stage` | `openai-prod` |
| Model | `gpt-4o-mini` | `gpt-4o-2024-08-06` | `gpt-4o-2024-08-06` (pinned) |
| Temperature | 0.2 | 0.0 | 0.0 |
| Max tokens | 512 | 1024 | 1024 |
| Concurrency | 1 | 4 | 16 |
| Rate limit (req/min) | 10 | 60 | 600 |
| Retry policy | 1 retry | 3 retries, backoff 2s | 3 retries, backoff 2s |
| Approval gate | none | automated eval gate | automated eval gate + human approver |
| Approver role | — | — | `ap-automation-owner` |
| PII handling | synthetic data only | synthetic + hashed replay | real data, encryption at rest |
| Logs | stdout, DEBUG | structured JSON, INFO | structured JSON, INFO + alerting |
| Alerting | none | Slack `#ai-stage` on failure | PagerDuty + Slack `#ai-prod` |
| Secret store | n8n built-in | n8n built-in | n8n built-in backed by external vault |
| On-call | none | workflow author | `ap-automation-owner` rotation |

Rule of thumb: dev proves the shape, stage proves the metrics, prod runs the real work.

### 2.2 Packaging convention and file tree

Everything that defines the workflow lives in Git. Everything that is a secret or env-specific lives outside Git in the n8n credential store or a vault. The exported workflow JSON is scrubbed of credential IDs on commit (n8n replaces them with names at export time; we only commit the name-based form).

File tree:

```text
invoice-triage/
  README.md
  CHANGELOG.md                     # Keep a Changelog format
  VERSION                          # SemVer, e.g. 1.4.0
  workflow/
    invoice_triage.workflow.json   # exported from n8n, credentials by name only
    invoice_triage.notes.md        # design notes, prompt rationale
  prompts/
    classify.v3.md
    extract.v2.md
  config/
    dev.yaml
    stage.yaml
    prod.yaml
  evals/
    goldens/
      invoices_known_vendor.jsonl
      invoices_new_vendor.jsonl
      not_invoices.jsonl
    run_eval.py
    thresholds.yaml
  runbooks/
    promote.md
    rollback.md
    oncall.md
  pins/
    dev.pin.yaml
    stage.pin.yaml
    prod.pin.yaml
```

A per-env config file, committed to Git, no secrets inside:

```yaml
# config/prod.yaml
env: prod
n8n:
  instance_url: https://n8n-prod.internal
  workflow_name: invoice_triage
  active: true
inputs:
  imap_mailbox: ap@example.com
  attachment_bucket: s3://ap-prod/invoices
outputs:
  ticket_api: https://tickets.example.com/api/v1
  ap_webhook: https://ap.example.com/hooks/invoice-ready
model:
  provider: openai
  name: gpt-4o-2024-08-06
  temperature: 0.0
  max_tokens: 1024
limits:
  concurrency: 16
  requests_per_minute: 600
  retry:
    max_attempts: 3
    backoff_seconds: 2
credentials:
  openai: openai-prod         # name only; actual secret lives in n8n
  imap: imap-prod
  ticket_api: ticket-prod
  s3: s3-prod
observability:
  log_level: INFO
  log_format: json
  alert_targets:
    - pagerduty:ap-automation
    - slack:#ai-prod
promotion:
  required_eval_pass: true
  required_human_approver_role: ap-automation-owner
```

The pin file records exactly what is deployed to that environment right now and is the source of truth for rollback:

```yaml
# pins/prod.pin.yaml
env: prod
deployed_version: 1.4.0
previous_version: 1.3.2
workflow_sha256: 2b1a... (sha256 of invoice_triage.workflow.json at tag v1.4.0)
model_name: gpt-4o-2024-08-06
prompt_versions:
  classify: v3
  extract: v2
deployed_at: 2026-12-10T14:03:00Z
deployed_by: jdoe
approved_by: ap-automation-owner:ksmith
eval_report: evals/reports/1.4.0-stage.json
change_ticket: CHG-20412
```

### 2.3 Credential and secret handling

Rules:

1. **One credential set per environment.** Create three n8n credentials per external system: `openai-dev`, `openai-stage`, `openai-prod`; same for IMAP, S3, ticket API. The workflow JSON references credentials by name, not by secret value.
2. **No prod secrets in dev.** Dev credentials point at sandbox or synthetic providers. If a vendor has no sandbox, use a scoped key with a hard spending cap.
3. **Rotation independent per env.** Rotating the dev key must never require touching prod.
4. **No secrets in Git.** The workflow JSON committed to Git contains credential names only. Config YAMLs reference names. Secret values live in the n8n credential store (and for prod, backed by an external vault).
5. **Least privilege.** Dev key cannot write to the prod ticket API; prod key cannot read dev scratch buckets.
6. **Audit.** Every credential has an owner, a creation date, and a rotation schedule recorded in `runbooks/oncall.md`.

### 2.4 Data routing differences

| Env | Inbound | Outbound side effects | Data class |
|---|---|---|---|
| dev | Fake inbox seeded by `evals/goldens/*.jsonl` and ad-hoc test emails | All side effects stubbed to local HTTP mock; AP webhook disabled | Synthetic only |
| stage | Frozen historical replay (90 days of real invoices, PII-hashed where possible) | Sandbox ticket API, sandbox AP webhook | Replay, redacted |
| prod | Live `ap@example.com` mailbox | Real ticket API, real AP webhook | Live PII and financial data |

Never let a dev run write to a prod sink. Enforce with network ACLs, not just configuration — the n8n dev instance should not have a route to the prod ticket API.

### 2.5 Approval gate between stage and prod

Two gates must both pass before prod promotion:

1. **Automated eval gate.** Run `evals/run_eval.py --env stage --version <tag>`. Emits `evals/reports/<version>-stage.json`. Compare against `evals/thresholds.yaml`:

```yaml
# evals/thresholds.yaml
classify:
  accuracy_min: 0.95
  f1_known_vendor_min: 0.97
  f1_new_vendor_min: 0.90
  f1_not_invoice_min: 0.99
extract:
  field_match_rate_min: 0.98
  amount_tolerance_usd: 0.01
operational:
  p95_latency_ms_max: 8000
  error_rate_max: 0.01
  cost_per_invoice_usd_max: 0.03
safety:
  pii_leak_rate_max: 0.0
  prompt_injection_detect_rate_min: 0.95
```

If any threshold fails, the gate fails and promotion is blocked. Thresholds are set by the workflow owner and reviewed quarterly; align the review cadence with NIST AI RMF `Measure` and `Manage` functions.

2. **Human approver.** The role `ap-automation-owner` must sign off in the change ticket. Signoff requires:
   - A completed checklist from `runbooks/promote.md` (credentials verified, pin file updated, rollback tested).
   - The eval report attached.
   - The CHANGELOG entry for the new version.
   - Confirmation that OWASP LLM Top 10 items (LLM01 prompt injection, LLM02 insecure output handling, LLM06 sensitive information disclosure) have been re-checked for this release.

### 2.6 Promotion runbook — `invoice_triage` from dev to stage to prod

Starting state: developer has an updated prompt in `prompts/classify.v3.md` on a feature branch; current prod is `1.3.2`; target release is `1.4.0`.

#### Step 1. Author in dev

1. Check out branch `feat/classify-v3`.
2. Open n8n dev (`https://n8n-dev.internal`), load `invoice_triage`.
3. Edit the Classify node to reference `prompts/classify.v3.md`. Run manual executions against the fake inbox.
4. Export: in n8n UI, open the workflow menu then `Download` and save as `workflow/invoice_triage.workflow.json`. Verify credential references are names, not IDs. If any inline secret slipped in, remove it before commit.
5. Update `prompts/classify.v3.md`, `workflow/invoice_triage.workflow.json`, `CHANGELOG.md`, bump `VERSION` to `1.4.0`.
6. Commit and push. Open PR.

Artifacts produced: PR with workflow JSON diff, prompt file, changelog entry, version bump.

#### Step 2. Promote to stage

1. Merge the PR to `main`. Tag `v1.4.0`.
2. On the n8n stage instance, import the tagged `workflow/invoice_triage.workflow.json`:
   - UI: `Workflows` then `Import from File` and select the file; or
   - CLI: `n8n import:workflow --input=workflow/invoice_triage.workflow.json --separate` on the stage host.
3. Rebind credentials in stage: the imported workflow references credential names; ensure `openai-stage`, `imap-stage`, `ticket-stage`, `s3-stage` exist. Any `null` credential binding is a blocker.
4. Activate the workflow in stage.
5. Replay the frozen 90-day dataset through the stage mailbox feeder.
6. Run `python evals/run_eval.py --env stage --version 1.4.0`. This writes `evals/reports/1.4.0-stage.json`.
7. Confirm all thresholds in `evals/thresholds.yaml` pass. If any fail, stop; return to Step 1.
8. Update `pins/stage.pin.yaml` with the new version, SHA, model, prompt versions, approver (self for stage).
9. Commit the pin file update and the eval report. Push.

Artifacts produced: stage pin file update, eval report JSON, tag `v1.4.0` running on stage.

#### Step 3. Request prod approval

1. Open a change ticket (e.g. `CHG-20412`) with:
   - Link to PR and tag `v1.4.0`.
   - Attached eval report `evals/reports/1.4.0-stage.json`.
   - Completed promotion checklist (see rubric table below).
   - Rollback plan referencing `pins/prod.pin.yaml` previous value `1.3.2`.
2. Assign to `ap-automation-owner`.
3. Approver reviews, confirms OWASP LLM Top 10 recheck, and either approves or rejects.

Artifact produced: approved change ticket.

#### Step 4. Promote to prod

1. Announce in `#ai-prod` and page on-call.
2. On the n8n prod instance, import the same `workflow/invoice_triage.workflow.json` from tag `v1.4.0`:
   - CLI preferred for auditability: `n8n import:workflow --input=workflow/invoice_triage.workflow.json --separate`.
3. Verify credential bindings: `openai-prod`, `imap-prod`, `ticket-prod`, `s3-prod`.
4. Activate the workflow. The previous active definition (tagged internally by n8n) remains in the instance history.
5. Watch the first 10 real invocations live. Spot-check outputs against expected routing.
6. Update `pins/prod.pin.yaml`: `deployed_version: 1.4.0`, `previous_version: 1.3.2`, `approved_by: ap-automation-owner:ksmith`, `change_ticket: CHG-20412`, new `deployed_at` timestamp, link to eval report.
7. Commit the pin file. Close the change ticket.

Artifact produced: prod pin file update, change ticket closed, `v1.4.0` running on prod.

### 2.7 Rollback

Rollback is not a different system — it is the same promotion dance pointed at the previous version. One version back per env, always.

Steps for prod:

1. Read `pins/prod.pin.yaml` and note `previous_version` (e.g. `1.3.2`).
2. Check out tag `v1.3.2`.
3. On the n8n prod host: `n8n import:workflow --input=workflow/invoice_triage.workflow.json --separate`.
4. Verify credential bindings (unchanged across versions in the normal case).
5. Activate. Confirm first invocations route correctly.
6. Update `pins/prod.pin.yaml`: swap `deployed_version` and `previous_version` values, set `deployed_by` to the operator doing the rollback, set `change_ticket` to the incident ticket.
7. Announce in `#ai-prod` and in the incident ticket.

n8n UI alternative: `Workflows` then select the workflow then `History` and pick the previous version to restore. Prefer the CLI path for auditability.

If the failure is credential-related, do not roll the workflow back — rotate the broken credential in the n8n credential store and re-run the failed executions.

### 2.8 Common failure modes

1. **Hard-coded URLs or endpoints inside the workflow JSON.** Dev sends traffic to prod sinks because someone pasted a URL. Fix: route all endpoints through per-env config and inject at import time or via environment variables consumed by the workflow.
2. **Shared credentials across envs.** A rotated dev key breaks prod, or a prod key leaks via a dev log. Fix: one credential per env, strict least privilege.
3. **"It worked in dev" with a different model.** Dev used a cheap small model; prod switched to a larger model with different behaviour. Fix: stage mirrors prod model exactly.
4. **Missing eval gate on promotion to prod.** A regression lands because stage was "manually eyeballed." Fix: automated eval gate with numeric thresholds, blocking.
5. **No pin file.** Nobody can state what is running in prod, and rollback is improvisation. Fix: pin file per env, committed.
6. **Secrets in Git.** An inline API key landed in the exported workflow JSON. Fix: export review step, pre-commit scan for high-entropy strings, credential-name-only references.
7. **Live data in dev.** Developers debug against a copy of real invoices with PII. Fix: synthetic goldens; replay only in stage with hashing where possible.
8. **No named approver.** Approval is "whoever is around." Fix: named role, listed in config, enforced in change ticket.

## 3. Validation steps

1. **File tree matches §2.2.** Run `ls` against `invoice-triage/`. All directories present; no files containing raw secrets.
2. **Config diff is clean.** `diff config/stage.yaml config/prod.yaml` shows only expected differences (endpoints, limits, approver, alerting). No model or prompt differences between stage and prod.
3. **Workflow JSON contains no credential secrets.** Grep the exported file for `apiKey`, `token`, `password`; only credential names should appear, not values.
4. **Credentials exist in each env.** In n8n UI, confirm `openai-dev`, `openai-stage`, `openai-prod` (and peers) each exist with the right scope.
5. **Eval gate blocks a bad version.** Intentionally regress the prompt, run `python evals/run_eval.py --env stage --version 9.9.9`, confirm the thresholds file causes the script to exit non-zero and no pin file update is produced.
6. **Pin files are consistent.** `pins/prod.pin.yaml` `deployed_version` equals the tag currently imported into the n8n prod instance (check via `n8n list:workflow` or the UI version history).
7. **Rollback works.** In a non-prod env, roll `v1.4.0` back to `v1.3.2` end to end using the runbook. Confirm the pin file now shows `1.3.2` deployed and `1.4.0` as previous.
8. **Approver signoff is recorded.** Change ticket shows the named `ap-automation-owner` user approved, with eval report attached.
9. **Data isolation holds.** From the n8n dev host, attempt to reach the prod ticket API endpoint; the request must fail at the network layer, not just at auth.
10. **Alerting fires.** Inject a synthetic failure in stage; confirm the Slack `#ai-stage` alert lands. Repeat in prod drill with a known-benign error to confirm PagerDuty wiring.

## 4. Rubric and review checklist

| Criterion | Pass | Fail |
|---|---|---|
| Three environments defined with concrete per-env config | Table or YAML lists credentials, data sources, model, limits, approvals per env | Only one or two envs, or envs described in prose only |
| Credentials separated per env | Named credential per env (`openai-dev`/`-stage`/`-prod`); no secrets in Git | Shared credential across envs or inline secrets in workflow JSON |
| Data routing isolated | Synthetic in dev, replay in stage, live in prod; network ACLs enforce isolation | Live data reachable from dev; prod sinks reachable from non-prod |
| Workflow definition versioned | Workflow JSON in Git, SemVer tag per release, Keep a Changelog entry | Untagged exports or missing changelog |
| Packaging convention present | File tree with `config/`, `prompts/`, `evals/`, `pins/`, `runbooks/` | Flat dump of files with no structure |
| Automated eval gate with numeric thresholds | `thresholds.yaml` with accuracy, latency, cost, safety floors; gate blocks on failure | Gate is a manual sniff test or has no numeric thresholds |
| Human approval gate for prod | Named role, change ticket, checklist, OWASP LLM Top 10 recheck | Approval is informal or anonymous |
| Pin file per env | `pins/{env}.pin.yaml` with deployed and previous versions, SHA, approver | No single source of truth for "what is running" |
| Rollback procedure documented | Step-by-step one-version-back runbook; verified in a drill | Rollback described as "redeploy from main" with no previous pin |
| Common failure modes called out | At least 5 named with mitigations | Generic "test thoroughly" advice |
| Observability differs by env | Prod has structured logs plus alerting; dev minimal | Same logging everywhere, or none in prod |
| Platform anchored | n8n named explicitly with export/import mechanics shown | Platform-agnostic hand-wave only |

## 5. Common mistakes

1. **Treating "promotion" as copy-paste.** The workflow JSON is only one of the artifacts. Prompts, configs, pin files, eval reports, and the changelog all move together as a versioned bundle. Promoting the JSON alone leaves orphan prompt or config drift.
2. **Mixing environment config into the workflow definition.** Hard-coding URLs, mailbox names, or model tiers into the n8n nodes forces a different JSON per env and defeats the whole packaging story. Keep env-specific values in `config/<env>.yaml` and reference them through the workflow's env-var or config mechanism.
3. **Sharing credentials across envs.** One `openai-key` used everywhere means a dev rotation breaks prod, and a dev leak is a prod incident. Always three credentials, three owners, three rotation schedules.
4. **Skipping the eval gate "just this once."** The one time the gate is skipped is the time a silent regression ships. The gate must be automated, numeric, and blocking.
5. **No named approver.** "Anyone with prod access can approve" is not an approval gate. Name the role, put it in `config/prod.yaml`, require it on the change ticket.
6. **Forgetting the pin file.** Without a pin file, nobody can answer "what is running in prod right now" or "what do we roll back to." The pin file is the operational source of truth; keep it in Git, update it atomically with every promotion.
7. **Live data in dev.** Grabbing a copy of real invoices to debug a prompt is a data-handling violation and a PII risk (OWASP LLM06). Use synthetic goldens in dev; redacted replay only in stage.
8. **Rollback by edit.** Hand-editing the prod workflow to "undo" the last change is unauditable and usually wrong. Rollback is always "import the previous tag," never "fix it in place."

## 6. References

- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- OWASP Top 10 for LLM Applications — https://owasp.org/www-project-top-10-for-large-language-model-applications/
- MITRE ATLAS — https://atlas.mitre.org/
- NIST AI Risk Management Framework — https://www.nist.gov/itl/ai-risk-management-framework
- SemVer 2.0.0 — https://semver.org/
- Keep a Changelog — https://keepachangelog.com/
- n8n documentation — https://docs.n8n.io/
- Microsoft Power Automate documentation — https://learn.microsoft.com/en-us/power-automate/
- Microsoft Copilot Studio documentation — https://learn.microsoft.com/en-us/microsoft-copilot-studio/
