# Exercise 06 — Prompt Versioning and Change Log Drill (Solution)

> Reference solution for the "prompts are code" drill. The deliverable is a concrete convention for where prompt files live, what metadata they carry, how they are versioned under SemVer, how each version lands in a change log, and how deployments pin and roll back versions. Everything below is built so that a reviewer in month six can answer "what prompt ran in prod on 2026-12-01?" in under a minute.

## 1. Solution overview

Prompts are versioned artifacts, not conversation turns and not inline strings in workflow runtime config. This solution defines:

1. **Storage layout** — one file per step, under `prompts/<workflow>/<step>.prompt.md`, in the same repo as the workflow definition, committed through pull requests.
2. **Frontmatter metadata** — a YAML header on every prompt file with nine required fields so a prompt can be audited without reading the body.
3. **SemVer semantics for prompts** — a decision table that maps each kind of edit to PATCH / MINOR / MAJOR. This is the centerpiece: everything else (CHANGELOG, rollout, rollback) keys off the bump level.
4. **CHANGELOG format** — one entry per bump, with eval delta and rollout/rollback plan, following Keep a Changelog section conventions.
5. **Worked example** — the same `classify_intent.prompt.md` file at v1.0.0, v1.1.0, and v2.0.0, with the CHANGELOG entries for each bump.
6. **Rollout and rollback rules** — numeric gates for promotion and auto-rollback, and the deployment-pinning mechanism per env.
7. **Review rubric** — what a senior AI Workflow Specialist looks for when signing off a prompt PR.

The AI Workflow Specialist owns this convention end-to-end: prompt files, their CHANGELOG, their eval gates, and their deployment pins. ML Engineering is consulted when a bump is driven by model behavior change; Governance is consulted when a bump changes output schema that flows into a regulated downstream system.

## 2. Worked answer and implementation

### 2.1 Storage conventions

Prompts live in files under version control, in the same repo as the workflow that invokes them. **They do not live in the workflow runtime config, the no-code tool's prompt field, a Google Doc, or a `prompts` table in a database.** The runtime config references a prompt file **by `id` and pinned `version`** and loads it at build time (or at startup, with the version check done once).

Rules:

- One prompt per file. One file per workflow step. No "shared prompts" folder; copy and version separately if two steps need similar text.
- Filename is the step's internal name plus the `.prompt.md` extension. The `id` in frontmatter is the canonical reference; the filename is for humans.
- The file body is the raw prompt template, with `{{placeholder}}` slots that match `input_schema_ref`.
- The companion `CHANGELOG.md` sits next to the prompt file in the same step directory — one changelog per prompt, not one global changelog.
- Eval fixtures and gold sets live next to the prompt, under `evals/`, so a reviewer sees the prompt and its evaluation set in one directory listing.

Directory layout (ASCII tree):

```text
repo-root/
├── prompts/
│   ├── invoice_triage/
│   │   ├── classify_intent/
│   │   │   ├── classify_intent.prompt.md
│   │   │   ├── CHANGELOG.md
│   │   │   ├── input.schema.json
│   │   │   ├── output.schema.json
│   │   │   └── evals/
│   │   │       ├── gold.jsonl
│   │   │       └── adversarial.jsonl
│   │   ├── extract_fields/
│   │   │   ├── extract_fields.prompt.md
│   │   │   ├── CHANGELOG.md
│   │   │   ├── input.schema.json
│   │   │   ├── output.schema.json
│   │   │   └── evals/
│   │   │       └── gold.jsonl
│   │   └── route_to_queue/
│   │       ├── route_to_queue.prompt.md
│   │       ├── CHANGELOG.md
│   │       ├── input.schema.json
│   │       ├── output.schema.json
│   │       └── evals/
│   │           └── gold.jsonl
│   └── onboarding_summary/
│       └── summarize_ticket/
│           ├── summarize_ticket.prompt.md
│           ├── CHANGELOG.md
│           ├── input.schema.json
│           ├── output.schema.json
│           └── evals/
│               └── gold.jsonl
├── workflows/
│   ├── invoice_triage.workflow.yaml
│   └── onboarding_summary.workflow.yaml
└── deployments/
    ├── dev.pins.yaml
    ├── stage.pins.yaml
    └── prod.pins.yaml
```

