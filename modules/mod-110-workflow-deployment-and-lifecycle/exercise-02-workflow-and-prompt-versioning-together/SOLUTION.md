# Exercise 02 — Co-versioning a Workflow and Its Prompts (Solution)

## 1. Solution overview

A workflow definition and the prompts it invokes form a single executable contract. If the workflow adds a required output field or renames a slot but the prompt it calls still emits the old shape, routing fails at runtime — usually in production, under load, after the deploy window has closed. The inverse is just as bad: a prompt MAJOR bump that changes the JSON schema breaks every downstream node that parsed the old shape, but the workflow YAML looks "unchanged" in the diff.

The fix is co-versioning. Treat the workflow spec and all prompts it calls as a single release bundle. The bundle gets one SemVer number. The workflow manifest pins the exact prompt versions it was tested against. The environment pin file (dev / staging / prod) pins the bundle version, not individual files. Rollback becomes a single-line change.

This solution delivers:

1. Concrete failure modes that justify the co-versioning rule (two scenarios).
2. A single-repo directory layout with workflow YAML and prompt files side by side, each under SemVer.
3. A release-bundle convention: workflow manifest pins prompts, bundle manifest pins the workflow version, env pin file pins the bundle.
4. A SemVer decision table for the BUNDLE based on strictest change across all components.
5. A worked rollback: v2.0.0 ships, misbehaves, operator reverts to v1.3.2. Pin-file diff, commands, eval checkpoints.
6. A stakeholder release note template plus a worked example — plain English, named owner, measurable impact, rollback trigger.
7. Co-versioning rules when prompts live in a no-code tool (Copilot Studio) and cannot be fully file-backed: export convention, SHA256 hash check, shadow Git versioning.

Depends on: mod-105 exercise-06 ("prompts are code"), mod-110 exercise-01 (env promotion). Standards leaned on: SemVer 2.0.0, Keep a Changelog, NIST AI RMF (MANAGE 2.3 — change management), OWASP LLM Top 10 (LLM05 — improper output handling, LLM09 — misinformation from stale prompts).

## 2. Worked answer and implementation

### 2.1 Why workflow and prompts cannot drift — two concrete failure modes

#### Failure mode A — workflow adds a required output field, prompt unchanged

The workflow adds a new downstream node (e.g. a CRM update) that requires `customer_tier` in the LLM output JSON. The workflow YAML is bumped to `1.4.0` (MINOR — additive). The prompt is left at `1.2.0`. The prompt template never mentions `customer_tier`, so the model does not emit it. The downstream node receives `customer_tier: undefined`, writes `null` to CRM, and silently overwrites tiers for every record it touches.

Why it bypasses CI: unit tests on the prompt still pass (its own schema has not changed). Workflow integration tests pass if the fixture happens to include the field from a human hand-edit. Production fails because real traffic does not.

Co-versioning rule: the workflow MINOR bump must pin a prompt version whose schema includes `customer_tier`. If no such prompt version exists, the workflow cannot ship.

#### Failure mode B — prompt MAJOR bump, router unchanged

The prompt is refactored: output moves from `{"summary": "..."}` to `{"result": {"summary": "..."}}`. That is a breaking change (SemVer 2.0.0 §8), so the prompt is bumped to `2.0.0`. The workflow still references prompt `summarize@1` via a floating MAJOR pin and resolves to `2.0.0` automatically. The router expects `$.summary` and gets `undefined`. Every ticket routes to the default queue. The eval score drops from 0.86 to 0.41. Nobody notices for six hours because the eval job runs nightly.

Co-versioning rule: never use floating MAJOR pins across the prompt boundary in production. The workflow manifest must pin an exact prompt version (`2.0.0` or `1.3.2`, not `^1` or `~1.3`). Floating pins are allowed inside dev for exploration only.

Both failure modes map to OWASP LLM09 (stale or mis-versioned prompts producing wrong-but-plausible output) and NIST AI RMF MANAGE 2.3 (change management for AI components).

### 2.2 Single-repo directory layout

Workflow and prompts live together. Each has its own `VERSION` and `CHANGELOG.md` following Keep a Changelog. A top-level `bundle.yaml` composes them.

