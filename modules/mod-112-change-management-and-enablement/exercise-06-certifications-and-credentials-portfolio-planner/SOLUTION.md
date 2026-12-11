# Exercise 06 — Certifications and Credentials Portfolio Planner (Solution)

> Reference solution: build a **two-year credential portfolio plan** for an AI workflow specialist that is anchored in competencies drawn from the modules of this curriculum, matched to standards and credentials that genuinely exist, sequenced by risk and ROI, and reviewed on a cadence. The deliverable is a personal plan, a rationale, and a decision rubric — not a list of certifications the specialist "should" have.

## 1. Solution overview

A credential portfolio is not a shopping list. The right credentials for an AI workflow specialist depend on (a) which competencies the role has to defend, (b) which standards the organization cites externally, (c) the specialist's current gaps, (d) time and budget, and (e) the half-life of the credential itself. A certification whose content matches the current model generation is more valuable than a flagship credential tied to deprecated techniques; the half-life matters.

This solution builds a portfolio by:

1. Fixing the specialist's **competency map** against this curriculum.
2. Fixing the **credential types** (standards-aligned, governance/risk, cloud/platform, product/vendor, academic).
3. Scoring candidate credentials on a **selection rubric**.
4. Sequencing picks into a **two-year roadmap** with an explicit annual review cadence.
5. Naming the **decommission rule** — when a credential falls off the portfolio.

The exercise sits inside NIST AI RMF **GOVERN** (training as an accountability control, personnel competence). It is also the specialist's personal counterpart to the L&D program authored in exercise-05: that one is for the team; this one is for the specialist.

**On fact discipline.** Certification programs, exam names, prices, and prerequisites change. For each credential below we name the owning body and what the credential is *for*; specific exam codes, current pricing, and current prerequisites must be verified on the owning body's site before the plan is executed. Any program-specific claim that cannot be verified is flagged `<!-- needs-research: ... -->` so auto-merge is blocked.

## 2. Worked answer or implementation

### 2.1 Competency map (from the curriculum)

| Competency area | Where it comes from in this curriculum |
|---|---|
| Workflow design and process discovery | mod-102 |
| Low-code AI orchestration platforms | mod-103 |
| LLM provider APIs | mod-104 |
| Prompt engineering (applied) | mod-105 |
| RAG | mod-106 |
| Agent configuration | mod-107 |
| Observability and evaluation | mod-108 |
| Guardrails and data governance | mod-109 |
| Deployment and lifecycle | mod-110 |
| ROI and productivity measurement | mod-111 |
| Change management and enablement | mod-112 |

Across these, three cross-cutting *defensible-posture* areas that recur in external conversations and which credentials most often back:

- **AI risk management and governance** (NIST AI RMF, ISO/IEC 42001, OWASP LLM Top 10, MITRE ATLAS).
- **Security and privacy** (threat modeling, data minimisation, incident response).
- **Platform / tooling** (the cloud or orchestration stack the organization uses).

The specialist's portfolio should demonstrate at least these three.

### 2.2 Credential types — what each type buys

