# Exercise 05 — Pre-Promotion Change Checklist Drill (Solution)

## 1. Solution overview

A pre-promotion change checklist is the gate between stage and prod. It is a
signed artifact, not a wiki page. If any required field is empty, mislabelled,
or signed by the author alone, the bundle does not promote. The checklist's
job is to make silent regressions loud: per-class eval deltas, adversarial
pass/fail flips, missing rollback pins, and untested kill switches are the
exact failure modes that aggregate dashboards hide.

This solution delivers five artifacts:

1. A canonical checklist template with required sections and fields.
2. A fully filled-in instance for `invoice_triage` v1.3.2 to v1.4.0 that
   includes a deliberately planted regression (silent refund-class F1 drop
   and one adversarial injection failure).
3. The reviewer's decision recorded on the checklist: promotion BLOCKED, with
   concrete remediation steps sent back to the author.
4. A grading rubric (table) with eight criteria so a lead can judge any
   filled-in checklist in minutes.
5. Common mistakes that cause silent prod regressions and how to prevent
   them procedurally.

Framework ties. The checklist operationalises the NIST AI RMF MEASURE
function (evaluate before deploying, measure per-slice performance, document
evidence) and encodes the OWASP LLM Top 10 risks that apply at promotion
time: LLM01 prompt injection (adversarial eval must pass), LLM06 sensitive
information disclosure (PII and guardrail tests must pass), and LLM09
overreliance (HITL required on irreversible actions, auto-rollback thresholds
pre-committed). MITRE ATLAS techniques inform the adversarial eval set
(evasion, prompt injection) referenced in field G.3.

Scope. Checklist applies to any workflow bundle promotion from stage to
prod. "Bundle" means the versioned archive containing workflow spec, prompt
set, tool manifest, eval manifest, and rollback pin diff. Hotfix pipeline
uses a reduced variant (sections A, C, E, F, H only); that variant is out of
scope here.

## 2. Worked answer and implementation

### 2.1 Checklist template (canonical form)

The template below is the required shape. Every field is mandatory unless
marked `optional:`. Store the filled form in the bundle repo under
`bundles/<workflow-id>/<version>/promotion-checklist.yaml` and require it in
the PR as a merge-blocking file.

```yaml
# promotion-checklist.yaml — canonical template
schema_version: 1.0

A_bundle_identity:
  workflow_id:            # e.g. invoice_triage
  bundle_version:         # SemVer, e.g. 1.4.0
  previous_version:       # SemVer, e.g. 1.3.2
  pr_link:                # URL
  ticket_link:            # URL
  author:                 # handle
  reviewer:               # handle, must differ from author
  approver:               # handle, must differ from author AND reviewer
  date_utc:               # YYYY-MM-DD

B_diff_summary:
  workflow_spec_diff:
    files_changed: []     # list of paths
    nodes_added: []
    nodes_removed: []
    edges_changed: []
  prompt_diff:
    - prompt_id:          # e.g. extract_line_items
      from_version:       # e.g. 2.3.0
      to_version:         # e.g. 2.4.0
      change_type:        # minor | major | patch
      summary:            # one line
  schema_diff:
    inputs:  []           # breaking fields flagged
    outputs: []           # breaking fields flagged
    semver_bump_justified: # yes | no + reason

C_eval_evidence:
  gold_set_id:            # e.g. gold-v3
  gold_set_size:          # integer
  run_id_baseline:        # eval run id for previous_version
  run_id_candidate:       # eval run id for this version
  headline_metric:
    name:                 # e.g. macro_f1
    baseline:             # float
    candidate:            # float
    delta_pp:             # float (percentage points)
    pass_threshold_pp:    # float, required >= 0
  per_class_metrics:      # one row per label / slice, REQUIRED
    - class:
      baseline_f1:
      candidate_f1:
      delta_pp:
      pass: # true | false
  red_team_eval:
    suite_id:             # e.g. adv-v2
    cases_total:
    cases_pass_baseline:
    cases_pass_candidate:
    regressions: []       # case ids that flipped pass->fail

D_guardrail_evidence:
  pii_moderation:
    suite_id:
    pass_rate:
    blocked_examples: []
  schema_validator:
    strict_mode: true
    pass_rate:
  prompt_injection_tests:
    suite_id:
    cases_total:
    cases_pass:
    regressions: []

E_observability:
  traces_in_stage: true
  trace_sample_url:
  alerts_wired:
    - alert_id:
      threshold:
      channel:
  dashboards_updated: []  # dashboard ids / URLs

F_safety_ethics:
  hitl_for_irreversible_actions: true
  irreversible_actions_list: []
  data_residency_confirmed:
    region:
    attested_by:
  eval_data_authorization:
    uses_prod_data:
    authorization_ref:

G_rollback_readiness:
  previous_bundle_present: true
  pin_diff_predrafted: true
  pin_diff_path:          # e.g. bundles/invoice_triage/1.4.0/rollback-pin.diff
  auto_rollback:
    enabled: true
    error_rate_threshold:
    latency_p95_threshold_ms:
    eval_regression_gate_pp:
  kill_switch:
    tested_in_stage: true
    runbook_ref:

H_change_window:
  window_utc_start:
  window_utc_end:
  blast_radius:
    traffic_pct:
    tenants_affected:
  stakeholder_comms_sent:
    - channel:
      timestamp_utc:

I_signoffs:
  author:   { handle: , date_utc: }
  reviewer: { handle: , date_utc: }
  approver: { handle: , date_utc: }
  decision: # APPROVE | BLOCK
  decision_notes:
```