```
workflows/
  ticket-triage/
    bundle.yaml                       # bundle manifest, SemVer for the release bundle
    CHANGELOG.md                      # bundle-level changelog (Keep a Changelog)
    workflow/
      workflow.yaml                   # n8n / Copilot Studio export or native YAML
      VERSION                         # 1.4.0
      CHANGELOG.md
      tests/
        fixtures/
        integration.spec.yaml
    prompts/
      classify/
        prompt.md                     # jinja/handlebars template
        schema.json                   # JSON Schema for the response
        VERSION                       # 1.2.0
        CHANGELOG.md
        tests/
          cases.yaml                  # eval cases
      summarize/
        prompt.md
        schema.json
        VERSION                       # 2.0.0
        CHANGELOG.md
        tests/
          cases.yaml
    evals/
      golden-set.yaml                 # bundle-level eval cases
      thresholds.yaml                 # pass thresholds per metric
envs/
  dev.pins.yaml
  staging.pins.yaml
  prod.pins.yaml
```

Rationale:

- Workflow and every prompt it calls are in one directory tree. A `git log -- workflows/ticket-triage/` shows the full history of the executable unit.
- Each component has its own SemVer so a prompt-only bugfix does not force a workflow version bump.
- The bundle is the unit of deployment. Environments pin bundles, not components.

### 2.3 Release-bundle manifests

Three artifacts: `workflow.yaml` header, `bundle.yaml`, `envs/*.pins.yaml`. Shown below for `ticket-triage` bundle `1.4.0`.

#### 2.3.1 Workflow manifest header

```yaml
# workflows/ticket-triage/workflow/workflow.yaml (header)
apiVersion: workflow.local/v1
kind: Workflow
metadata:
  name: ticket-triage
  version: 1.4.0
spec:
  inputs:
    - name: ticket_text
      type: string
  outputs:
    - name: queue
      type: string
    - name: priority
      type: enum[low,normal,high]
  prompts:
    # EXACT pins. No ^ or ~ allowed in this file in prod.
    - ref: classify
      version: 1.2.0
      sha256: 9a8b7c6d5e4f3a2b1c0d9e8f7a6b5c4d3e2f1a0b9c8d7e6f5a4b3c2d1e0f9a8b
    - ref: summarize
      version: 2.0.0
      sha256: 1f2e3d4c5b6a79887766554433221100ffeeddccbbaa99887766554433221100
  nodes:
    - id: classify_node
      calls: prompts.classify@1.2.0
    - id: summarize_node
      calls: prompts.summarize@2.0.0
    - id: route_node
      reads: [$.classify_node.output.queue, $.summarize_node.output.result.summary]
```

The `sha256` on each prompt is content-addressed. If the prompt file is edited without bumping its `VERSION`, CI fails the hash check (see §3).

#### 2.3.2 Bundle manifest

```yaml
# workflows/ticket-triage/bundle.yaml
apiVersion: workflow.local/v1
kind: Bundle
metadata:
  name: ticket-triage
  version: 1.4.0          # BUNDLE SemVer, see §2.4 for rules
  released: 2026-12-04
  owner: ai-platform@example.com
spec:
  workflow:
    version: 1.4.0
    sha256: aa11bb22cc33dd44ee55ff66aa77bb88cc99dd00ee11ff22aa33bb44cc55dd66
  prompts:
    - ref: classify
      version: 1.2.0
      sha256: 9a8b7c6d5e4f3a2b1c0d9e8f7a6b5c4d3e2f1a0b9c8d7e6f5a4b3c2d1e0f9a8b
    - ref: summarize
      version: 2.0.0
      sha256: 1f2e3d4c5b6a79887766554433221100ffeeddccbbaa99887766554433221100
  evals:
    golden_set: evals/golden-set.yaml
    thresholds:
      accuracy_min: 0.82
      p95_latency_ms_max: 4500
      cost_per_call_usd_max: 0.012
  rollback:
    previous_version: 1.3.2
    trigger_metrics:
      - name: accuracy
        op: "<"
        value: 0.78
        window: 15m
      - name: error_rate
        op: ">"
        value: 0.05
        window: 5m
```

#### 2.3.3 Environment pin file

```yaml
# envs/prod.pins.yaml
apiVersion: workflow.local/v1
kind: EnvPins
metadata:
  env: prod
spec:
  bundles:
    - name: ticket-triage
      version: 1.4.0
      channel: stable
    - name: refund-approver
      version: 0.9.1
      channel: stable
```