### 2.2 Frontmatter metadata (required on every prompt file)

Every prompt file starts with a YAML frontmatter block. Nine fields are required. A prompt that is missing any required field fails CI and cannot be promoted past `draft`.

| Field | Type | Purpose |
|---|---|---|
| `id` | string, dotted | Canonical reference used by workflow config (`<workflow>.<step>`). Immutable for the life of the prompt file. |
| `version` | SemVer string | Current version. Bumps follow section 2.3. |
| `owner` | string (team or handle) | The AI Workflow Specialist accountable for this prompt. Not a group alias. |
| `model_tier_compat` | list of strings | Approved model tiers this prompt was evaluated against (e.g. `["sonnet-4.6", "sonnet-4.7"]`). A tier not in this list is a MAJOR bump to add. |
| `input_schema_ref` | path | Relative path to the JSON schema that validates the step's input. |
| `output_schema_ref` | path | Relative path to the JSON schema that validates the step's structured output. |
| `last_eval_run_id` | string | ID of the most recent eval run that passed the promotion gate for this version. |
| `last_eval_date` | ISO-8601 date | Date of that eval run. Stale (> 30 days) flags a re-eval in CI. |
| `content_hash` | hex string | SHA-256 of the prompt body (everything after the closing `---`). Computed by CI; drift means someone edited the body without bumping `version`. |
| `status` | enum | `draft` \| `staged` \| `prod` \| `deprecated`. Only `prod` is pin-eligible for the prod deployment. |

Real frontmatter block (this is the actual header of the v1.1.0 worked example below):

```markdown
---
id: invoice_triage.classify_intent
version: 1.1.0
owner: aws-specialist@acme.example
model_tier_compat:
  - sonnet-4.6
  - sonnet-4.7
input_schema_ref: ./input.schema.json
output_schema_ref: ./output.schema.json
last_eval_run_id: eval-2026-11-28-classify-intent-0041
last_eval_date: 2026-11-28
content_hash: 9f2c7a1b5d8e4c3a6b0f1e2d3c4b5a6978e5d4c3b2a1908f7e6d5c4b3a291807
status: prod
---
```

### 2.3 SemVer semantics for prompts (the centerpiece)

