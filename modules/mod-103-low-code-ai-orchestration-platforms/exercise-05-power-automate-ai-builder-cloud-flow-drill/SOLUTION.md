# mod-103-low-code-ai-orchestration-platforms/exercise-05-power-automate-ai-builder-cloud-flow-drill — Reference Solution

## 1. Solution overview

Build an automated Power Automate **cloud flow** (not desktop/RPA) that triggers on a new document, invokes an **AI Builder** prebuilt or custom action, parses the structured output, and routes results to a downstream system. The reference scenario uses the **Extract information from documents** prebuilt model (invoice variant) to pull vendor, total, and invoice date from a PDF landing in SharePoint, then writes a row to Dataverse and emails the AP approver when the total exceeds a threshold.

Key design points:

- Flow runs in a **named Power Platform environment** with a confirmed **DLP (Data Loss Prevention) policy** classification for every connector used (SharePoint, Dataverse, Office 365 Outlook, AI Builder).
- **AI Builder credits are consumed per model call** — the trigger/branching logic is designed to short-circuit before the AI Builder action when possible (e.g., filter on file extension), so credits aren't burned on garbage input. Per the [AI Builder capability rate table](https://learn.microsoft.com/ai-builder/administer-licensing#aibuildercapabilityrate-table), invoice/receipt/identity-document analysis is billed at 32 AI Builder credits per page; confirm the current rate for your tenant at build time, since Microsoft is migrating AI Builder consumption toward Copilot Credits.
- Cloud flows author expressions in the **Workflow Definition Language (WDL)** — `outputs()`, `triggerOutputs()`, `body()`, `coalesce()`, `if()`, `formatNumber()`. **Power Fx is not used here** — Power Fx is the expression language for canvas Power Apps and some Dataverse formula columns, not for standard cloud-flow actions.
- The flow treats AI output as untrusted: schema-validated via **Parse JSON**, defaults applied via `coalesce()`, and a human-in-the-loop approval gate for high-value extractions. This aligns to NIST AI RMF `MEASURE` and `MANAGE` functions and to OWASP ML Top 10 **ML06 AI Supply Chain Attacks** / **ML02 Data Poisoning** posture when ingesting third-party documents.

## 2. Worked answer or implementation

### 2.1 Prerequisites

- Power Automate per-user or per-flow licence with **AI Builder credits allocated** to the target environment (credits are allocated at the environment level by the Power Platform admin).
- Environment: `contoso-ap-prod` (example). DLP policy confirms SharePoint, Dataverse, Office 365 Outlook, and AI Builder are all in the **Business** data group; HTTP/webhook connectors are **Blocked** unless explicitly approved.
- SharePoint site `/sites/Finance` with library `Invoices-Inbound`.
- Dataverse table `cr123_InvoiceExtraction` with columns: `Vendor` (text), `Total` (decimal), `InvoiceDate` (date), `SourceFileUrl` (URL), `Confidence` (decimal), `RawPayload` (multiline text).
- AI Builder prebuilt **Invoice processing** model (available in the environment).

### 2.2 Flow build — step by step

**Create the flow:** `make.powerautomate.com` → **Create** → **Automated cloud flow** → name `AP-Invoice-Extraction-v1` → trigger **When a file is created (properties only) [SharePoint]**.

1. **Trigger — When a file is created (properties only)**
   - Site Address: `https://contoso.sharepoint.com/sites/Finance`
   - Library Name: `Invoices-Inbound`
   - Use properties-only (not "When a file is created") so you get metadata first and can filter before pulling content.

2. **Condition — gate on extension** (saves AI Builder credits)
   - Expression: `endsWith(toLower(triggerOutputs()?['body/{FilenameWithExtension}']), '.pdf')` equals `true`
   - "If no" branch → **Terminate** with status `Cancelled`.

3. **Get file content using path [SharePoint]** (in the "If yes" branch)
   - Site Address: same as trigger.
   - File Path: `triggerOutputs()?['body/{FullPath}']` (dynamic content: *Full Path*).