Promotion to prod = PR that edits `prod.pins.yaml`. Rollback = PR that edits `prod.pins.yaml`. Nothing else.

### 2.4 Bundle SemVer — strictness-takes-precedence rule

The bundle version is the STRICTEST change across the workflow spec and every pinned prompt. If the workflow is a PATCH but any prompt is MAJOR, the bundle is MAJOR. This is the whole point: downstream consumers only need to read one number.

SemVer 2.0.0 defines MAJOR / MINOR / PATCH by API compatibility. For a workflow + prompt bundle, the "API" is (a) the workflow's declared inputs and outputs, and (b) each prompt's input variables and response schema.

| Edit kind                                                               | Workflow level | Prompt level | **Bundle level** |
|-------------------------------------------------------------------------|----------------|--------------|------------------|
| Typo fix in prompt copy, no schema change                               | —              | PATCH        | PATCH            |
| Workflow retry policy tuned from 2 to 3 attempts                        | PATCH          | —            | PATCH            |
| New optional prompt variable with safe default                          | —              | MINOR        | MINOR            |
| Workflow adds new optional output field                                 | MINOR          | —            | MINOR            |
| Workflow adds new node that calls existing prompt, no I/O change        | MINOR          | —            | MINOR            |
| Prompt response schema adds required field                              | —              | MAJOR        | **MAJOR**        |
| Prompt input variable renamed                                           | —              | MAJOR        | **MAJOR**        |
| Workflow changes an output type (string -> enum)                        | MAJOR          | —            | **MAJOR**        |
| Workflow removes an input                                                | MAJOR          | —            | **MAJOR**        |
| Model swap, same prompt text, same schema, eval score within threshold  | —              | PATCH        | PATCH            |
| Model swap, eval score moves > 2% absolute (behavior shift)             | —              | MINOR        | MINOR            |
| Prompt + workflow edited together: prompt MAJOR, workflow PATCH         | PATCH          | MAJOR        | **MAJOR**        |

Decision rule: `bundle_level = max(workflow_level, max(prompt_levels))` where MAJOR > MINOR > PATCH. Strictness wins. There is no averaging.

Edge case — security patch to a prompt that fixes a jailbreak without changing I/O: bump prompt PATCH, bump bundle PATCH, mark `security: true` in the changelog entry (Keep a Changelog "Security" section). Deploy via normal promotion unless the finding is severity >= High, in which case use the fast-track path from exercise-01.

### 2.5 Worked rollback — bundle v2.0.0 misbehaves, revert to v1.3.2

Scenario. Bundle `ticket-triage@2.0.0` ships Monday 09:00. It includes prompt `classify@2.0.0`, which switched the output enum from `{low, normal, high}` to `{P3, P2, P1}` to align with the ticketing tool. Workflow routing was updated accordingly (that is why the bundle is MAJOR). At 09:12, prod eval tripwire fires: accuracy drops from 0.87 to 0.61 on the golden set. Error rate on `/triage` holds steady — the model is confidently returning wrong priorities because the examples in the new prompt leaked the test-case distribution.

Rollback target: `ticket-triage@1.3.2` (last known-good, ran clean for 11 days before `2.0.0` ship).

#### 2.5.1 Pin-file diff

```diff
--- a/envs/prod.pins.yaml
+++ b/envs/prod.pins.yaml
@@ -5,7 +5,8 @@ metadata:
 spec:
   bundles:
     - name: ticket-triage
-      version: 2.0.0
+      version: 1.3.2
       channel: stable
+      rollback_from: 2.0.0
+      rollback_reason: "eval accuracy 0.61 < threshold 0.82, window 15m"
     - name: refund-approver
       version: 0.9.1
       channel: stable
```

#### 2.5.2 Commands

