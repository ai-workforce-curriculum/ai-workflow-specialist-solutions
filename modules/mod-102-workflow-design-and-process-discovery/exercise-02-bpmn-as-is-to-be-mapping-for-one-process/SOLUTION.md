# mod-102 / exercise-02-bpmn-as-is-to-be-mapping-for-one-process — Solution

## Solution overview

Assumed scope: this solution models **inbound RFP (Request for Proposal) triage in a mid-market B2B sales team**. The process starts when a prospect emails an RFP to a shared inbox and ends when the opportunity is either declined with a reason or routed to a solution consultant with a completed qualification packet. This is a strong candidate for AS-IS / TO-BE modeling because it is high-volume, text-heavy, decision-dense, and currently blocks analysts on repetitive reading work while still containing genuine judgment calls (pricing authority, strategic fit) that must remain with a human. The AS-IS state uses three lanes (Requester, Analyst, Sales Manager). The TO-BE state adds a fourth "AI Assist" lane that performs extraction, classification, and draft generation, while explicit human-review gateways preserve decision authority consistent with the NIST AI Risk Management Framework's emphasis on accountability and oversight. BPMN 2.0 notation per the Object Management Group standard is used throughout; diagrams are rendered in Mermaid flowchart syntax with subgraphs representing pools/lanes.

## Worked answer or implementation

### AS-IS diagram (current manual state)

```mermaid
flowchart TD
    subgraph Requester
        R1([Start: Prospect emails RFP to shared inbox])
    end
    subgraph Analyst
        A1[Open email and download attachments]
        A2[Skim RFP for scope, deadline, volume]
        A3[Copy key fields into tracking spreadsheet]
        A4{Looks in-scope?}
        A5[Write decline email]
        A6[Search CRM for prior deals with this account]
        A7[Draft qualification packet in Google Docs]
        A8[Attach pricing-band estimate from last quarter sheet]
    end
    subgraph Manager[Sales Manager]
        M1{Approve to route?}
        M2[Reassign to solution consultant]
        M3[Return to analyst with comments]
    end
    R1 --> A1 --> A2 --> A3 --> A4
    A4 -- No --> A5 --> E1([End: Declined])
    A4 -- Yes --> A6 --> A7 --> A8 --> M1
    M1 -- Approve --> M2 --> E2([End: Routed])
    M1 -- Rework --> M3 --> A7
```

### TO-BE diagram (AI-assisted target state)

```mermaid
flowchart TD
    subgraph Requester
        R1([Start: Prospect emails RFP to shared inbox])
    end
    subgraph AI[AI Assist]
        AI1[Extract fields: scope, deadline, volume, geography]
        AI2[Classify in-scope vs out-of-scope with confidence]
        AI3[Retrieve prior deals from CRM via semantic search]
        AI4[Draft qualification packet with citations]
        AI5[Suggest pricing band from historical deals]
    end
    subgraph Analyst
        A1[Receive structured intake summary]
        A2{Confidence >= threshold AND fields complete?}
        A3[Manually correct extracted fields]
        A4{Confirm scope decision}
        A5[Send templated decline email]
        A6[Review draft packet and pricing band]
        A7[Edit draft, accept or override pricing]
    end
    subgraph Manager[Sales Manager]
        M1{Approve to route?}
        M2[Reassign to solution consultant]
        M3[Return to analyst with comments]
    end
    R1 --> AI1 --> AI2 --> A1 --> A2
    A2 -- No --> A3 --> A4
    A2 -- Yes --> A4
    A4 -- Out --> A5 --> E1([End: Declined])
    A4 -- In --> AI3 --> AI4 --> AI5 --> A6 --> A7 --> M1
    M1 -- Approve --> M2 --> E2([End: Routed])
    M1 -- Rework --> M3 --> A7
```

### Step-by-step diff

| AS-IS step | TO-BE change | Rationale | Risk | Mitigation |
|---|---|---|---|---|
| A1 Open email, download attachments | Replaced by AI1 extraction over the inbox connector | Removes undifferentiated clerical work; structured fields feed later steps | Attachment parsing fails on scanned PDFs | Fallback to analyst upload; log parser confidence |
| A2 Skim for scope/deadline/volume | Replaced by AI1 + AI2 | AI is consistent on well-defined fields; frees analyst attention for judgment | Hallucinated or missed fields | Confidence threshold gateway (A2 in TO-BE); side-by-side source view |
| A3 Copy fields into tracking sheet | Eliminated | Structured extraction writes directly to the system of record | Schema drift between extractor and CRM | Contract test on field schema; monitor write failures |
| A4 Scope gateway | Augmented (AI2 proposes, analyst confirms at A4) | Preserves human decision authority on go/no-go | Automation bias — analyst rubber-stamps | Require one-click reason code on confirm; sample audits |
| A5 Decline email | Augmented with templated draft | Faster, consistent tone; still human-sent | Tone mismatch with strategic accounts | VIP account list bypasses template |
| A6 CRM search for prior deals | Replaced by AI3 semantic retrieval | Keyword search misses synonyms and renamed accounts | Retrieval returns stale or wrong-entity records | Show provenance (record IDs, dates); analyst can remove items |
| A7 Draft qualification packet | Replaced by AI4 draft; analyst edits at A7 | Draft-then-edit is faster than blank-page authoring | Fabricated claims about customer environment | Require inline citations to source RFP spans and CRM records |
| A8 Attach pricing-band estimate | Augmented by AI5 suggestion | Historical grounding beats "last quarter sheet" guess | Pricing leakage if model overfits to lost deals | Analyst must accept or override with reason; manager sees both numbers |
| M1 Manager approval gateway | Unchanged | Pricing and routing authority stays with manager per policy | n/a | n/a |
| M3 Rework loop | Unchanged | Human feedback loop preserved | Comments not fed back to AI | Capture rework reason codes to retrain or tune prompts |

