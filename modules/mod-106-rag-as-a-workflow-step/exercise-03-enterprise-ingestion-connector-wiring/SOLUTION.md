# Exercise 03 — Enterprise Ingestion Connector Wiring (Solution)

> Reference solution for wiring a realistic set of enterprise ingestion connectors into the sanctioned platform's retrieval layer. The deliverable is a source-to-sink inventory, a wiring diagram, one worked connector config, a permissions-inheritance checklist, a failure runbook, and a defer-to-Platform-Eng table — enough to review with Platform Eng and Security before anything is turned on in production.

## Solution overview

An AI Workflow Specialist does **not** build connectors from scratch. The job is to pick the right connector type per source, document how permissions and refresh work, and make the failure modes visible. This solution assumes the sanctioned platform exposes one or more of: official vendor connectors, a vendor-managed ingestion service, or a generic REST/webhook ingestion endpoint. All config shapes below are **illustrative** — field names vary by platform (e.g., Microsoft Copilot Studio / Graph connectors, Google Agentspace / Vertex AI Search, AWS Bedrock Knowledge Bases, Azure AI Search skillsets, Glean, Elastic, etc.). Use the shapes to drive the conversation with your platform team, not as copy-paste config.

## Worked answer or implementation

### 1. Source-to-sink inventory

| Source | Connector type | Credential model | Inherits source ACLs into index? | Incremental sync | Refresh cadence (typical) | Primary failure mode |
|---|---|---|---|---|---|---|
| Confluence Cloud (spaces) | Official vendor connector (platform-provided) | OAuth 2.0 app with service principal; scoped to read-only `read:content` | Yes, if platform supports per-user query-time ACL; otherwise index-level filter by space | REST poll on `lastModified` + delete feed | Every 15–60 min | Auth token expiry; macro/XML drift |
| SharePoint Online / OneDrive for Business | Official Microsoft Graph connector (vendor-managed) | Entra ID (Azure AD) app registration, delegated or application permissions (`Sites.Read.All`, `Files.Read.All`) | Yes, via Graph connector ACL ingestion when enabled | Graph change notifications (webhooks) + delta query | Near-real-time via webhooks; delta fallback every 15 min | Throttling (429); large binary files |
| Google Drive (shared drives) | Official Google Workspace connector | OAuth 2.0 with domain-wide delegation, service account | Yes, if platform reads Drive ACLs; otherwise restrict to specific shared-drive IDs | `changes.list` API (change feed) + push notifications | Near-real-time via push; delta every 10–30 min | Token revocation; MIME-type coverage gaps |
| Public docs site (marketing/product docs) | Platform-hosted web crawler / sitemap connector | None (public) or shared API key if gated | No ACL concept — entire crawl is "all users" | Sitemap `lastmod` + conditional GET (`If-Modified-Since`, `ETag`) | Daily | Site redesign breaks selectors; soft 404s |
| Shared mailbox — release notes (M365 / Google) | Mailbox connector or IMAP/Graph polling | Service account on mailbox; read-only scope | Mailbox is shared → index is "all users with workflow access" | `receivedDateTime` modified-since poll or push subscription | Every 5–15 min | Mail rules reclassify messages; attachment parsing |
| Zendesk / ServiceNow tickets | Vendor-managed connector or polling REST | API key / OAuth with read-only agent role | Partial — most platforms index tickets as "internal only"; per-ticket ACLs rarely inherited | `updated_at` since cursor; webhook on ticket update where available | Every 5–30 min | PII in free-text fields; schema drift on custom fields |

Notes:

- "Inherits source ACLs" means the retrieval index will only return a chunk to user `U` if `U` has permission to the originating document in the source system. This is the default in Microsoft Graph connectors and in several vendor-managed platforms, but **not universal** — confirm per platform.
- "Vendor-managed" = the SaaS platform operates the connector; the specialist configures and monitors it. "Polling REST" = the platform provides a generic HTTP ingestion endpoint and you schedule a pull.