```bash
# 1. Open rollback PR from a named branch (never rollback from main directly).
git switch -c rollback/ticket-triage-2.0.0-to-1.3.2

# 2. Edit the pin file (diff above) and commit.
git commit -am "rollback(prod): ticket-triage 2.0.0 -> 1.3.2 (accuracy regression)"

# 3. Push and open PR with the RELEASE_NOTE_ROLLBACK template.
git push -u origin rollback/ticket-triage-2.0.0-to-1.3.2
gh pr create --title "rollback(prod): ticket-triage 2.0.0 -> 1.3.2" \
             --body-file .github/pull_request_templates/rollback.md \
             --label rollback,prod,p1

# 4. Expedited review (one on-call approver). Merge.
# 5. CD pipeline detects pin change, re-resolves bundle, swaps the active
#    workflow revision in n8n / Copilot Studio to the 1.3.2 artifact.
# 6. Post-rollback eval runs automatically against the golden set.
```

For a no-code platform where the deploy is a UI action instead of a pipeline, the equivalent click path is: Admin -> Environments -> prod -> Bundles -> ticket-triage -> Set version -> 1.3.2 -> Confirm. The PR still lands in Git so the pin file remains the source of truth (see §2.7).

#### 2.5.3 Eval checkpoints

Three checkpoints bracket the rollback.

1. **Rollback trigger (automatic).** Prod eval job runs every 5 minutes against a 50-case golden set. Threshold: `accuracy >= 0.82` over a 15 minute window. Breach pages the on-call and posts the rollback PR template to the team channel.
2. **Pre-merge check (automatic).** CI re-runs the golden set against bundle `1.3.2` in a dev worker to confirm the rollback target still passes. If `1.3.2` also fails (shared dependency rot), stop and escalate — do not blindly roll back.
3. **Post-rollback check (automatic + human).** After the pin merges, prod eval runs within 10 minutes. Accuracy must recover to the 1.3.2 baseline (0.87 +/- 0.03). On-call confirms in the incident channel. If not recovered, treat as a new incident, not a successful rollback.

### 2.6 Stakeholder release note — template and worked example

Release notes go to non-engineering stakeholders (support leads, ops managers, legal). Rules: plain English, name a specific owner, give a measurable before/after, state the rollback trigger, list a contact. No jargon. No internal version strings in the first paragraph.

#### 2.6.1 Template

```markdown
# Ticket Triage — version <BUNDLE_VERSION> — <DATE>

## What changed, in one sentence
<One plain-English sentence. No acronyms.>

## Who is affected
<Teams, user segments, regions.>

## Measurable impact
- Before: <metric with baseline number>
- After: <metric with new number, measured on <N> cases>

## Owner
<Full name, team, email.>

## If it goes wrong
We will roll back automatically if <metric> drops below <threshold> for <window>.
Rollback target: <previous bundle version>.
Human override: contact <on-call rotation name> via <channel>.

## Who to contact
- Questions about the change: <owner>
- Operational issues: <on-call>
- Billing or cost questions: <finance partner>
```

#### 2.6.2 Worked example

```markdown
# Ticket Triage — version 1.4.0 — 2026-12-04

## What changed, in one sentence
Tickets that mention refunds are now sent straight to the Payments queue instead of waiting in General Support first.

## Who is affected
Customer Support agents on the Tier-1 Payments team. US and EU only. Enterprise accounts
are excluded for one more week while we validate.

## Measurable impact
- Before: 38% of refund tickets reached Payments within 10 minutes (measured on 1,200
  tickets over the last 14 days).
- After: 71% of refund tickets reached Payments within 10 minutes (measured on 300
  staging-replay tickets from the same period).
- Expected cost change: +$0.001 per ticket (one extra model call), about $42/month at
  current volume.

## Owner
Priya Rao, AI Platform, priya.rao@example.com.

## If it goes wrong
We will roll back automatically if routing accuracy on the golden set drops below 0.82
for 15 minutes. Rollback target: version 1.3.2 (the version that ran for the prior 11
days). Human override: page the AI Platform on-call via #aiops-oncall in Slack.

## Who to contact
- Questions about the change: Priya Rao (priya.rao@example.com)
- Operational issues: #aiops-oncall
- Billing or cost questions: Finance partner — Lee Chen (lee.chen@example.com)
```

Notice: no jargon ("prompt", "SemVer", "SHA256" absent). Numbers are specific and sourced. The rollback trigger is concrete, not aspirational.

### 2.7 Co-versioning when prompts live in a no-code platform

Copilot Studio, n8n cloud, and similar tools store prompts inside the platform. The authoritative copy is the platform's. Full file-backing is not always possible. The co-versioning rules still apply; they just operate on an exported artifact.

Convention:

1. **Export on every change.** On save in the platform, export the topic / prompt as the platform's native format (e.g. YAML for Copilot Studio topics, JSON for n8n credentials-stripped workflows). Commit the export to the same repo under `workflows/<name>/platform-export/`.
2. **Hash check.** CI computes SHA256 over the exported artifact after re-exporting from the platform via API. If the hash in `bundle.yaml` does not match the current platform hash, CI fails: "platform drift detected — re-export and bump version". This catches hand-edits in the UI that bypass Git.
3. **Shadow versioning.** The repo copy is the shadow. It is tagged with the same SemVer as if it were the authoritative source. Deployments reference the shadow version; promotion between envs calls the platform API with the exported artifact to materialize the correct revision.
4. **One-way-door guard.** If the platform cannot re-import a specific prior version (some platforms discard history), the shadow export is the only record. Mark such components `restore_from_shadow: true` in `bundle.yaml` so rollback runners know to push the file back into the platform instead of calling a platform-side rollback API that will not work.

Minimal shadow layout:

```
workflows/ticket-triage/
  platform-export/
    copilot-studio/
      ticket-triage-topic.yaml            # exported topic
      ticket-triage-topic.sha256          # hash of the above
      VERSION                             # mirrors the bundle version at export time
      EXPORTED_AT                         # ISO-8601 timestamp
      EXPORTED_BY                         # user or service account
```

For Copilot Studio, export is solution-based (the agent is packaged inside a Dataverse/Power Platform solution zip, not a single REST endpoint returning a revision ID) — see https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-solutions-import-export. For n8n see https://docs.n8n.io/ (follow the "Workflows / Export and import" sections).

## 3. Validation steps

Run these before merging any bundle change, and as CI gates on every PR that touches `workflows/` or `envs/`.

1. **Hash consistency.** Compute SHA256 for each prompt file and the workflow file. Compare to the hashes in `bundle.yaml`. Any mismatch fails CI with "unversioned edit detected".
2. **Exact-pin lint.** Fail CI if any file under `workflows/*/workflow/workflow.yaml` references a prompt with `^` or `~` in its version pin. Floating pins are allowed only in `envs/dev.pins.yaml`.
3. **Monotonic SemVer.** For each component (workflow, each prompt, bundle), the new version must be strictly greater than the previous git-tagged version. No re-use, no decrements.
4. **Bundle strictness check.** CI computes `max(workflow_level_bump, max(prompt_level_bumps))` from diffs against the previous bundle tag. If the bundle's declared bump is less strict than computed, fail with "bundle under-bumped — strictness rule violated".
5. **Changelog entries.** Each bumped component must have a corresponding Keep a Changelog entry (Added / Changed / Deprecated / Removed / Fixed / Security). Missing entry fails CI.
6. **Schema compatibility.** For MINOR prompt bumps, run the previous version's eval cases against the new prompt. A regression beyond thresholds in `bundle.yaml.spec.evals.thresholds` forces re-classification as MAJOR.
7. **Env promotion gate.** PRs that edit `envs/prod.pins.yaml` must reference a bundle version that has (a) passed staging evals within the last 7 days and (b) a signed release note artifact attached to the PR.
8. **Rollback rehearsal.** Once per quarter, pick a random recent bundle version and run the rollback runbook end-to-end in staging. Record time-to-rollback. Target: under 5 minutes from trigger to healthy post-eval.
9. **Platform-export drift.** For no-code components, CI re-exports the artifact from the platform (service account), recomputes SHA256, compares to `platform-export/*.sha256`. Any drift fails CI.
10. **Release-note gate.** For MAJOR bundle bumps, require the stakeholder release note file in the PR (`RELEASE_NOTE_<version>.md`). Template check enforces presence of owner, rollback trigger, and measurable impact.

## 4. Rubric and review checklist