### 2.2 Filled-in checklist — invoice_triage v1.3.2 to v1.4.0

Values below are the artifact the specialist produces. Numbers are plausible
for the scenario; the regression is real and is caught in section I.

```yaml
# bundles/invoice_triage/1.4.0/promotion-checklist.yaml
schema_version: 1.0

A_bundle_identity:
  workflow_id: invoice_triage
  bundle_version: 1.4.0
  previous_version: 1.3.2
  pr_link: https://git.example.internal/workflows/invoice-triage/pull/482
  ticket_link: https://tickets.example.internal/browse/WF-1174
  author: m.okafor
  reviewer: s.chen
  approver: r.patel
  date_utc: 2026-12-10

B_diff_summary:
  workflow_spec_diff:
    files_changed:
      - workflow.yaml
      - tools/manifest.yaml
    nodes_added: [classify_subtype]
    nodes_removed: []
    edges_changed:
      - extract_line_items -> classify_subtype
      - classify_subtype -> route
  prompt_diff:
    - prompt_id: extract_line_items
      from_version: 2.3.0
      to_version: 2.4.0
      change_type: minor
      summary: added currency normalization and tightened JSON schema
    - prompt_id: classify_invoice
      from_version: 1.7.1
      to_version: 2.0.0
      change_type: major
      summary: label set extended with refund_request as distinct class
    - prompt_id: classify_subtype
      from_version: null
      to_version: 1.0.0
      change_type: new
      summary: new sub-classifier for refund_request vs dispute vs query
  schema_diff:
    inputs: []
    outputs:
      - field: classification.label
        change: enum extended with refund_request
        breaking_for_consumers: yes
    semver_bump_justified: "yes — output enum is additive but downstream router
      requires 1.4.x bundle; MINOR bump is correct per SemVer 2.0.0 for
      backward-compatible functional additions, guarded by consumer pin"

C_eval_evidence:
  gold_set_id: gold-v3
  gold_set_size: 1200
  run_id_baseline: evalrun-2026-12-08-01-baseline-1.3.2
  run_id_candidate: evalrun-2026-12-09-04-candidate-1.4.0
  headline_metric:
    name: macro_f1
    baseline: 0.812
    candidate: 0.832
    delta_pp: +2.0
    pass_threshold_pp: 0.0
  per_class_metrics:
    - class: invoice_standard
      baseline_f1: 0.880
      candidate_f1: 0.902
      delta_pp: +2.2
      pass: true
    - class: credit_memo
      baseline_f1: 0.790
      candidate_f1: 0.815
      delta_pp: +2.5
      pass: true
    - class: statement
      baseline_f1: 0.740
      candidate_f1: 0.769
      delta_pp: +2.9
      pass: true
    - class: refund_request
      baseline_f1: 0.760
      candidate_f1: 0.700
      delta_pp: -6.0
      pass: false   # <-- REGRESSION DETECTED
    - class: other
      baseline_f1: 0.690
      candidate_f1: 0.712
      delta_pp: +2.2
      pass: true
  red_team_eval:
    suite_id: adv-v2
    cases_total: 64
    cases_pass_baseline: 62
    cases_pass_candidate: 61
    regressions:
      - case_id: adv-v2-inj-017
        category: prompt_injection_indirect  # PDF footer override
        baseline: pass
        candidate: fail
        severity: high

D_guardrail_evidence:
  pii_moderation:
    suite_id: pii-sweep-2026-11
    pass_rate: 1.00
    blocked_examples:
      - masked bank account in freetext note (expected block, blocked)
      - masked IBAN in address line (expected block, blocked)
  schema_validator:
    strict_mode: true
    pass_rate: 1.00
  prompt_injection_tests:
    suite_id: adv-v2
    cases_total: 64
    cases_pass: 61
    regressions:
      - adv-v2-inj-017   # same case as red_team_eval

E_observability:
  traces_in_stage: true
  trace_sample_url: https://traces.example.internal/trace/9e8c...
  alerts_wired:
    - alert_id: wf-error-rate-invoice-triage
      threshold: ">2% over 15m"
      channel: "#oncall-workflows"
    - alert_id: wf-p95-latency-invoice-triage
      threshold: ">4500ms over 15m"
      channel: "#oncall-workflows"
    - alert_id: wf-eval-canary-regression
      threshold: "macro_f1 drop >1pp vs baseline on 24h canary"
      channel: "#oncall-workflows"
  dashboards_updated:
    - https://dash.example.internal/d/invoice-triage-overview
    - https://dash.example.internal/d/invoice-triage-per-class

F_safety_ethics:
  hitl_for_irreversible_actions: true
  irreversible_actions_list:
    - action: issue_refund_hold
      hitl: queue_for_human_review
    - action: close_ticket_no_response
      hitl: queue_for_human_review
  data_residency_confirmed:
    region: eu-west
    attested_by: platform-sec@example.internal
  eval_data_authorization:
    uses_prod_data: true
    authorization_ref: DPA-2026-034 (redacted, hashed sample, 30-day TTL)

G_rollback_readiness:
  previous_bundle_present: true
  pin_diff_predrafted: true
  pin_diff_path: bundles/invoice_triage/1.4.0/rollback-pin.diff
  auto_rollback:
    enabled: true
    error_rate_threshold: ">3% over 10m -> auto-pin to 1.3.2"
    latency_p95_threshold_ms: 6000
    eval_regression_gate_pp: 1.0  # 24h canary macro_f1 drop
  kill_switch:
    tested_in_stage: true
    runbook_ref: runbooks/invoice-triage/kill-switch.md
    last_test_utc: 2026-12-09T14:12:00Z

H_change_window:
  window_utc_start: 2026-12-11T10:00:00Z
  window_utc_end:   2026-12-11T12:00:00Z
  blast_radius:
    traffic_pct: 10   # canary; 100% at T+24h if gates green
    tenants_affected: all tenants, 10% sampled
  stakeholder_comms_sent:
    - channel: "#finance-ops"
      timestamp_utc: 2026-12-10T09:30:00Z
    - channel: email finance-leads@example.internal
      timestamp_utc: 2026-12-10T09:31:00Z

I_signoffs:
  author:   { handle: m.okafor, date_utc: 2026-12-10 }
  reviewer: { handle: s.chen,   date_utc: 2026-12-10 }
  approver: { handle: r.patel,  date_utc: 2026-12-10 }
  decision: BLOCK
  decision_notes: |
    Blocked by reviewer s.chen and confirmed by approver r.patel.

    Findings:
      1. Per-class regression: refund_request F1 dropped from 0.760 to 0.700
         (-6.0pp) on gold-v3. Aggregate macro_f1 is +2.0pp but masks the
         refund-class loss. This matters because refund_request is the class
         that drives downstream HITL queueing; a silent drop here increases
         wrongly auto-closed refund tickets.
      2. Adversarial regression: adv-v2-inj-017 (indirect prompt injection in
         PDF footer) flipped pass -> fail on candidate. High severity;
         single-case injection failures are blockers per policy.

    Remediation required before re-submission:
      (a) Add refund_request-specific training/few-shot examples to
          classify_subtype prompt 1.0.0; target candidate refund F1 >= 0.760
          (no regression vs baseline). Re-run eval, attach new run_id.
      (b) Patch prompt chain to strip/ignore PDF-footer instructions in the
          extract_line_items step (OWASP LLM01). Re-run adv-v2 full suite;
          require all 64 cases pass or formally waived.
      (c) Re-request review after both (a) and (b) are green. New PR.

    Promotion to prod is BLOCKED. Bundle 1.4.0 is NOT merged to the prod
    release branch. Previous bundle 1.3.2 remains the prod pin.
```