### 2. Wiring diagram (ASCII)

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                           SOURCE SYSTEMS (SoR)                                │
│                                                                               │
│   Confluence   SharePoint/OneDrive   Google Drive   Public Docs               │
│   Shared Mailbox   Zendesk/ServiceNow                                         │
└──────────────┬──────────────┬──────────────┬──────────────┬─────────────────┘
               │ OAuth        │ Graph        │ OAuth+SA     │ HTTPS crawl
               │ REST poll    │ webhook+delta│ change feed  │ sitemap
               ▼              ▼              ▼              ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                 CONNECTOR / INGESTION SERVICE (platform-owned)                │
│   - Auth, token refresh, retry/backoff, rate-limit handling                   │
│   - Change feed cursor per source                                             │
│   - [ACL CAPTURE #1]  pulls per-document principals from source               │
└──────────────┬───────────────────────────────────────────────────────────────┘
               ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│   PARSER  (HTML/XML/PDF/Office/Markdown → normalized text + structure)        │
│   - Macro stripping, table preservation, code-block preservation              │
│   - [REDACTION #1]  PII / secret regex scrub happens HERE (pre-chunk)         │
└──────────────┬───────────────────────────────────────────────────────────────┘
               ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│   CHUNKER  (size/overlap rules, heading-aware splits)                         │
│   - Emits (chunk_text, parent_doc_id, chunk_ordinal, section_path)            │
└──────────────┬───────────────────────────────────────────────────────────────┘
               ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│   EMBEDDING MODEL  (approved-list endpoint, batched)                          │
└──────────────┬───────────────────────────────────────────────────────────────┘
               ▼
┌─────────────────────────────┐        ┌───────────────────────────────────────┐
│   VECTOR INDEX              │◄──────►│   SIDECAR METADATA STORE              │
│   (chunk_id, vector,        │        │   source_id, acl_principals[],        │
│    doc_id, acl_hash)        │        │   space/site/drive_id, updated_at,    │
│                             │        │   visibility, labels, tenant_id       │
└──────────────┬──────────────┘        └───────────────────────┬───────────────┘
               │                                               │
               └─────────────┬─────────────────────────────────┘
                             ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│   RETRIEVAL API (workflow step)                                               │
│   - [ACL FILTER #2]  query-time filter: principal(user) ∈ acl_principals     │
│   - [REDACTION #2]  last-mile output redaction (if required by policy)       │
└──────────────────────────────────────────────────────────────────────────────┘
```

Two ACL capture/enforcement points and two redaction points are the design contract:

- **ACL capture #1** happens at ingestion so each chunk carries the source's principals.
- **ACL filter #2** happens at query time so a user never sees chunks they could not see in the source.
- **Redaction #1** (pre-chunk) is for broad PII/secret scrubs that should never enter the index.
- **Redaction #2** (post-retrieval) is for use-case-specific masks that depend on the caller or downstream step.

### 3. Worked example — Confluence Cloud connector config (illustrative)

The block below is a **shape**, not a real platform's schema. Field names will differ (e.g., Microsoft calls these `connection`, Google calls them `dataStore`, AWS calls them `dataSource`, Elastic calls them `index pipelines`). Use it to write the config your platform actually accepts.

```yaml
# illustrative — real field names vary by platform
connector:
  id: confluence-prod-eng-space
  type: confluence_cloud
  enabled: true

  endpoint:
    # Confluence Cloud REST API v2 base
    base_url_placeholder: "https://<your-tenant>.atlassian.net/wiki/api/v2"

  auth:
    model: oauth2_client_credentials
    # Secrets resolved from the platform vault; do NOT inline.
    client_id_ref: "vault://confluence/prod/client_id"
    client_secret_ref: "vault://confluence/prod/client_secret"
    scopes:
      - "read:page:confluence"
      - "read:space:confluence"
      - "read:attachment:confluence"
    token_refresh: automatic

  scope_filter:
    include_spaces:
      - "ENG"
      - "PROD"
      - "RELNOTES"
    exclude_spaces:
      - "HR"
      - "LEGAL"
    include_labels: ["public", "ga", "runbook"]
    exclude_labels: ["draft", "confidential", "internal-only"]

  incremental_sync:
    strategy: modified_since_poll
    cursor_field: "version.when"   # ISO-8601 timestamp of last edit
    poll_interval_minutes: 30
    deletions:
      strategy: tombstone_feed
      poll_interval_minutes: 60

  parser_hints:
    strip_confluence_macros: true     # drop {jira}, {toc}, {expand} wrappers
    preserve_code_blocks: true
    preserve_tables: true
    preserve_headings: true
    render_attachments:
      pdf: true
      office: true
      images: false                   # skip binary images by default

  redaction:
    pre_chunk_patterns:
      - name: email
        pattern: '[\w.+-]+@[\w-]+\.[\w.-]+'
        action: mask
      - name: aws_access_key
        pattern: 'AKIA[0-9A-Z]{16}'
        action: drop_document

  metadata_emit:                      # fields the index/sidecar store MUST receive
    - source_id                       # stable id: "confluence:<cloud_id>:<page_id>"
    - space_key
    - page_id
    - page_version
    - title
    - author_account_id
    - updated_at
    - visibility                      # "space" | "restricted" | "public"
    - labels
    - acl_principals                  # resolved group+user list for ACL filter
    - url                             # for citations in the retrieval step

  observability:
    emit_metrics: ["pages_seen", "pages_indexed", "pages_skipped", "parse_errors", "auth_refreshes"]
    on_error: route_to_platform_eng_queue
```

Walk-through:

- **Endpoint**: base URL is a placeholder because Confluence Cloud is tenant-scoped.
- **Auth**: OAuth 2.0 client credentials, with secrets *referenced* from a vault, never inlined. Token refresh is a platform concern.
- **Scope filter**: positive and negative space/label filters are the first line of defense against indexing HR or Legal content you are not cleared for.
- **Incremental sync**: modified-since polling on `version.when` plus a separate tombstone feed so deletions actually propagate.
- **Parser hints**: Confluence pages are full of macros that confuse chunkers; strip them pre-chunk. Preserve tables and code blocks because retrieval quality collapses when they are flattened.
- **Redaction**: pre-chunk patterns block known-shape secrets and mask emails before they hit the embedding model.
- **Metadata emit**: the list that the retrieval step depends on for citations and ACL filtering — `source_id`, `url`, `acl_principals`, `updated_at` are non-negotiable.

### 4. Permissions-inheritance checklist

For the retrieval index to respect source ACLs, **all** of the following must hold:

- The connector reads per-document principals from the source (users + groups), not just "is this public".
- The index or sidecar metadata store has a field (commonly `acl_principals` or equivalent) populated per chunk.
- The retrieval API resolves the **calling user**'s group membership at query time (via Entra ID / Google Directory / Okta) and intersects it with `acl_principals`.
- Group membership changes propagate on a defined cadence (hours, not weeks).
- Deletions and permission revocations in the source produce tombstones that remove or re-ACL affected chunks within the same cadence.
- There is a documented path to **audit** that user `U` cannot retrieve chunks from doc `D` when `U` loses access in the source.

If the platform does **not** support per-query ACL filtering:

| Fallback option | When to use | Trade-off |
|---|---|---|
| Document-level filtering (index only docs flagged public / all-hands) | Platform cannot resolve caller identity at query time | Shrinks the usable corpus; loses most of the ROI |
| Separate indexes per audience (eng-wide, all-hands, exec) | Audiences are coarse and stable | Operational cost; drift between indexes |
| Query-time metadata filter on `visibility: public` | As a hard default for all workflows | Prevents accidental exposure but is not a substitute for real ACLs |
| Defer the workflow | Source contains data classes the sponsor cannot clear for "all workflow users" | Correct answer when ACLs are truly required |

**Rule of thumb:** if you cannot answer "how does user `U` lose access to chunk `C` when they lose access in the source?" in one paragraph, the index is not safe for non-public content. Route to Platform Eng + Security before enabling production traffic.

### 5. Failure runbook

| Failure mode | Detection signal | Mitigation |
|---|---|---|
| Auth token / refresh token expired | Connector emits `auth_refreshes` failures; ingestion lag alarm | Rotate credential in vault; re-consent OAuth app; the specialist files a ticket, Platform Eng rotates |
| Source rate-limited (HTTP 429, throttling) | Spike in retry count; backoff metric; slower `pages_indexed` rate | Confirm connector honors `Retry-After`; lower poll frequency; request vendor rate-limit increase |
| Schema drift (new/removed fields, renamed macros) | Parse-error rate climbs on a single source; specific doc types fail | Pin parser version; add parser_hints exception; open ticket with connector owner |
| Oversized document (>N MB or >M tokens pre-chunk) | Document rejected with `size_exceeded`; appears in skip list | Split at ingestion (section-aware), or exclude by filter and link out instead of inlining |
| Binary attachment (image-only PDF, zip, video) | OCR/parse timeout; empty extracted text | Disable binary render for that type; emit a metadata-only stub with a link, not a chunk |
| Deleted doc still retrievable | QA probe: delete in source, query after N minutes, chunk still returned | Verify tombstone feed is enabled; shorten delete-propagation cadence; add scheduled reconciliation sweep |
| Permission change not reflected | Audit probe: revoke user access in source, user still retrieves chunk | Confirm group-cache TTL; force a re-sync; if gap > SLA, disable query path until fixed |
| Secret or PII indexed | Alert from pre-chunk redaction OR downstream DLP scan | Purge affected chunks; tighten `redaction.pre_chunk_patterns`; file a governance incident |
| Connector silently idle | No new `pages_seen` for > 2x poll interval | Alarm on freshness metric; restart connector; escalate to Platform Eng if persistent |

Every row should map to a runbook link and a named on-call, not just a description.

### 6. Defer-to-Platform-Eng table

| Thing a specialist might be tempted to build | Defer to | Why | Routing artifact |
|---|---|---|---|
| New source connector from scratch (no vendor or platform option exists) | Platform Eng + Procurement | Connectors need long-lived credential management, retry/backoff, change-feed handling, ACL capture — not a workflow-step concern | Source request form + vendor compare |
| Running a general-purpose web crawler | Platform Eng | Crawlers need robots.txt handling, politeness, legal review, and durable queues | Crawler request + target list + legal sign-off |
| Standing up a message queue / event bus for ingestion events | Platform Eng | Shared infra, not per-workflow infra | Volume estimate + SLA request |
| Operating the vector index itself (sharding, upgrades, backups) | AI / Data Platform Eng | Index ops is a platform discipline; specialist consumes it | Capacity request |
| Writing identity-resolution / group-expansion code | Platform Eng + Identity | Belongs behind the retrieval API as a shared capability | Identity integration request |
| Building a bespoke PII/secret scanner | Security + Platform Eng | Must be consistent across workflows; specialist contributes patterns, not the scanner | Redaction rule proposal |
| Rotating OAuth client secrets manually on a schedule | Platform Eng / Security | Belongs in the secrets platform with audit | Secret ownership transfer ticket |
| Replicating source data into a separate warehouse | Data Eng | Not a retrieval-index concern | Data request via Data Eng intake |

The specialist's lane is: **choose the connector type, configure scope/filters/metadata, define redaction rules, own the quality bar, and monitor the runbook**. Everything upstream of "configure" belongs to Platform Eng.

## Validation steps

The wiring is ready for a Platform Eng / Security review when **all** of these answer yes:

- Every source in scope appears in the source-to-sink table with a connector type and credential model.
- Every row in the source-to-sink table has an explicit "inherits source ACLs: yes / no / partial" answer and a documented fallback if "no" or "partial".
- The wiring diagram marks both ACL enforcement points and both redaction points.
- The worked connector config references secrets via vault paths and **does not inline any credential**.
- The worked connector config emits at minimum: `source_id`, `url`, `updated_at`, `acl_principals`, and a visibility field.
- Deletion / tombstone propagation is specified (not just "modified-since").
- The failure runbook has a detection signal and a named mitigation for every row.
- The defer-to-Platform-Eng table has a routing artifact for every row (no "ask someone").
- A sample "user `U` loses access to doc `D`" scenario can be walked end-to-end using only this document.
- Nothing in the document promises a feature that is not actually available on the sanctioned platform. Where it is not available, a fallback is named.

## Rubric or review checklist

Pass requires **all** of the following:

- [ ] Source-to-sink table covers all six source categories with connector type, credential model, ACL answer, sync mechanism, cadence, and failure mode.
- [ ] Wiring diagram shows source → connector → parser → chunker → embedding → index + sidecar, with ACL and redaction points marked.
- [ ] Worked Confluence config is clearly labeled illustrative, uses placeholder URLs and vault refs, and emits the required metadata fields.
- [ ] Permissions-inheritance checklist states what must hold for per-query ACL filtering and names fallbacks when it is unsupported.
- [ ] Failure runbook has at least six rows, each with a detection signal and a named mitigation.
- [ ] Defer-to-Platform-Eng table lists at least six items with routing artifacts.
- [ ] No invented vendor API shapes or URLs; vendor names are OK, invented endpoints are not.
- [ ] Secrets are never inlined; redaction and ACL are called out as design contracts, not afterthoughts.

## Common mistakes

- **Treating "the platform indexes it" as equivalent to "ACLs are respected".** Many platforms index source content without pulling per-document principals, which means any user with workflow access can retrieve anything in the index. Always confirm ACL capture and query-time filtering separately.
- **Only polling modified-since, never handling deletes.** Without a tombstone feed or reconciliation sweep, deleted or re-ACLed documents stay retrievable for weeks. Pair every modified-since poll with an explicit delete path.
- **Inlining credentials in connector config.** Even in "just a draft" YAML. Use vault references from the start so no draft ever leaks a token.
- **Redacting only at output.** Post-retrieval redaction is a last-mile mask; it does not stop PII from entering the embedding model or the index. Put a pre-chunk redaction pass in the diagram.
- **Indexing the whole Confluence tenant.** Without space and label filters, HR, Legal, and exec spaces end up retrievable. Default to allow-list, not deny-list.
- **Ignoring binary attachments until they break the parser.** Decide up front whether to OCR, metadata-stub, or skip — do not let the parser time-out budget define the policy.
- **Building a connector because "it's just a REST call".** Durable auth, retries, change feeds, ACL capture, and schema-drift handling are not "just a REST call." Defer.
- **No freshness or deletion-propagation SLA.** If the workflow sponsor cannot tell users "content is at most N minutes stale and deletions propagate within M minutes," the runbook is incomplete.

## References

- NIST AI Risk Management Framework (AI RMF 1.0): <https://www.nist.gov/itl/ai-risk-management-framework>
- OWASP Top 10 for LLM Applications (incl. LLM06 Sensitive Information Disclosure, LLM08 Excessive Agency): <https://owasp.org/www-project-top-10-for-large-language-model-applications/>
- OWASP Machine Learning Security Top 10: <https://owasp.org/www-project-machine-learning-security-top-10/>
- MITRE ATLAS (adversarial-ML tactics, incl. data-poisoning and exfiltration patterns relevant to ingestion): <https://atlas.mitre.org/>
- Microsoft Graph connectors — overview and ACL ingestion: <https://learn.microsoft.com/en-us/graph/connecting-external-content-connectors-overview>
- Microsoft Graph change notifications (webhooks) and delta query: <http://web.archive.org/web/20231212131155/http://web.archive.org/web/20231212131155/https://learn.microsoft.com/en-us/graph/webhooks> and <https://learn.microsoft.com/en-us/graph/delta-query-overview>
- Atlassian Confluence Cloud REST API v2: <https://developer.atlassian.com/cloud/confluence/rest/v2/intro/>
- Atlassian OAuth 2.0 (3LO) for Confluence/Jira apps: <https://developer.atlassian.com/cloud/confluence/oauth-2-3lo-apps/>
- Google Drive API — `changes.list` (change feed) and push notifications: <https://developers.google.com/drive/api/guides/manage-changes> and <https://developers.google.com/drive/api/guides/push>
- Google Workspace domain-wide delegation: <https://knowledge.workspace.google.com/admin/apps/control-api-access-with-domain-wide-delegation?visit_id=639335469314731552-2093339894&rd=1>
- Zendesk Support API — incremental exports: <https://developer.zendesk.com/api-reference/ticketing/ticket-management/incremental_exports/>
- ServiceNow Table API: <https://developer.servicenow.com/dev.do#!/reference/api/latest/rest/c_TableAPI>