| Criterion                                                                 | Pass                                                                                                 | Fail                                                                                             |
|---------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| Workflow and prompts versioned together                                    | Bundle manifest pins exact prompt versions + SHA256; env pin references bundle version only.         | Env pin references individual prompt or workflow files; floating pins in prod.                   |
| Repo layout matches co-versioning layout                                  | `workflows/<name>/{workflow,prompts,evals,bundle.yaml}` with per-component VERSION and CHANGELOG.    | Prompts live outside the workflow tree, or no per-component VERSION files.                       |
| Bundle SemVer follows strictness rule                                     | Bundle level = max across workflow and all prompts; documented in `bundle.yaml`.                     | Bundle under-bumped (e.g. prompt MAJOR, bundle MINOR) or arbitrary bundle numbers.               |
| Exact pins enforced in prod                                                | CI lint blocks `^` / `~` in `workflow.yaml` prompt refs.                                             | Workflow uses floating MAJOR pin; auto-resolution to a newer prompt possible.                    |
| Rollback is a single-file pin change                                      | Diff on `envs/prod.pins.yaml` is one version line + reason field; no component-level edits needed.   | Rollback requires editing multiple component versions or re-running build.                       |
| Rollback trigger is concrete and automated                                | Thresholds defined in `bundle.yaml.spec.rollback.trigger_metrics` with metric, op, value, window.    | Rollback trigger is "if it looks bad" or absent.                                                 |
| Eval checkpoints bracket the rollback                                     | Pre-trigger, pre-merge (target verified), post-rollback (recovery verified) all automated.           | Only one checkpoint, or human-in-the-loop with no SLA.                                           |
| Release note is stakeholder-ready                                         | Plain English, named owner with email, measurable before/after numbers, concrete rollback trigger.   | Mentions "prompt", "SemVer", or internal version strings in first paragraph; missing owner.      |
| No-code platform co-versioning covered                                    | Export + SHA256 hash check + shadow repo path + drift CI gate, with `restore_from_shadow` escape.    | Platform prompts treated as source of truth with no export, or no drift detection.               |
| Changelogs follow Keep a Changelog                                        | Added / Changed / Deprecated / Removed / Fixed / Security sections used per bump.                    | Freeform "updated stuff" entries or missing changelog for a version bump.                        |
| Failure modes named with mechanism                                        | Both drift scenarios (new required field, prompt MAJOR schema change) identified with routing impact.| Only generic "things can break" hand-waving.                                                     |

## 5. Common mistakes

1. **Floating pins in the workflow manifest.** Writing `prompts.summarize@^1` resolves to the latest 1.x at deploy time. A MINOR prompt bump reaches prod with no bundle change, and reproducibility is lost. Fix: exact pins only in `workflow.yaml`; reserve floating pins for `envs/dev.pins.yaml` exploration.
2. **Bundle under-bump.** Prompt goes MAJOR but the bundle is marked MINOR because "the workflow didn't change much". Consumers see a MINOR and expect additive behavior. Fix: strictness-takes-precedence rule; CI computes and enforces.
3. **Rolling back components instead of the bundle.** Operator edits one prompt version in `prod.pins.yaml` to revert "just that one". Produces a configuration no test has ever run. Fix: rollback changes the bundle version only; the bundle is the unit of deployment.
4. **No SHA256 hash check.** Someone edits a prompt file after it has been tagged, forgets to bump the version, and the change silently reaches prod. Fix: content-addressed hashes in `bundle.yaml` with CI enforcement.
5. **Release note full of jargon.** "Bumped classify@1.2.0 and refactored the router SemVer MAJOR" tells support leads nothing. Fix: template with required plain-English fields, named owner, measurable impact.
6. **No rollback rehearsal.** The first time anyone runs the rollback runbook is during an incident. Steps are wrong, pins have moved, nobody knows the on-call channel. Fix: quarterly rehearsal in staging with time-to-rollback SLA.
7. **Platform drift ignored.** Someone hand-edits a Copilot Studio topic in the UI. The repo export is stale. The next deploy wipes the hand-edit or, worse, cannot reproduce the running behavior. Fix: scheduled re-export + hash check CI gate + an ADR forbidding UI hand-edits in staging / prod environments.

## 6. References

- SemVer 2.0.0 — https://semver.org/
- Keep a Changelog — https://keepachangelog.com/
- OWASP Top 10 for LLM Applications — https://owasp.org/www-project-top-10-for-large-language-model-applications/
- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- NIST AI Risk Management Framework — https://www.nist.gov/itl/ai-risk-management-framework
- MITRE ATLAS — https://atlas.mitre.org/
- n8n documentation — https://docs.n8n.io/
- Microsoft Copilot Studio documentation — https://learn.microsoft.com/en-us/microsoft-copilot-studio/