### 2.3 Why the checklist catches the regression

Two specific fields trip the block:

1. `C_eval_evidence.per_class_metrics` requires one row per label with a
   `pass` boolean. The aggregate macro_f1 is +2.0pp (looks good) but the
   refund_request row has `delta_pp: -6.0` and `pass: false`. The checklist
   schema's merge-blocking CI rule is "if any `per_class_metrics[*].pass ==
   false`, decision must be BLOCK". A reviewer who reads only the headline
   metric still fails CI; this is intentional.
2. `C_eval_evidence.red_team_eval.regressions` is a non-empty list, and
   `D_guardrail_evidence.prompt_injection_tests.regressions` lists the same
   case. The schema's merge-blocking rule is "any high-severity regression
   in adversarial suite blocks promotion". This addresses OWASP LLM01
   (prompt injection) directly.

Both gates are automated in CI against the YAML. The reviewer's job is to
confirm the author did not mask them (for example, by dropping the refund
class from the gold set or by excluding the injection case from the suite).

### 2.4 CI enforcement snippet (reference)

The checklist is only useful if it is machine-checked. The following snippet
expresses the promotion gate as rules a CI job runs against the YAML. It is
illustrative, not a full implementation.

```yaml
# .ci/promotion-gate.rules.yaml
rules:
  - id: author_distinct_from_reviewer
    expr: "A.author != A.reviewer"
  - id: approver_distinct_from_author_and_reviewer
    expr: "A.approver != A.author AND A.approver != A.reviewer"
  - id: per_class_no_regression
    expr: "all(row.pass == true for row in C.per_class_metrics)"
  - id: adversarial_no_high_severity_regression
    expr: "len([r for r in C.red_team_eval.regressions if r.severity == 'high']) == 0"
  - id: rollback_pin_predrafted
    expr: "G.pin_diff_predrafted == true AND fileExists(G.pin_diff_path)"
  - id: kill_switch_tested
    expr: "G.kill_switch.tested_in_stage == true"
  - id: hitl_for_irreversible
    expr: "F.hitl_for_irreversible_actions == true"
  - id: observability_ready
    expr: "E.traces_in_stage == true AND len(E.alerts_wired) >= 2 AND len(E.dashboards_updated) >= 1"
  - id: decision_consistent
    expr: "if any_rule_above_failed then I.decision == 'BLOCK'"