### Decision rationale

Three TO-BE design choices are load-bearing. First, extraction and classification are placed **before** the first human touchpoint so the analyst's first interaction is already a structured summary, not an inbox. Second, the scope decision (A4) is kept as a human gateway even though AI2 produces a classification — this is the NIST AI RMF "Manage" function expectation that consequential decisions retain accountable human owners. Third, the AI drafts (AI4, AI5) are inserted **upstream** of the existing manager approval gateway (M1) rather than replacing it, so the manager's authority and the rework loop remain intact. The AI lane never sends external email and never commits to pricing without analyst acceptance; both are explicit provenance and decision-authority controls.

## Validation steps

1. Confirm both diagrams render in a Mermaid-aware viewer without syntax errors.
2. Verify every BPMN element has a type: start event, end event, task, or gateway. No bare arrows between unlabeled nodes.
3. Check that each lane contains only work that lane can actually perform (e.g., the AI lane never clicks "send" on an external email).
4. For every TO-BE step marked "replaced" or "augmented," confirm the diff table names a specific risk and a specific mitigation — not generic "add human review."
5. Confirm at least one human gateway sits between any AI output and any irreversible external action (email send, CRM write to opportunity stage, pricing commitment).
6. Verify the rework/feedback loop from the AS-IS is still present in the TO-BE.
7. Trace one end-to-end "declined" path and one "routed" path through the TO-BE and confirm both terminate at an end event.
8. Word-count the rationale paragraph: it should name at least two specific design choices and the framework consideration behind each.

## Rubric or review checklist

| Dimension | Pass criteria | Points |
|---|---|---|
| BPMN notation correctness | Start/end events, tasks, and gateways are visually distinct; no dangling arrows; gateways have labeled outbound branches | 20 |
| Lane assignment | Every task sits in the lane that performs it; AI lane contains no human-only actions and vice versa | 15 |
| AI-step placement | AI steps appear where they add leverage (extraction, retrieval, drafting) and do **not** replace consequential decisions | 20 |
| Risk and mitigation commentary | Every replaced or augmented step has a named risk and a concrete, testable mitigation | 20 |
| TO-BE realism | No step assumes capability the team does not have (e.g., no "AI negotiates pricing autonomously"); rework loop preserved | 15 |
| Framework alignment | At least one explicit call-out tied to NIST AI RMF decision authority, review gate, or provenance | 10 |

Pass threshold: 80/100, with no single dimension below half credit.

## Common mistakes

- Treating every manual step as a candidate for AI replacement instead of distinguishing replace / augment / unchanged.
- Collapsing decision gateways into tasks, which erases the point where human authority lives.
- Forgetting to show the human-review loop on AI output, producing a diagram where AI writes directly to customers or to the CRM opportunity stage.
- Putting AI steps in the human lane (or vice versa), which hides who is accountable for each action.
- Writing a TO-BE that assumes perfect extraction and omits the confidence-threshold gateway and manual-correction path.
- Listing risks as generic phrases ("hallucination," "bias") with no corresponding concrete mitigation in the same row.
- Deleting the rework/feedback loop in the TO-BE, which breaks the only channel for improving the AI over time.
- Using BPMN symbols inconsistently (e.g., diamond for a task, rectangle for a decision).

## References

- Object Management Group, **Business Process Model and Notation (BPMN)**, version 2.0.2, December 2013 (OMG document formal/13-12-09; also published as ISO/IEC 19510:2013) — https://www.omg.org/spec/BPMN/2.0.2/.
- NIST, **AI Risk Management Framework (AI RMF 1.0)** — https://www.nist.gov/itl/ai-risk-management-framework. Used here for the Govern/Manage expectations around decision authority, review gates, and provenance.
- OWASP, **Machine Learning Security Top 10** — https://owasp.org/www-project-machine-learning-security-top-10/. Relevant to the extraction and retrieval steps (input manipulation, output integrity) when productionizing the TO-BE.
- MITRE **ATLAS** — https://atlas.mitre.org/. Useful threat-modeling reference when the TO-BE is implemented, particularly for the retrieval and drafting components.