Prompts follow [SemVer 2.0.0](https://semver.org/) semantics, specialized for the fact that a prompt is defined by **what it decides, what it accepts, and what it emits**. The question for every edit is: "could a downstream consumer that worked against the previous version break on the new version?"

- **PATCH** — Could not. No behavior change. No schema change. No new tier dependency.
- **MINOR** — Could not break existing callers, because new behavior is strictly additive or strictly narrows outputs within the existing schema.
- **MAJOR** — Could break. Required schema fields changed, the step's job changed, or a previously rejected output now passes.

| Bump | Trigger (edit kind) | Example | Why this bump |
|---|---|---|---|
| PATCH | Typo fix | `s/recieve/receive/` | Content hash changes, meaning does not. |
| PATCH | Whitespace, markdown formatting, bullet reorder with same items | Reformat a bulleted constraint list | No semantic change. |
| PATCH | Wording rephrase that preserves meaning and keeps output schema identical | "Return a JSON object with..." → "Respond with a JSON object containing..." | No change to inputs, outputs, or role. |
| PATCH | Update a comment / non-rendered note in the prompt body | Fix an internal annotation | Not read by the model. |
| MINOR | Add a new constraint that strictly narrows outputs | Add "If `amount < 0`, return `intent: refund`" where refund was already a valid value | Existing valid outputs still valid; no new output values. |
| MINOR | Add a few-shot example that disambiguates an existing category | Add an example mapping an ambiguous invoice to `intent: dispute` | Narrows behavior inside existing schema. |
| MINOR | Add a new OPTIONAL field to the output schema | Add `confidence: number` as optional in `output.schema.json` | Old consumers ignoring unknown fields keep working. |
| MINOR | Add a new input context slot with a safe default | Add `{{vendor_history}}` with default `"unknown"` | Callers that do not pass it still work. |
| MINOR | Raise temperature within approved range (e.g. 0.0 → 0.2) when documented and eval-passing | Temperature bump to improve exploration on a creative step | Within approved envelope; eval delta captured. |
| MINOR | Switch to a stricter validator / tighter regex on an existing field | Tighten `invoice_number` pattern from `^.+$` to `^INV-\d{6}$` | Only previously-malformed outputs are rejected. |
| MINOR | Add a new tier to `model_tier_compat` after passing eval on it | Add `sonnet-4.7` alongside `sonnet-4.6` | Additive; existing pins still valid. |
| MAJOR | Add, remove, or rename a REQUIRED output field | Rename `intent` to `intent_label` in `output.schema.json` | Breaks every consumer that reads `intent`. |
| MAJOR | Change the set of allowed enum values for a required output field | Drop `uncategorized` from `intent` enum | Previously-valid outputs now invalid upstream. |
| MAJOR | Remove or weaken a constraint such that previously-rejected outputs now pass | Remove "Reject if currency is not USD" | Expands the output surface; downstream guards may miss cases. |
| MAJOR | Change the role identity or scope statement | "You are an invoice classifier" → "You are an invoice classifier and approver" | Step's job changed. |
| MAJOR | Change what the step decides | Classify intent → classify intent and assign reviewer | Changes the workflow DAG's semantics. |
| MAJOR | Drop a tier from `model_tier_compat` | Remove `sonnet-4.6` | Breaks deployments pinned to that tier. |
| MAJOR | Lower temperature below approved floor or raise above approved ceiling | Temperature 0.0 → 0.9 outside approved band | Behavior envelope changed. |

Pre-release and build metadata follow SemVer: `1.2.0-rc.1` is allowed on `staged` prompts, `1.2.0` is the promoted release. Never reuse a version number.

### 2.4 Change-log entry format

Each prompt directory has its own `CHANGELOG.md`, following [Keep a Changelog](https://keepachangelog.com/). Every bump gets one entry with the fields below. The entry is written in the same PR as the prompt edit; CI blocks the merge if frontmatter `version` moves without a matching CHANGELOG entry.

Required fields per entry:

| Field | Content |
|---|---|
| `version` | The new SemVer string. |
| `date` | ISO-8601 release date (when it reached `prod`, not when the PR was opened). |
| `author` | GitHub handle or email of the AI Workflow Specialist. |
| `kind` | `patch` \| `minor` \| `major`. Must match the version bump. |
| `what-changed` | One-paragraph diff summary. Reference the diff hunks that matter. |
| `why` | Ticket link (`JIRA-1234`) or incident ID. "Cleanup" is not a reason. |
| `eval_delta` | Named eval set, metric, before → after. Example: `gold-v3: exact-match 0.87 → 0.91 (+4pp)`. Required on every bump; patch-level fixes still state "no change expected, measured 0.87 → 0.87". |
| `approver` | Named reviewer. Must differ from `author`. |
| `rollout_plan` | Numeric stages: `dev 100% → stage 100% for 24h → prod 10% → 50% → 100%`, with gates. |
| `rollback_plan` | Previous version, auto-rollback threshold, and the owner paged. |

### 2.5 Worked example

Scenario: an `invoice_triage` workflow has a `classify_intent` step that reads the invoice text and emits one of `{payment, refund, dispute, uncategorized}`. We walk it from v1.0.0 to v2.0.0.

#### v1.0.0 — initial release

`prompts/invoice_triage/classify_intent/classify_intent.prompt.md`:

```markdown
---
id: invoice_triage.classify_intent
version: 1.0.0
owner: aws-specialist@acme.example
model_tier_compat:
  - sonnet-4.6
input_schema_ref: ./input.schema.json
output_schema_ref: ./output.schema.json
last_eval_run_id: eval-2026-10-14-classify-intent-0001
last_eval_date: 2026-10-14
content_hash: 1a2b3c4d5e6f70819a2b3c4d5e6f70819a2b3c4d5e6f70819a2b3c4d5e6f7081
status: prod
---

# Role
You classify the intent of a single incoming invoice message for the AP team.

# Task
Read the invoice body in `{{invoice_text}}` and return the single best intent label.

# Context
You only see one message at a time. The AP team routes on `intent` alone.

# Constraints
- Return exactly one of: payment, refund, dispute, uncategorized.
- Do not invent fields. Do not return prose.
- If the message is empty or non-English, return `uncategorized`.

# Format
Return a JSON object matching `output.schema.json`:

{"intent": "<one of the four labels>"}
```

Corresponding `output.schema.json` (abbreviated):

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "required": ["intent"],
  "properties": {
    "intent": {
      "type": "string",
      "enum": ["payment", "refund", "dispute", "uncategorized"]
    }
  },
  "additionalProperties": false
}
```

#### v1.0.0 → v1.1.0 — add a disambiguating constraint (MINOR)

Diff of the prompt body:

```diff
 # Constraints
 - Return exactly one of: payment, refund, dispute, uncategorized.
 - Do not invent fields. Do not return prose.
 - If the message is empty or non-English, return `uncategorized`.
+- If the message explicitly references a prior invoice number AND asks for money back, return `refund`, not `dispute`.
```

Frontmatter diff:

```diff
-version: 1.0.0
+version: 1.1.0
 model_tier_compat:
   - sonnet-4.6
+  - sonnet-4.7
-last_eval_run_id: eval-2026-10-14-classify-intent-0001
-last_eval_date: 2026-10-14
+last_eval_run_id: eval-2026-11-28-classify-intent-0041
+last_eval_date: 2026-11-28
-content_hash: 1a2b3c4d5e6f70819a2b3c4d5e6f70819a2b3c4d5e6f70819a2b3c4d5e6f7081
+content_hash: 9f2c7a1b5d8e4c3a6b0f1e2d3c4b5a6978e5d4c3b2a1908f7e6d5c4b3a291807
```

Why MINOR, not PATCH: the added constraint narrows outputs within the existing enum (refund vs dispute disambiguation), and a new compatible tier was added. No required schema field changed; existing callers still see one of the four labels.

`CHANGELOG.md` entry:

```markdown
## [1.1.0] - 2026-11-28
- **kind:** minor
- **author:** @aws-specialist
- **what-changed:** Added a refund-vs-dispute disambiguation rule under Constraints: when the message references a prior invoice number AND asks for money back, return `refund`. Also added `sonnet-4.7` to `model_tier_compat` after passing the gold eval on it.
- **why:** JIRA INV-4821 — AP team reported ~6% of refund requests misrouted to the disputes queue in October.
- **eval_delta:** `gold-v3` exact-match 0.87 → 0.91 (+4pp); refund-class F1 0.78 → 0.89 (+11pp); no regression on other classes.
- **approver:** @ml-reviewer
- **rollout_plan:** dev 100% → stage 100% for 24h → prod 10% for 48h (watch refund-queue volume) → prod 50% for 24h → prod 100%. Gate: refund-class F1 must stay >= 0.85 on the live eval sample at each stage.
- **rollback_plan:** Revert `deployments/prod.pins.yaml` to `invoice_triage.classify_intent@1.0.0`. Auto-rollback if `gold-v3` exact-match drops > 2pp vs the pre-release baseline on the continuous online eval. Page @aws-specialist.
```

#### v1.1.0 → v2.0.0 — split `intent` into `intent` + `urgency` (MAJOR)

Diff of `output.schema.json`:

```diff
 {
   "type": "object",
-  "required": ["intent"],
+  "required": ["intent", "urgency"],
   "properties": {
     "intent": {
       "type": "string",
-      "enum": ["payment", "refund", "dispute", "uncategorized"]
+      "enum": ["payment", "refund", "dispute"]
+    },
+    "urgency": {
+      "type": "string",
+      "enum": ["normal", "high"]
     }
   },
   "additionalProperties": false
 }
```

Diff of the prompt body (abbreviated):

```diff
 # Task
-Read the invoice body in `{{invoice_text}}` and return the single best intent label.
+Read the invoice body in `{{invoice_text}}` and return both the best intent label AND an urgency flag.

 # Constraints
-- Return exactly one of: payment, refund, dispute, uncategorized.
+- Return exactly one of: payment, refund, dispute.
+- Return `urgency: high` only if the message states a deadline within 72 hours OR references legal action.
-- If the message is empty or non-English, return `uncategorized`.
+- If the message is empty or non-English, abort the step with error `unroutable`; do not return a label.
```

Why MAJOR: (1) removed the `uncategorized` enum value — previously-valid outputs are now invalid; (2) added a new REQUIRED field `urgency` — every consumer that validates the schema will break until updated; (3) error behavior changed from "return uncategorized" to "abort step" — downstream routing logic must change.

`CHANGELOG.md` entry:

```markdown
## [2.0.0] - 2026-12-05
- **kind:** major
- **author:** @aws-specialist
- **what-changed:** Removed `uncategorized` from the `intent` enum and added a new required `urgency` field (`normal` | `high`). Empty / non-English messages now abort the step with `unroutable` instead of returning `uncategorized`. Prompt body updated to describe the urgency decision and the abort behavior.
- **why:** JIRA INV-5102 — AP leadership wants a dedicated high-urgency queue and does not want an `uncategorized` catch-all masking data quality issues upstream.
- **eval_delta:** `gold-v4` (new eval set with urgency labels) exact-match on `intent` 0.92, exact-match on `urgency` 0.88, combined-correct 0.84. Previous gold-v3 is retired; v1.1.0 baseline reported here for reference only (0.91 on intent-only).
- **approver:** @ml-reviewer, @governance-reviewer (schema-breaking change requires governance sign-off per internal policy).
- **rollout_plan:** All downstream consumers migrated in the same PR. dev 100% → stage 100% for 72h with dual-write (log v1.1.0 output alongside v2.0.0 for diffing) → prod 5% for 48h → 25% for 48h → 100%. Gate at each stage: combined-correct >= 0.80, zero schema-validation errors on the downstream router.
- **rollback_plan:** Revert `deployments/prod.pins.yaml` to `invoice_triage.classify_intent@1.1.0` AND revert the downstream router PR (both pinned together; prompt cannot roll back alone because the router now expects `urgency`). Auto-rollback if combined-correct < 0.78 on the online eval for two consecutive 15-minute windows. Page @aws-specialist and @ml-reviewer.
```

### 2.6 Rollout and rollback

Pinning: every deployment environment has a pins file. The workflow runtime reads this file at startup and refuses to start if a pinned prompt file is missing, its hash does not match, or its `status` is below the environment's floor.

`deployments/prod.pins.yaml`:

```yaml
environment: prod
status_floor: prod
pins:
  - id: invoice_triage.classify_intent
    version: 1.1.0
    expected_hash: 9f2c7a1b5d8e4c3a6b0f1e2d3c4b5a6978e5d4c3b2a1908f7e6d5c4b3a291807
  - id: invoice_triage.extract_fields
    version: 2.3.1
    expected_hash: a1b2c3d4e5f607182a3b4c5d6e7f80918a2b3c4d5e6f70819a2b3c4d5e6f8192
  - id: invoice_triage.route_to_queue
    version: 1.0.4
    expected_hash: 0f1e2d3c4b5a69780f1e2d3c4b5a69780f1e2d3c4b5a69780f1e2d3c4b5a6978
```

Environment floors:

| Env | `status_floor` | Rollout rules |
|---|---|---|
| `dev` | `draft` | Any prompt at any status. Free-for-all. |
| `stage` | `staged` | Soak for at least 24 hours (minor) or 72 hours (major) before promotion. Dual-write on major bumps. |
| `prod` | `prod` | Gradual rollout required: minor = 10% / 50% / 100%; major = 5% / 25% / 100%. |

Numeric rollout gates (applied at each stage):

- **Advance** to the next percentage only if the online eval on the last 1,000 production samples shows `eval_delta >= 0` on the headline metric vs the pre-release baseline AND zero schema-validation errors.
- **Hold** at the current percentage if `eval_delta` is between `-2pp` and `0pp` for one window; re-measure.
- **Auto-rollback** if `eval_delta < -2pp` on the headline metric for two consecutive 15-minute windows, or if schema-validation error rate > 0.5% in any single window. Auto-rollback flips the pin to the previous version, re-deploys, and pages the `owner` listed in frontmatter.
- **Kill switch**: the AI Workflow Specialist or on-call can force-pin to the previous version with a one-line change in `prod.pins.yaml`. Runtime reloads pins on SIGHUP.

Rollback is only safe when the downstream consumers of the output are compatible with the previous version — this is why MAJOR bumps must bundle their consumer updates in the same rollout unit (see v2.0.0 example above).

## 3. Validation steps

Run these before merging any prompt PR; most are enforced in CI.

1. **Frontmatter completeness** — all nine required fields present. `status` matches target environment's floor for the PR's target branch.
2. **Content hash matches body** — CI recomputes SHA-256 of the body and compares. Drift means body was edited without bumping version; the PR fails.
3. **Version bump matches edit kind** — reviewer walks section 2.3 table and confirms the chosen bump level. CI catches the obvious cases: any diff in `output_schema_ref` that adds/removes a required field forces MAJOR; any diff in `model_tier_compat` that removes a tier forces MAJOR.
4. **CHANGELOG entry present and complete** — version in frontmatter equals latest `##` heading in `CHANGELOG.md`. All ten CHANGELOG fields filled; `approver` differs from `author`; `why` contains a ticket link, not prose.
5. **Eval ran against the new version** — `last_eval_run_id` is newer than the previous version's. `last_eval_date` is within 7 days of the PR open date. `eval_delta` in the CHANGELOG matches the eval run's recorded numbers.
6. **Schema compatibility check** — for MINOR bumps, run a JSON-schema compatibility tool to confirm the new output schema is a superset of the old (only optional additions). If it is not, the bump must be MAJOR.
7. **Downstream consumer review** — for MAJOR bumps, list consumers of `output_schema_ref`. Each must have a linked PR landing in the same rollout unit.
8. **Pin file updated for promotion** — if the PR promotes to `prod`, `deployments/prod.pins.yaml` is updated in the same PR with the new version and hash.
9. **Rollback dry-run** — before enabling auto-rollout, confirm the previous version is still present in the repo (not deleted) and its hash still matches `expected_hash` in its historical pin entry.
10. **Stale eval check** — nightly CI flags any `prod` prompt with `last_eval_date` more than 30 days old. The owner has 7 days to run a fresh eval or the pin is demoted to `staged`.

## 4. Rubric and review checklist

Use this rubric to grade any prompt-versioning setup (a candidate's assignment, a team's existing conventions, or your own repo).

| # | Criterion | Pass | Fail |
|---|---|---|---|
| 1 | Prompts in files under VCS | One file per step, PR-reviewed | In runtime config, docs, or DB |
| 2 | Frontmatter completeness | All nine required fields on every prompt | Any required field missing or null |
| 3 | SemVer bump matches edit kind | Reviewer can point to the row in section 2.3 that justifies the bump | Bump "felt right" / no rationale |
| 4 | Content hash tracked and enforced | CI fails on hash drift | Body edited silently, no hash |
| 5 | CHANGELOG entry per bump | All ten fields; `eval_delta` is a number not prose | "Updated prompt" / no eval delta |
| 6 | Named approver on every entry | Approver differs from author | Self-approved or anonymous |
| 7 | Rollout plan is numeric and staged | Percent-based steps with gate metrics | "Push when ready" / all-at-once |
| 8 | Rollback plan names threshold and owner | `eval_delta < -2pp` → page @owner | "Roll back if broken" |
| 9 | MAJOR bumps bundle consumer updates | Same PR / rollout unit | Prompt ships ahead of downstream |
| 10 | Deployment pin file per env with status floor | `dev` / `stage` / `prod` pin files with `status_floor` | Single pin file / no floors |
| 11 | Eval set lives with the prompt | `evals/` sibling directory | Eval set in a separate repo or notebook |
| 12 | Stale-eval nightly check | Prod prompts auto-flag at 30 days | No staleness enforcement |

A passing setup scores 12/12. Dropping any of rows 3, 5, 7, 8, or 9 is a hard fail — those are what make the versioning actually load-bearing in an incident.

## 5. Common mistakes

1. **Editing a prompt in place without bumping `version`.** The frontmatter version is still `1.0.0`, the body changed, the content hash drifts. When prod misbehaves, the logs say "ran v1.0.0" and nothing matches. Fix: enforce the content-hash check in CI; make it a blocking status.
2. **Treating any output-schema change as MINOR because "we only added a field."** Adding a REQUIRED field is MAJOR — downstream schema validators reject the new output until they are updated. Only OPTIONAL additions are MINOR. Walk section 2.3 before picking the bump.
3. **Omitting `eval_delta` on PATCH bumps.** "It was just a typo, no eval needed" — then a typo fix shifts the model's tokenization and quality moves 3pp. Every bump states the measured delta, even if the expected delta is zero. The point is to detect surprises.
4. **One global `CHANGELOG.md` for all prompts.** Changes get interleaved and nobody can see the history of a single prompt without grepping. One CHANGELOG per prompt directory, co-located with the prompt file.
5. **Self-approving prompt PRs.** The approver column exists so that a second AI Workflow Specialist has read the diff, run the eval, and signed off. Self-approval defeats the point; CI should block it.
6. **Promoting a prompt to `prod` without updating `deployments/prod.pins.yaml` in the same PR.** The promotion becomes real only when the pin flips. Separating the two means `status: prod` prompts exist that no deployment actually runs — audit trail rot.
7. **Rolling a MAJOR prompt bump ahead of its downstream consumer.** The prompt starts emitting the new schema, the downstream router validates against the old schema, every request fails. MAJOR bumps are one atomic rollout unit — prompt + consumers + pin + CHANGELOG in one PR, gradual rollout at the pin level.
8. **Using temperature or model-tier changes as unversioned runtime config.** If temperature is part of the prompt's behavioral envelope, it belongs in the prompt file (frontmatter or a sibling `runtime.yaml`) and a change to it is a version bump (MINOR within band, MAJOR outside band).

## 6. References

- SemVer 2.0.0 specification: <https://semver.org/>
- Keep a Changelog 1.1.0: <https://keepachangelog.com/>
- OWASP Top 10 for LLM Applications (LLM02 Insecure Output Handling, LLM03 Training Data Poisoning, LLM06 Sensitive Information Disclosure — prompt files and their change log are the audit trail for all three): <https://owasp.org/www-project-top-10-for-large-language-model-applications/>
- OWASP Machine Learning Security Top 10: <https://owasp.org/www-project-machine-learning-security-top-10/>
- MITRE ATLAS (prompt-injection and model-misuse techniques that prompt versioning helps attribute and remediate): <https://atlas.mitre.org/>
- NIST AI Risk Management Framework (MAP, MEASURE, MANAGE functions all require versioned artifacts and documented change history): <https://www.nist.gov/itl/ai-risk-management-framework>
- Anthropic documentation on prompt engineering and system prompts: <https://docs.anthropic.com/>
- OpenAI documentation on prompt engineering and structured outputs: <https://platform.openai.com/docs/>