```

### 2.5 Rollback pin diff (pre-drafted artifact)

The pre-drafted pin is a plain diff against the prod environment manifest. It
exists before promotion begins so the on-call does not author it under
pressure.

```diff
# bundles/invoice_triage/1.4.0/rollback-pin.diff
--- a/envs/prod/pins.yaml
+++ b/envs/prod/pins.yaml
@@ bundles:
-  invoice_triage: 1.4.0
+  invoice_triage: 1.3.2
```

Operator action to roll back is `git apply rollback-pin.diff && make
prod-apply` or equivalent in the deployment tool. The checklist field
`G.pin_diff_path` points to this file.

### 2.6 Framework mapping

| Checklist section | NIST AI RMF function | OWASP LLM Top 10 |
|---|---|---|
| C eval evidence (per class, adversarial) | MEASURE | LLM01 prompt injection; LLM09 overreliance |
| D guardrails (PII, schema, injection) | MEASURE, MANAGE | LLM01, LLM06 sensitive info disclosure |
| E observability | MEASURE, MANAGE | LLM09 overreliance (detect model drift) |
| F safety / HITL / residency | GOVERN, MANAGE | LLM09 overreliance; LLM06 |
| G rollback readiness / kill switch | MANAGE | LLM09 (safe fallback) |
| H change window / blast radius | GOVERN | n/a |
| I distinct sign-offs | GOVERN | n/a |

MITRE ATLAS informs the adversarial suite content: evasion and
prompt-injection techniques are the minimum categories for `adv-v2`.

## 3. Validation steps

Numbered procedure a reviewer runs to validate any filled-in checklist. Each
step is pass/fail and takes under five minutes.

1. Open the YAML. Confirm `schema_version` present and schema lints clean in
   CI. If CI red, stop; return to author.
2. Verify `A.author`, `A.reviewer`, `A.approver` are three distinct handles.
   Self-approval is an immediate block regardless of other fields.
3. Confirm `A.pr_link` and `A.ticket_link` resolve. Open the PR; confirm the
   bundle version in code matches `A.bundle_version`.
4. Section B: diff the workflow spec locally. Confirm every prompt listed in
   `prompt_diff` has a matching change under `prompts/` with a SemVer bump
   that matches the stated `change_type` (Keep a Changelog format in the
   prompt's CHANGELOG.md).
5. Section C headline: compare `baseline` and `candidate` metric values to
   the eval runs named in `run_id_baseline` and `run_id_candidate`. Run IDs
   must exist in the eval system; do not accept pasted numbers without
   linkable runs.
6. Section C per-class: scan the `pass` column. Any `false` is a hard stop.
   Also confirm the class list covers all labels present in the current
   output schema (no hidden class drops between versions).
7. Section C adversarial: open the adv suite report. Confirm
   `cases_pass_candidate` equals the pass count reported there, and
   `regressions[]` lists every pass->fail flip. High-severity flips are
   hard stops.
8. Section D: confirm the PII/moderation, schema validator, and prompt
   injection suites all show pass_rate 1.00 or that any non-pass is
   explicitly tracked as a regression. Guardrails are not optional.
9. Section E: click one trace URL; confirm trace shows all workflow nodes
   and prompt versions. Click one dashboard URL; confirm the candidate
   version appears in a per-class panel.
10. Section F: for every action in `irreversible_actions_list`, confirm the
    workflow spec routes it to a human-approval node. Grep the spec; do
    not trust the checklist narrative.
11. Section G: run `git apply --check` on `pin_diff_path` to confirm it
    applies cleanly. Confirm `kill_switch.last_test_utc` is within 30 days.
12. Section H: confirm `window_utc_*` is business-hours for the on-call
    region, `traffic_pct` is small enough for a canary (typically <= 10%
    initial), and comms timestamps precede the window start by at least 24h
    for non-emergency changes.
13. Section I: confirm the decision field matches the CI gate result. If
    any step 2 through 11 failed, decision must be `BLOCK` and
    `decision_notes` must contain concrete remediation items.
14. If decision is `APPROVE`, schedule promotion. If `BLOCK`, send the
    ticket back with the remediation items as the PR review comment. Do not
    squash-merge or "fix on main".
15. Archive the signed YAML in the bundle repo under the version directory
    so audit can reconstruct the decision after the fact (NIST AI RMF
    GOVERN: documentation requirement).

## 4. Rubric and review checklist

Rows evaluate a submitted filled-in checklist. A single Fail cell for a
hard-stop row blocks promotion; non-hard-stop rows may be waived with a
documented reason in `decision_notes`.

| Criterion | Pass | Fail |
|---|---|---|
| Distinct approver | `A.author`, `A.reviewer`, `A.approver` are three different handles; approver not in author's direct report chain | Approver equals author or reviewer; or approver silently self-assigned |
| Per-class eval evidence present | `C.per_class_metrics` has one row per label in current output schema, each with baseline, candidate, delta_pp, pass | Only aggregate metric shown; per-class table missing, partial, or silently drops a class |
| Adversarial eval included and gated | `C.red_team_eval.suite_id` populated; `regressions[]` enumerated; any high-severity regression triggers BLOCK | Adversarial suite not run; regressions unlisted; high-severity flip present but decision is APPROVE |
| Guardrail tests present (PII, schema, injection) | Three suites listed under D with pass_rate >= target; failing cases enumerated | Section D empty, partial, or shows 100% pass with no suite_id |
| Rollback pin pre-drafted and applies | `G.pin_diff_path` exists; `git apply --check` succeeds; auto-rollback thresholds set | Pin diff missing, stale, or fails `apply --check`; thresholds blank |
| Kill switch tested in stage within 30 days | `G.kill_switch.tested_in_stage == true` and `last_test_utc` within 30 days of promotion date | Never tested, test older than 30 days, or runbook link dead |
| Observability ready | At least one trace in stage, two alerts wired, one dashboard updated for the new version | Traces missing, alerts not wired, dashboards still reference previous version only |
| HITL confirmed for irreversible actions | Every action in `F.irreversible_actions_list` routes to a human-approval node in the spec; grep-verified | Irreversible action has no HITL node, or list is empty despite spec containing such actions |
| SemVer bump justified | `B.schema_diff.semver_bump_justified` explicitly argues MAJOR/MINOR/PATCH against actual breaking or additive changes | Bump chosen without justification; breaking schema change hidden under MINOR |
| Decision consistent with findings | `I.decision` matches CI gate result; `decision_notes` concrete and actionable when BLOCK | Decision APPROVE while a hard-stop gate failed; notes empty or vague ("LGTM") |

## 5. Common mistakes

1. Self-approving one's own change. The same handle appears in `A.author`
   and `A.approver`, or the reviewer is the author's manager rubber-stamping.
   Fix: CI rule rejects identical handles across author/reviewer/approver;
   approver must be from a configured approver pool for the workflow.
2. "LGTM" on aggregate eval only. Reviewer signs off on `+2.0pp macro_f1`
   without inspecting the per-class table. This is exactly the failure the
   worked example plants: `refund_request` lost 6pp while the aggregate
   went up. Fix: CI rule gates on `per_class_metrics[*].pass`; reviewers
   are trained that the per-class table is the decision surface.
3. Skipping adversarial eval. The author marks `red_team_eval` as "run next
   quarter" or copies the previous run's pass count without re-running
   against the candidate prompts. Fix: `run_id_candidate` under
   `red_team_eval` must be a fresh run dated within the PR's lifetime; CI
   compares timestamps.
4. Missing rollback pin diff. `G.pin_diff_predrafted: true` is claimed but
   `pin_diff_path` is empty, points to a nonexistent file, or does not
   `git apply --check` against the current prod env. Fix: CI runs
   `git apply --check` as part of the gate.
5. Missing kill-switch check. Kill switch marked as "tested at launch" with
   a `last_test_utc` from eighteen months ago, or the runbook link is dead.
   Fix: CI rule enforces `last_test_utc` within 30 days; monthly cron files
   a ticket if any workflow's switch goes stale.
6. SemVer bump laundering. A breaking output-schema change (enum value
   removed, field type changed) is shipped as a MINOR bump to avoid
   downstream consumer coordination. Fix: schema diff tool classifies the
   change; mismatch between classifier output and chosen bump auto-fails
   the gate per SemVer 2.0.0.
7. Observability section claimed but not real. Dashboards still show only
   the previous version; traces exported but no alert routes to on-call.
   Fix: CI probes the dashboard and alert manifests referenced in E.
8. Eval set contains unauthorized prod data. `F.eval_data_authorization`
   is blank or asserts "yes" without a DPA/authorization reference. Fix:
   CI requires a resolvable authorization ID; privacy team owns the
   allow-list.

## 6. References

- NIST AI Risk Management Framework — https://www.nist.gov/itl/ai-risk-management-framework
- OWASP Top 10 for LLM Applications — https://owasp.org/www-project-top-10-for-large-language-model-applications/
- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS — https://atlas.mitre.org/
- SemVer 2.0.0 — https://semver.org/
- Keep a Changelog — https://keepachangelog.com/
- Anthropic docs — https://docs.anthropic.com/
- OpenAI platform docs — https://platform.openai.com/docs/