| Type | What it buys | What it does NOT buy |
|---|---|---|
| **Standards-aligned** (ISO, NIST, OWASP, MITRE) | Proof that practice is tied to an external, auditable reference | Hands-on skill |
| **Governance / risk** (privacy, AI governance, audit) | Policy, process, and audit literacy | Engineering depth |
| **Cloud / platform** | Competence on the stack the org pays for | Vendor-neutral literacy |
| **Product / vendor** | Mastery of specific tools (e.g., an orchestration vendor's cert) | Longevity — rots fast |
| **Academic / professional body** | Breadth; signaling to peers and leadership | Specific operational skill |

The specialist should carry **at least one from standards-aligned**, **at least one from governance/risk**, and **at least one from cloud/platform**. Product/vendor credentials are discretionary and tied to what the org actually uses. Academic credentials are discretionary.

### 2.3 Candidate credentials (verified families + ones to look up)

The following are **real programs** whose owning bodies the specialist can verify today; specific exam codes, prerequisites, and fees change frequently and must be re-verified on the owning body's site.

**Standards-aligned**

- **NIST AI RMF** — not a certification but a framework. The specialist's knowledge is self-attested via public NIST materials (AI RMF 1.0 playbook) and demonstrated through use (exercise-01, exercise-03, this exercise).
- **ISO/IEC 42001 — AI management systems**. ISO/IEC 42001 is a published management-system standard (2023) for AI. Lead-auditor and lead-implementer training paths are offered by multiple accredited training bodies. The specialist does not need to be an auditor; a foundations or lead-implementer course is enough for defensible posture. Verify current offerings via ISO and accredited training bodies before enrollment.
- **OWASP** — OWASP publishes projects, not individual certifications, for the ML Security Top 10 and the LLM Applications Top 10. Contribution, chapter participation, and project-review engagements are the credible way to demonstrate engagement; cite them as practice, not as a credential.
- **MITRE ATLAS** — a knowledge base, not a credential. Demonstrated by working with it (risk register, red-team exercises).

**Governance / risk**

- **IAPP AIGP — Artificial Intelligence Governance Professional**. A formal certification from the International Association of Privacy Professionals, aimed at governance, risk, and compliance practitioners around AI. Verify current prerequisites, body of knowledge, and exam fee on the IAPP site (the Body of Knowledge / Exam Blueprint is versioned and revised periodically; confirm the current version at <https://iapp.org/certify/aigp/>).
- **IAPP CIPP** family (region-specific privacy certifications — CIPP/E, CIPP/US). Not AI-specific, but privacy literacy is a prerequisite for most governance conversations; the specialist chooses the region relevant to their jurisdiction.
- **ISACA** family (audit, risk, security). ISACA has introduced AI-adjacent credentials — the "Advanced in AI" track includes AAIA (Audit), AAISM (Security Management), and AAIR (Risk), each with a prerequisite certification such as CISA, CISM, or CISSP. Verify currently available programs and prerequisites on the ISACA site before committing (<https://www.isaca.org/credentialing>).

**Cloud / platform**

- The hyperscaler the organization uses has an AI/ML certification family (e.g., AWS Certified Machine Learning Engineer – Associate, Microsoft Azure AI Engineer Associate, Google Cloud Professional Machine Learning Engineer). Each provider publishes exam codes and blueprints that evolve — AWS, Azure, and Google all revised or retired AI/ML exams during 2025–2026 — so specialists verify the current code and blueprint on the provider's certification page before enrolling.
- If the org uses specific orchestration platforms covered in mod-103, those vendors may have their own certifications; evaluate them as product/vendor credentials.

**Product / vendor**

- Platform-specific certifications from the orchestration vendors in mod-103. These have the shortest half-life; renew annually and only if the org continues to pay for the platform.

**Academic / professional body**

- Graduate-level courses in machine learning or statistics from accredited institutions are credible for depth, but expensive in time. Treat as optional and only if the specialist has an identified depth gap.

### 2.4 Selection rubric

For every candidate credential, score 1–5 on each dimension. A credential enters the portfolio only if it scores ≥ 3 on **every** dimension and ≥ 4 on **relevance** or **defensibility**.

| Dimension | 1 (poor) | 3 (adequate) | 5 (strong) |
|---|---|---|---|
| **Relevance** to the specialist's current scope | Tangential | Covers one competency area | Covers multiple competency areas |
| **Defensibility** in external conversations (vendor contracts, audit, regulators) | Unknown body | Recognized by peers | Recognized by regulators or named in contracts |
| **Half-life** (how long before content is stale) | < 1 year | 2 years | ≥ 3 years, or living standard that is maintained |
| **Rigor** of the assessment | Attendance only | Proctored exam | Proctored exam + practical artifact |
| **Cost** vs. value (time + money against the role) | > 2 weeks + > $5k with low relevance | 1–2 weeks + moderate cost + good relevance | < 1 week + reasonable cost + strong relevance |
| **Prerequisite fit** | Requires years to build up | Requires a focused few months | Fits current experience |
| **Renewal burden** | Annual recert with high effort | Periodic CE credits | None or light |

Credentials that cannot clear this bar are considered **not in the portfolio**. Low-half-life product/vendor credentials may be accepted at a lower relevance bar if the specialist's role requires them operationally.

### 2.5 Two-year roadmap (illustrative, for a mid-career specialist)

> The dates and sequencing below are an **illustrative** example; the specialist tailors to their start state, calendar, and budget. Real-world calendar constraints (team incident load, product launches, personal) always override the plan.

| Quarter | Activity | Credential type | Rationale |
|---|---|---|---|
| Q1 2027 | Complete NIST AI RMF self-study; apply AI RMF explicitly in one gate review | Standards-aligned (knowledge, not cert) | Highest ROI, lowest cost; frames the rest of the plan |
| Q1 2027 | Deepen OWASP LLM / ML Top 10 practice; co-author a risk register (mod-109 ex-05) | Standards-aligned (demonstrated practice) | Defensible, zero cost, directly applicable |
| Q2 2027 | **ISO/IEC 42001 foundations** (or lead-implementer if role requires) | Standards-aligned (certified) | Signals process maturity; audit-adjacent conversations go better with it |
| Q3 2027 | **IAPP AIGP** | Governance / risk (certified) | Formal governance credential that holds up in legal and procurement conversations |
| Q4 2027 | Platform AI/ML certification for the org's primary cloud | Cloud / platform (certified) | Matches the org's stack and vendor contracts |
| Q1 2028 | Review portfolio vs. current scope; identify next gap | Review | Avoid portfolio bloat |
| Q2 2028 | Optional: red-team-skill course mapping to MITRE ATLAS | Standards-aligned (skill) | Fills the attacker-perspective gap; informs mod-109 ex-05 work |
| Q3 2028 | Discretionary depth — academic course on evaluation or statistics if the gap matters for mod-108 ex-04 | Academic | Only if a depth gap is blocking work |
| Q4 2028 | Annual review | Review | Decommission any product/vendor cert whose tool the org dropped |

Three principles behind this sequencing:

1. **Breadth before depth.** AI RMF + ISO/IEC 42001 + IAPP AIGP + one cloud cert gives a defensible across-the-board posture in the first year. Depth comes in year two.
2. **Standards before products.** Standards age slowly; products age fast. Standards-aligned content is the backbone.
3. **No more than one cert per quarter.** Any faster and the specialist is credentialing instead of operating.

### 2.6 Decommission rule

A credential leaves the portfolio when any of the following is true:

- The underlying tool or platform is no longer used by the org (product/vendor certs).
- The credential expired and the specialist has not renewed because the renewal effort does not justify the current value.
- The successor credential (same body, updated blueprint) is explicitly preferred by partners or regulators.
- The specialist's scope moved and the credential no longer touches it.

Keeping an expired or deprecated credential on the CV is a credibility risk; remove it.

### 2.7 Review cadence

| Cadence | What |
|---|---|
| Quarterly | Short review: is the current quarter's plan still the right call? |
| Annually | Full review: refresh the candidate list; score against the rubric; decommission anything that aged out |
| Trigger-based | Role change, new regulatory development (e.g., a new standard published), organization's cloud or orchestration stack changes |

The annual review is on a calendar the specialist owns; without a calendar hold, it does not happen.

### 2.8 Honest caveats

- **Certifications are a signal, not a skill.** A certification without operational artifacts (the SOP in exercise-01, the risk register in mod-109 ex-05, the measurement in mod-111 ex-01) is weaker than none.
- **No single credential replaces the reading list.** The specialist still reads NIST AI RMF, OWASP, ATLAS, and the ISO standard directly; the credential is validation, not a substitute.
- **Certification spending can be misallocated.** $5k on a vendor cert for a tool the org drops in six months was not a good use. The rubric is there to prevent this.
- **Peer and stakeholder perception varies.** Some audiences weight ISO/IEC 42001 heavily; others weight IAPP; others weight hyperscaler certifications. The specialist asks upstream (legal, procurement, engineering leadership) what the organization's audiences actually look for.

### 2.9 Worked example — specialist decision log excerpt

```
Decision log — AI workflow specialist credential portfolio
Owner: <name>
Version: 2027-Q1
Last reviewed: 2027-01-15
Next review: 2027-04-15 (quarterly), 2028-01-15 (annual)

Decided (Q1 2027)
- NIST AI RMF deep study, applied in Gate 1 memo (mod-109 ex-04) — no cost, strongest ROI.
- ISO/IEC 42001 foundations training enrollment Q2 — rationale: audit-adjacent conversations
  consistently request process-maturity evidence; relevance 5, defensibility 5, half-life 5,
  rigor 3 (foundations), cost 4, prerequisite fit 5, renewal 5. Passes rubric.

Deferred (Q1 2027)
- Vendor cert for orchestration platform X — platform is on the "possibly deprecating" list
  per architecture. Relevance 3, half-life 1. Defer until platform decision in Q3.

Rejected (Q1 2027)
- Fast-food "generative AI certificate" offered by an unaccredited training body —
  defensibility 1, rigor 1. Reject.

Open question (for review 2027-04-15)
- IAPP AIGP vs. IAPP CIPP ordering. If role moves toward regulated customer data, CIPP first.
  Currently indifferent; AIGP leads in Q3.
```

### 2.10 Budget framing

Credentials cost time and money. A credible budget target for the first year:

- **Time:** 5–7% of working time — about 10–15 days spread across the year, concentrated around exam windows.
- **Money:** scales with the org; whatever the org supports in learning budget. Standards-aligned materials (NIST AI RMF, OWASP, ATLAS) are free; the spend is on ISO training, IAPP exam, and the cloud cert.

If the specialist's role cannot support that time and money, the portfolio is smaller; AI RMF knowledge + OWASP practice + one standards-aligned certificate is a defensible floor.

## 3. Validation steps

A reviewer can call the portfolio plan "ready" when:

1. The competency map is explicit and tied to the curriculum modules.
2. Every candidate credential names its owning body and is verifiable on that body's current site. Any uncertain claim is flagged `needs-research`.
3. Every selected credential passes the selection rubric; a short decision note cites the scores.
4. The portfolio covers at least one standards-aligned, one governance/risk, and one cloud/platform credential.
5. The roadmap sequences no more than one credential per quarter.
6. A decommission rule exists and is honored (verify by showing one past example).
7. Annual and quarterly reviews are on a calendar.
8. The budget (time + money) is named, not left implicit.
9. The plan reads as the specialist's own — it names which credentials were rejected and why, not just the picks.
10. Operational artifacts from the curriculum (exercise-01 SOP, mod-109 ex-05 register, mod-111 ex-01 measurement) are present; the portfolio supplements them, not substitutes.

## 4. Rubric or review checklist

| Criterion | Pass | Fail |
|---|---|---|
| Competency map explicit | Tied to curriculum modules | Generic "AI skills" |
| Owning body named per credential | ISO, IAPP, NIST, hyperscaler, etc. | "Online AI certificate" |
| Rubric applied | Scores recorded per credential | Picked by vibe |
| Breadth coverage | Standards + governance + platform | One-type portfolio |
| Half-life honored | Standards-aligned dominates | Product/vendor dominates |
| Sequence paced | ≤ 1 per quarter | 3 credentials in one quarter |
| Decommission rule | Written and used | Keep forever |
| Review cadence | Quarterly + annual on calendar | One-time plan |
| Budget realistic | 5–7% of time, named money bound | Unbounded |
| Honest about limits | "Certification ≠ skill"; artifacts cited | Credential stack masquerading as competence |
| Alignment with NIST AI RMF GOVERN | Training-as-control framing present | Framed as résumé-building only |

**Minimum bar:** owning body named per credential, rubric applied per pick, portfolio covers three types, review cadence on calendar, operational artifacts not replaced by credentials.

## 5. Common mistakes

- **Collecting certifications as résumé items.** Every certification is work-time; portfolio bloat crowds out the work that actually builds the posture.
- **Vendor-cert heavy portfolios.** Half-life is short; when the org changes stack, the portfolio goes with it.
- **No standards-aligned anchor.** Vendor certifications without a standards-aligned anchor read as "trained on last year's tool."
- **Buying a certification because a peer did.** The specialist's scope, not peer envy, drives the plan.
- **Ignoring the rubric for the "prestige" cert.** A prestigious credential that scores 2 on relevance is still wrong for this role.
- **Skipping the decommission rule.** Expired certs on a résumé or an LinkedIn page are a credibility risk.
- **Forgetting the reading.** Reading NIST AI RMF, OWASP projects, ATLAS, and ISO/IEC 42001 directly beats any certification's coverage of those documents.
- **Promising the portfolio will replace operational artifacts.** The SOP, the risk register, the measurement are the artifacts the role is judged on; the portfolio adds signal.
- **Unverified specific claims.** Exam codes, prices, and prerequisites change; cite the owning body's current page, not a secondhand description. Flag `needs-research` when a current detail cannot be verified.
- **Neglecting the annual review.** A plan that is not re-opened once a year drifts within a year.

## 6. References

- NIST AI Risk Management Framework (AI RMF 1.0) — <https://www.nist.gov/itl/ai-risk-management-framework>. Framework the specialist knows deeply; backbone of the standards-aligned portion of the portfolio.
- OWASP Machine Learning Security Top 10 — <https://owasp.org/www-project-machine-learning-security-top-10/>. Reading + practice; not a certification. OWASP also publishes the Top 10 for LLM Applications used in mod-109 ex-05.
- MITRE ATLAS — <https://atlas.mitre.org/>. Attacker-perspective knowledge base; used, not certified.
- ISO/IEC 42001:2023 — AI management systems. Published international standard (ISO). Specialists verify training availability through ISO and accredited training bodies.
- IAPP — International Association of Privacy Professionals. Owns AIGP and CIPP certifications. The AIGP Body of Knowledge / Exam Blueprint is versioned; verify the current version at <https://iapp.org/certify/aigp/>.
- ISACA — audit, risk, and security professional body. Has introduced the "Advanced in AI" credential track (AAIA, AAISM, AAIR); verify current offerings and prerequisites at <https://www.isaca.org/credentialing>.
- Hyperscaler AI/ML certifications — AWS Certified Machine Learning Engineer – Associate (<https://aws.amazon.com/certification/certified-machine-learning-engineer-associate/>), Microsoft Azure AI Engineer Associate (<https://learn.microsoft.com/credentials/certifications/azure-ai-engineer/>), Google Cloud Professional Machine Learning Engineer (<https://cloud.google.com/learn/certification/machine-learning-engineer>). Exam codes and blueprints are revised periodically; verify the current code on the provider's page before enrolling.
- mod-101 to mod-112 (this curriculum) — source of the competency map.
- mod-109 exercise-05 — OWASP LLM Top 10 register the specialist cites as demonstrated practice.
- mod-111 exercise-01 — measurement protocol the specialist cites as demonstrated practice.
- mod-112 exercise-01 — SOP / runbook / playbook the specialist cites as demonstrated practice.
- mod-112 exercise-05 — L&D handoff; the team's curriculum this specialist's personal portfolio is distinct from.