4. **Extract information from invoices [AI Builder]**
   - Action: **Extract information from invoices** (prebuilt) — or **Predict** on a custom document-processing model.
   - Invoice file / Document: `body('Get_file_content_using_path')` (dynamic content: *File Content*).
   - Note: AI Builder credits are consumed by each model execution, and Microsoft Learn does not publish a specific guarantee that failed or throttled calls are free versus charged — treat every retry as a chargeable call for budgeting purposes and verify against the current [Licensing and AI Builder credits](https://learn.microsoft.com/ai-builder/credit-management) guidance. Invoice/receipt document-processing is additionally rate-limited (see the [Invoice processing prebuilt model](https://learn.microsoft.com/ai-builder/prebuilt-invoice-processing) doc) — implement exponential backoff rather than tight retry loops.

5. **Parse JSON** (explicit schema — do not trust raw dynamic content)
   - Content: `outputs('Extract_information_from_invoices')?['body']`
   - Schema (minimal — extend per fields extracted):
     ```json
     {
       "type": "object",
       "properties": {
         "fields": {
           "type": "object",
           "properties": {
             "VendorName":   { "type": "object", "properties": { "value": { "type": "string" }, "confidence": { "type": "number" } } },
             "InvoiceTotal": { "type": "object", "properties": { "value": { "type": "number" }, "confidence": { "type": "number" } } },
             "InvoiceDate":  { "type": "object", "properties": { "value": { "type": "string" }, "confidence": { "type": "number" } } }
           }
         }
       }
     }
     ```
   - Exact JSON key names depend on the model version; inspect a sample run's raw outputs before locking the schema. The current [Invoice processing prebuilt model output reference](https://learn.microsoft.com/ai-builder/prebuilt-invoice-processing) publishes keys including `VendorName`, `InvoiceTotal`, `InvoiceDate`, `CustomerName`, `InvoiceId`, `DueDate`, `AmountDue`, `SubTotal`, `TotalTax`, and collection fields such as `Items`, each with a companion confidence score.

6. **Compose — normalise fields with coalesce()**
   - `vendor`:  `coalesce(body('Parse_JSON')?['fields']?['VendorName']?['value'], 'UNKNOWN_VENDOR')`
   - `total`:   `coalesce(body('Parse_JSON')?['fields']?['InvoiceTotal']?['value'], 0)`
   - `date`:    `coalesce(body('Parse_JSON')?['fields']?['InvoiceDate']?['value'], formatDateTime(utcNow(), 'yyyy-MM-dd'))`
   - `minConf`: `min(coalesce(body('Parse_JSON')?['fields']?['VendorName']?['confidence'],0), coalesce(body('Parse_JSON')?['fields']?['InvoiceTotal']?['confidence'],0))`

7. **Add a row to a table [Dataverse]**
   - Table: `cr123_InvoiceExtraction`
   - Vendor: `outputs('Compose')?['vendor']`
   - Total: `outputs('Compose')?['total']`
   - InvoiceDate: `outputs('Compose')?['date']`
   - SourceFileUrl: `triggerOutputs()?['body/{Link}']`
   - Confidence: `outputs('Compose')?['minConf']`
   - RawPayload: `string(outputs('Extract_information_from_invoices')?['body'])`

8. **Condition — human-in-the-loop gate**
   - Left: `outputs('Compose')?['total']`  Operator: `is greater than`  Right: `5000`
     OR
   - Left: `outputs('Compose')?['minConf']` Operator: `is less than` Right: `0.80`
   - If yes → **Start and wait for an approval [Approvals]** (type: Approve/Reject – First to respond), assigned to the AP manager, with the extracted fields in the Details markdown.
   - If no → **Send an email (V2) [Office 365 Outlook]** to the AP mailbox with a summary (auto-approved path).

9. **Configure run-after on failures** — on the AI Builder action and on Parse JSON, set **Configure run after** to include `has failed` on a parallel branch that logs to a SharePoint `AI-Flow-Errors` list and emails the flow owner. This prevents silent drops.

### 2.3 Expression cheatsheet (WDL, not Power Fx)

| Need | Expression |
| --- | --- |
| Trigger file name | `triggerOutputs()?['body/{FilenameWithExtension}']` |
| AI Builder output body | `outputs('Extract_information_from_invoices')?['body']` |
| Safe nested field | `coalesce(body('Parse_JSON')?['fields']?['VendorName']?['value'], '')` |
| Compose referenced later | `outputs('Compose')?['total']` |
| Guard divide-by-zero | `if(equals(x,0), 0, div(y,x))` |
| ISO date today | `formatDateTime(utcNow(), 'yyyy-MM-dd')` |
| Case-insensitive match | `equals(toLower(a), toLower(b))` |

### 2.4 AI Builder model choice — decision matrix

| Scenario | Recommended AI Builder action | Notes |
| --- | --- | --- |
| Structured invoices / receipts | **Extract information from invoices** / **receipts** (prebuilt) | No training required; credits per page. |
| Freeform doc, custom fields | **Document processing** (custom) → train → **Predict** | Requires labelled training set; version via model management. |
| Classify ticket text | **Category classification** (prebuilt or custom) | Multi-label possible with custom model. |
| Sentiment on survey text | **Analyze positive or negative sentiment (text)** prebuilt | Returns `positive` / `neutral` / `negative` + score. |
| Generate / summarise text | **Create text with GPT using a prompt** | Prompt is part of the governed artefact — review for prompt-injection exposure before shipping (OWASP ML Top 10 ML01 relevance for user-supplied content). |

### 2.5 Governance wiring

- **Environment**: this flow is bound to `contoso-ap-prod`. Moving between environments (dev → test → prod) uses solutions + environment variables for the SharePoint site, Dataverse table logical name, and approver email — do not hardcode.
- **DLP**: before deploying, confirm the environment's DLP policy classifies AI Builder, SharePoint, Dataverse, Office 365 Outlook, and Approvals in the **same data group** (typically Business). Mixing groups blocks the flow at save time.
- **Credit budgeting**: AI Builder credits are purchased at the tenant and can be allocated to a specific environment or left as a tenant pool; monthly consumption resets and unused capacity does not roll over, and overage either falls back to Copilot Credits or blocks AI Builder actions until capacity is reallocated or purchased (see [Licensing and AI Builder credits](https://learn.microsoft.com/ai-builder/credit-management)). Add an **Admin → AI Builder → Credit consumption** review to weekly ops.
- **AI RMF mapping**: this flow exercises `GOVERN` (DLP + env isolation), `MAP` (documented input/output schema), `MEASURE` (confidence threshold + approval sampling), `MANAGE` (run-after error branch + Dataverse audit row).
- **MITRE ATLAS relevance**: documents are an untrusted ingestion surface — relevant techniques include **AML.T0051 LLM Prompt Injection** (if the file content later feeds a GPT prompt), **AML.T0043 Craft Adversarial Data**, and **AML.T0010 ML Supply Chain Compromise** if the prebuilt model is substituted.

## 3. Validation steps

1. **Flow checker clean**: open flow → **Flow checker** → zero errors, zero warnings (or each warning explicitly justified in a comment).
2. **Trigger filter works**: upload a `.docx` to the library; confirm the flow run shows the `endsWith(..., '.pdf')` condition evaluated `false` and terminated before the AI Builder action (verify in run history that AI Builder step is not listed as executed).
3. **Happy-path extraction**: upload a known-good test invoice PDF; confirm the Dataverse row contains vendor, total, and date matching the PDF, and that `Confidence` is populated (non-zero).
4. **Low-confidence path**: upload a scanned/skewed invoice that forces `minConf < 0.80`; confirm the approval branch fires rather than the auto-approve email.
5. **High-total path**: upload an invoice with total > $5000; confirm approval is requested regardless of confidence.
6. **Missing field resilience**: upload a PDF that will not yield a vendor; confirm the Dataverse row stores `UNKNOWN_VENDOR` (proving `coalesce()` fired) rather than erroring out.
7. **Failure branch**: temporarily point **Get file content** at a bad path to force failure; confirm the `has failed` branch logs an error row and emails the owner, and the main branch does not execute downstream actions.
8. **Credit accounting**: run the admin **AI Builder → Credit consumption** report for the environment immediately before and after a batch of 10 test invoices; delta should be bounded and within the environment's monthly allocation. Invoice processing is billed per page (not per document) per the [AI Builder capability rate table](https://learn.microsoft.com/ai-builder/administer-licensing#aibuildercapabilityrate-table), so a 10-invoice batch of single-page invoices should consume ~320 AI Builder credits.
9. **DLP check**: in the Power Platform admin centre, open the DLP policy covering the environment and verify every connector in the flow is listed in the same classification group. Save fails if misaligned.
10. **Solution export**: export the flow as part of a managed solution with environment variables substituted; import to a sibling environment and confirm it activates without hardcoded references.

## 4. Rubric or review checklist

| Criterion | Weight | Evidence to look for |
| --- | --- | --- |
| Trigger is correctly scoped and filtered | 10 | "When a file is created (properties only)" + extension gate upstream of AI Builder; no unconditional AI Builder invocation |
| AI Builder action configured correctly | 15 | Correct prebuilt/custom model selected; file content passed as binary from Get file content; model inputs match model signature |
| Output parsing is schema-validated | 15 | Parse JSON action present with explicit schema; downstream steps reference parsed fields, not raw dynamic content strings |
| Expressions use WDL correctly | 10 | `outputs()`, `triggerOutputs()`, `body()`, `coalesce()` used; no attempted Power Fx syntax (`If(...)`, `Patch(...)`) in cloud-flow expression boxes |
| Null / missing field handling | 10 | Every field reaching downstream action is wrapped in `coalesce()` or guarded by Condition |
| Downstream routing is appropriate | 10 | Dataverse row written for every run; branching to approval vs auto-notify based on threshold + confidence |
| Error branches configured | 10 | `Configure run after` set on at least AI Builder + Parse JSON for `has failed`; failures logged and notified |
| Environment + DLP hygiene | 10 | Flow deployed in named environment; DLP policy confirmed covering all connectors in same group; no hardcoded site/table — env vars used |
| Credit awareness documented | 5 | Reviewer-visible comment or doc noting AI Builder credit cost per call and the pre-filter rationale |
| Governance narrative | 5 | Flow description references AI RMF function(s) and relevant OWASP ML / ATLAS considerations for the ingestion surface |

Pass threshold: >= 80 / 100 with no zero in any criterion of weight >= 10.

## 5. Common mistakes

- **Writing Power Fx in cloud-flow expression boxes.** Cloud flows use Workflow Definition Language (`outputs()`, `coalesce()`, `if()` as a function). `If(..., ..., ...)` / `Patch(...)` are Power Fx and will throw at save or run time. Power Fx shows up in canvas Power Apps and some Dataverse formula columns, not here.
- **Skipping Parse JSON** and reading AI Builder output via raw dynamic-content chips. Works until the model version changes a field name — then every downstream reference silently resolves to null and the Dataverse row is garbage.
- **Invoking AI Builder on every trigger event**, including non-PDFs, folder-created events, or metadata-only property updates. Burns credits. Always gate with a cheap condition first.
- **Hardcoding site URLs, table names, and approver emails** into the flow. Breaks the dev → test → prod promotion. Use solution-aware environment variables.
- **Ignoring confidence scores.** Writing the extracted total to Dataverse at confidence 0.42 is worse than failing loudly. Branch on `minConf` and route low-confidence runs to human review.
- **No `Configure run after` on failure paths.** Silent flow failures mean invoices disappear. Always wire a failure branch that at minimum logs + notifies.
- **Mixing DLP data groups across connectors** (e.g., AI Builder in Business, a custom HTTP connector in Non-Business). The flow may author fine and fail to save, or fail at run time after a policy tightening.
- **Treating AI Builder output as trusted for prompt chaining.** If you later feed extracted text into **Create text with GPT**, you have created a prompt-injection surface (MITRE ATLAS AML.T0051). Sanitize or template-wrap the inputs before chaining.

## 6. References

- OWASP Machine Learning Security Top 10 — OWASP Foundation — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS (Adversarial Threat Landscape for AI Systems) — MITRE — https://atlas.mitre.org/
- NIST AI Risk Management Framework (AI RMF 1.0) — National Institute of Standards and Technology — https://www.nist.gov/itl/ai-risk-management-framework
- Power Automate documentation — Microsoft Learn — https://learn.microsoft.com/power-automate/
- Create a cloud flow from a template or from blank — Microsoft Learn — https://learn.microsoft.com/power-automate/get-started-logic-template
- Use expressions in conditions (Workflow Definition Language reference) — Microsoft Learn — https://learn.microsoft.com/azure/logic-apps/workflow-definition-language-functions-reference
- AI Builder overview — Microsoft Learn — https://learn.microsoft.com/ai-builder/overview
- AI Builder prebuilt models — Microsoft Learn — https://learn.microsoft.com/ai-builder/prebuilt-overview
- Extract information from invoices (prebuilt) — Microsoft Learn — https://learn.microsoft.com/ai-builder/prebuilt-invoice-processing
- Use AI Builder in Power Automate — Microsoft Learn — https://learn.microsoft.com/ai-builder/use-in-flow-overview
- AI Builder licensing and credit consumption — Microsoft Learn — https://learn.microsoft.com/ai-builder/administer-licensing
- Data loss prevention (DLP) policies — Microsoft Learn (Power Platform) — https://learn.microsoft.com/power-platform/admin/wp-data-loss-prevention
- Environments overview — Microsoft Learn (Power Platform) — https://learn.microsoft.com/power-platform/admin/environments-overview
- Power Fx overview (contrast — canvas apps, not cloud flows) — Microsoft Learn — https://learn.microsoft.com/power-platform/power-fx/overview

<!-- Practitioner note: VeriSwarm field experience with similar AP-automation flows shows the highest-ROI control is the confidence-threshold + approval gate, not the model choice — swapping prebuilt for custom rarely changes the failure mode, but adding the gate eliminates most downstream reconciliation work. Treat as practitioner anecdote, not benchmark. -->
