# DIAGNOSTIC REPORT

**Engagement:** The Foundation Sprint — Sprint 1
**Client:** Marlowe & Park *(fictional sample)*
**Sprint 1 Period:** [Fictional dates]
**Author:** Lucian Lungu — Consultant
**Document version:** v1.0
**Confidentiality:** Confidential — Client and Consultant only

---

> ⚠️ **SAMPLE ARTEFACT — Fictional client.**
> Built to demonstrate structure, depth, and quality bar. No real client data.
> All real client engagements remain under NDA.
> © Lucian Lungu — The Foundation Sprint.

---

## 1 · Executive Summary

**Marlowe & Park** is a Series A B2B fintech SaaS providing portfolio-compliance workflow tools to ~30 institutional asset managers across the UK and EU. The platform is functionally healthy and customer-validated. Architecturally, it is **mid-stage maturity** — appropriate for the company's current scale but **not yet ready** for the Series B due-diligence process targeted in nine months.

**Three things the board needs to know:**

1. **The platform will not survive financial-grade due diligence in its current state.** Three specific gaps — vendor concentration risk, absent on-call discipline, and incomplete data-lineage documentation — will each surface as red flags in any institutional-grade DD checklist.
2. **You are paying approximately £40,000/year more for observability than equivalent setups should cost at your scale.** Vendor lock-in with New Relic, combined with Sentry overlap, has compounded over 24 months. This is recoverable in 90 days.
3. **The architecture is sound enough to scale 3–4× without rewrites.** The blueprint we recommend is **evolutionary, not revolutionary** — no platform rebuild needed. The work is in the foundations *around* the platform, not the platform itself.

**Recommendation:** **Proceed to Sprint 2.** Sprint 2 scope should focus on three workstreams: (a) due-diligence-readiness gap-closure, (b) vendor consolidation with negotiated exit, and (c) governance scaffolding sized for 50 engineers (you are at 22; the next 12 months will push you to 40–50).

---

## 2 · Current State Snapshot

### 2.1 Business Context

| Dimension | Current State |
|---|---|
| **Stage** | Series A, raised £8M (Q4 2023), ARR ~£2.4M |
| **Customers** | ~30 institutional asset managers (UK 18, EU 12) |
| **Average contract value** | ~£80,000/year |
| **Net retention** | ~118% (strong) |
| **Runway** | ~22 months at current burn |
| **Next raise** | Series B targeted Q3, ~9 months from today |
| **Strategic optionality** | Two unsolicited acquisition conversations in the last 6 months from US-based RegTech players |
| **Team** | 40 total, 22 engineers (3 squads), 4 PM/design, 6 GTM, 8 operational |
| **Top 3 business risks named by founders** | (1) Series B execution risk, (2) FCA regulatory expansion in mid-2025, (3) potential acquirer's DD timeline pre-empting Series B |

### 2.2 Technical Context

**Architecture in one paragraph:** A modern monolithic Python (FastAPI) backend serving a Next.js frontend, with PostgreSQL as the system-of-record, deployed on AWS in eu-west-1. Recent additions include a Snowflake data warehouse (~6 months old) and a small set of internal services around document ingestion and report generation. The system is not microservice-heavy and the team has resisted premature decomposition — a sound judgment for the current scale.

**Stack inventory:**

| Layer | Technology | Notes |
|---|---|---|
| Frontend | Next.js (App Router) on Vercel | Healthy, modern, well-maintained |
| Backend | FastAPI (Python 3.11) | Single repo, well-organised |
| Database | PostgreSQL 15 (AWS RDS) | Read replica in place; backup discipline is sound |
| Cache | Redis (AWS ElastiCache) | Used appropriately |
| Auth | Auth0 (Enterprise tier) | See §3.2 — cost trajectory concerns |
| Observability | New Relic (APM, infra) + Sentry (errors) | See §3.2 — significant overlap and overspend |
| CI/CD | GitHub Actions | Tests run; deployment to prod is **manual gated push** |
| Data warehouse | Snowflake | Adopted 6 months ago; usage still maturing |
| Hosting | AWS eu-west-1 | Single region; no multi-AZ disaster posture documented |
| IaC | Terraform (~60% of infra) | Partial coverage; the rest is console-managed |

**Engineering team shape:**

- Squad 1 (8 engineers): platform / core API
- Squad 2 (6 engineers): portfolio analytics
- Squad 3 (6 engineers): regulatory reporting
- 2 engineers floating (SRE-adjacent, but no formal SRE charter)
- No dedicated platform team, no dedicated security engineer, no formal QA function (engineers test their own code)

### 2.3 Governance & Process Snapshot

| Area | Current State | Maturity |
|---|---|---|
| KPIs / OKRs | Defined at company level; not consistently cascaded into engineering | Partial |
| SLAs | Customer-facing SLA exists (99.5% uptime); internal team SLOs absent | Partial |
| On-call | Informal — engineering manager carries the pager by default | **Absent (formal)** |
| Incident management | Ad-hoc; postmortems sometimes written, often not | **Weak** |
| Change management | PRs reviewed; production deployment is single-button + Slack announcement | Adequate for scale |
| Access control / RBAC | Implemented at app level; AWS IAM is broad and minimally scoped | **Weak** |
| Documentation | Notion-based; inconsistent maintenance; runbooks largely absent | **Weak** |
| Security audits | None conducted in 18 months; SOC 2 not initiated | **Absent** |
| Backup / DR | Backups in place; DR procedure not tested in 12+ months | **Weak** |

---

## 3 · Gap Analysis

This section maps current state to the next 12-month requirements (Series B-ready foundation, 40–50 engineers, expanded regulatory perimeter).

### 3.1 Architecture & Scalability

**What the next 12 months require:**
- 3–4× transaction volume (driven by customer base doubling)
- Multi-region presence (institutional EU customers asking)
- Document ingestion volume 10× from new regulatory reporting demand

**Current state assessment:**

The core architecture **will support 3–4× scaling** without rewrites, with three caveats:

1. **PostgreSQL is approaching the natural ceiling** of a single primary with one read replica. At 4×, you will need to either (a) shard by tenant, (b) move read-heavy workloads to a CQRS-style pattern, or (c) introduce a service-level read-after-write boundary. The decision needs to be made in the next 6 months — not in the moment.
2. **Single-region deployment will be raised in DD.** Multi-AZ is in place; multi-region is not. For institutional EU customers, this is increasingly table stakes.
3. **Document ingestion pipeline is monolithic.** Splitting it into a job-based queue (SQS + worker fleet) is overdue. This is the highest-leverage architectural decoupling available right now.

**No microservice rewrite is required.** The team's judgment to stay monolithic at current scale has been correct. The work is in *targeted decoupling*, not wholesale decomposition.

### 3.2 Vendor & Cost

This is the single highest-leverage area for immediate impact.

**Observability spend:**

| Vendor | Annual cost | Function | Assessment |
|---|---|---|---|
| New Relic | ~£62,000 | APM, infrastructure metrics, logs | **Overpaid for scale and overlapping with Sentry** |
| Sentry (Business tier) | ~£18,000 | Error tracking | Functional, but partially duplicated by New Relic |
| **Combined** | **~£80,000** | | |

**Benchmark:** A modern observability stack for a Series A SaaS at this scale should cost £35,000–£45,000/year. **The recoverable headroom is approximately £35,000–£45,000/year.** A vendor-replacement decision is recommended within the next 60 days, before annual renewal locks another year.

**Auth0:**

- Current spend: ~£24,000/year (Enterprise tier)
- Trajectory: at 2× customer base, Auth0's MAU-based pricing pushes this to ~£55,000/year within 18 months
- Alternatives worth shortlisting: Clerk (cost-effective for B2B), WorkOS (institutional SSO focus), self-hosted Keycloak (cost-controlled, ops-heavy)
- Decision deadline: before Series B (to avoid the cost line being raised as a margin concern)

**Snowflake:**

- Adopted 6 months ago; usage and cost still scaling
- Current quarterly spend: £4,500
- No usage governance in place — credits are consumed without query-cost discipline
- Recommendation: implement query-cost telemetry and ownership in Sprint 2

### 3.3 Governance & Operations

**Gaps that will surface in due diligence:**

- **No formal on-call rota.** A DD checklist will ask: "How do you handle production incidents at 3am?" The current answer ("the EM picks it up") is not a defensible institutional answer.
- **Incident postmortems are inconsistent.** Auditors and acquirers look for a postmortem cadence and remediation tracking. Current state will not pass.
- **AWS IAM scope is broad.** Engineers have access well beyond what their squad requires. This will be flagged in any security review.
- **No formal change management beyond PR reviews.** For a fintech serving FCA-supervised customers, a documented change-management process is increasingly expected.
- **No quarterly access review.** Departing engineers' AWS / Auth0 / database access is not systematically revoked.

**None of these require large investment.** They require structure and discipline. Sprint 2 will deliver the scaffolding; sustaining them is a leadership-tempo question, not a budget question.

### 3.4 Compliance & Regulatory

The customer base is FCA-supervised. The product handles regulatory-reporting workflows but does not yet handle direct financial transactions (no PCI scope today).

**Likely 12-month regulatory expansion:**

- **EU DORA** (Digital Operational Resilience Act) — applies to financial entities in scope; Marlowe & Park's customers will pass operational-resilience requirements down the supply chain. Expect customer questionnaires asking how Marlowe & Park complies.
- **FCA Operational Resilience requirements** — for UK-supervised customers, similar pass-down dynamic.
- **SOC 2 Type II** — no acquirer or Series B investor will accept *"we'll start it after the round"*. Initiate now.

**Recommendation:** initiate SOC 2 Type II readiness in Q1 (parallel to Sprint 2). Targeting an audit window in 12–14 months allows a Type II report (which requires a 6–12 month observation period) to be ready *during* Series B diligence, not *after*.

### 3.5 Due-Diligence Readiness

If a DD process began tomorrow, the following items would be raised as **material gaps**:

| Gap | Severity | Time to Close |
|---|---|---|
| Absent formal on-call & incident management | High | 4 weeks |
| No SOC 2 in progress | High | 12+ months to Type II |
| Broad AWS IAM scope | Medium-High | 2 weeks |
| Single-region architecture documentation absent | Medium | 6 weeks |
| Incomplete data-lineage documentation (PII flow) | Medium-High | 8 weeks |
| No quarterly access review | Medium | 1 week to instantiate |
| Vendor exit terms not enumerated | Medium | 4 weeks |
| Runbook coverage <40% | Medium | 8 weeks |
| DR procedure untested >12 months | Medium-High | 4 weeks |

**Cumulative time to close all medium-high+ gaps: ~10–12 weeks of focused work**, assuming approximately 1.5 FTE allocated. This is achievable inside the 9-month Series B runway with substantial margin — **if started now**. If started 3 months from now, the margin disappears.

---

## 4 · Risk Map

Risks scored Likelihood (L) × Impact (I) × Time-to-Bite (T). Each risk has an owner and a proposed mitigation. Time-to-bite is measured in months; lower = more urgent.

| # | Risk | L | I | T (months) | Owner | Mitigation |
|---|---|---|---|---|---|---|
| R1 | Series B DD surfaces material gaps that delay or repricedown the round | High | High | 6 | CEO | Close gaps 3.1–3.5 ahead of round |
| R2 | New Relic contract auto-renews at premium pricing before consolidation can complete | Medium | Medium | 3 | CFO | Issue 60-day non-renewal notice now; finalise vendor decision in Sprint 2 |
| R3 | Production incident at 3am with no on-call coverage results in extended customer outage | Medium | High | Ongoing | Head of Eng | Establish formal on-call rota (Sprint 2) |
| R4 | DORA-equivalent customer questionnaire received without prepared responses | High | Medium | 6 | CTO + Compliance lead | Build compliance-response pack (Sprint 2) |
| R5 | PostgreSQL primary capacity ceiling reached unexpectedly | Low | High | 12 | Platform Squad lead | Plan sharding / read-split decision in Sprint 2 |
| R6 | Departing engineer retains access to production systems | Medium | High | Ongoing | Head of Eng + IT | Quarterly access review + offboarding checklist (Sprint 2) |
| R7 | Snowflake costs scale unchecked due to absent query-cost governance | Medium | Low-Medium | 6 | Data lead | Cost telemetry + ownership (Sprint 2) |
| R8 | Acquirer-led DD pre-empts Series B with insufficient preparation time | Low-Medium | Very High | 6 | CEO | Build DD-ready data room in Sprint 2 |
| R9 | AWS IAM breach via over-scoped engineering credentials | Low | Very High | Ongoing | Head of Eng | IAM scope tightening (Sprint 2) |
| R10 | Auth0 cost scales to >£50k/year before alternative is evaluated | High | Medium | 12 | CTO | Auth0 alternative shortlist in Sprint 2 |
| R11 | DR procedure fails when first tested under pressure | High | High | Unknown — depends on next incident | Head of Eng | DR rehearsal in Sprint 2 |
| R12 | SOC 2 not initiated before DD; institutional buyers reject without it | High | High | 9 | CEO + Head of Eng | Initiate SOC 2 Type II readiness in Q1 |

**Top 3 risks by urgency × impact:** R1, R2, R8.
**Top 3 risks by sheer impact:** R8, R9, R12.

---

## 5 · Decision-Priority List

The five decisions that should be made in the next 90 days. Each is sharpened, deadline-attached, and accompanied by the *"if it were my company"* recommendation.

### Decision 1 — Observability vendor consolidation

- **Decision:** Replace New Relic + Sentry combination with consolidated observability platform.
- **Deadline:** Vendor selected by [Sprint 2 week 4]; migration started by [Sprint 2 + 30 days]; non-renewal notice to New Relic by [day 60].
- **Cost of getting it wrong:** £35k–£45k/year recoverable spend left on the table; ongoing operational friction; vendor's "renewal trap" pricing locks in for another 24 months.
- **Recommendation (if it were my company):** Run a formal evaluation against three finalists — Datadog, Grafana Cloud + Sentry kept, Honeycomb. Lead toward **Datadog** at this stage given the team's preference for integrated tooling and limited SRE bandwidth. Negotiate hard on 2-year commit with year-1 ramp pricing. See accompanying Vendor Shortlist document.

### Decision 2 — Formal on-call & incident management

- **Decision:** Stand up a formal on-call rota, paging integration, incident-management process, and postmortem cadence.
- **Deadline:** Operational by [Sprint 2 + 30 days].
- **Cost of getting it wrong:** Material DD gap; engineer burnout (the EM cannot sustainably carry every page); reputational risk on first significant outage.
- **Recommendation (if it were my company):** Use the squads-rotating model (each squad takes a week, primary + secondary). Tool: PagerDuty Business at this scale. Pair launch with an **engineer on-call differential** in compensation — formalising the responsibility deserves formalising the pay. Sprint 2 delivers the runbook backbone for the first 25 most-likely incidents.

### Decision 3 — SOC 2 Type II readiness initiation

- **Decision:** Engage a SOC 2 readiness partner and begin the 6–12 month observation period that an Type II audit requires.
- **Deadline:** Partner selected by [Sprint 2 + 14 days]; observation period started by [Sprint 2 + 30 days].
- **Cost of getting it wrong:** Series B investor or strategic acquirer rejects the deal pending SOC 2; or accepts with a haircut on terms. Either is a material outcome.
- **Recommendation (if it were my company):** Use a SOC 2-in-a-box partner (Vanta, Drata, or Secureframe) rather than a traditional auditor at this stage — this is a Series A move. Switch to a Big-4-grade auditor for the actual Type II report in 12 months. Cost: ~£15k–£25k for the platform + first year.

### Decision 4 — Auth0 alternative evaluation

- **Decision:** Shortlist and evaluate alternatives to Auth0 before MAU-based pricing escalation makes the migration cost-prohibitive.
- **Deadline:** Shortlist by [Sprint 2 + 60 days]; decision deadline before Series B close.
- **Cost of getting it wrong:** £30k+/year cost overhead by Series B; the line item becomes a focal point of margin scrutiny during DD.
- **Recommendation (if it were my company):** Evaluate Clerk (for B2B fit and price), WorkOS (for institutional SSO depth), Auth0 retained at re-negotiated rate. **Do not self-host Keycloak** at this scale and team shape; the operational cost outweighs the savings.

### Decision 5 — Document-ingestion pipeline decoupling

- **Decision:** Move document ingestion from the monolithic backend into a job-based queue + worker fleet (SQS + workers).
- **Deadline:** Architectural decision by [Sprint 2 end]; implementation in Q1–Q2.
- **Cost of getting it wrong:** When the 10× document-volume requirement lands from the regulatory expansion, the monolith will become the system bottleneck. Latency and reliability both degrade.
- **Recommendation (if it were my company):** Decouple. The team has the skill, and the change is well-scoped. This is the highest-leverage architectural change available; everything else can wait.

### Watch-list (not in the top 5 but flagged)

- PostgreSQL sharding/read-split decision — bring forward to Q2 evaluation
- Multi-region architecture decision — bring forward to Q3 evaluation
- Dedicated platform team formation — bring forward to Q2 hiring planning
- Quarterly access review process — instantiate in Sprint 2, low cost

---

## 6 · Go / No-Go Recommendation

**Recommendation: PROCEED TO SPRINT 2.**

The Foundation Sprint engagement is correctly scoped for Marlowe & Park's current situation. The diagnostic has surfaced **specific, actionable, time-bound work** with clear ownership and quantified value. The team is sound, the architecture is sound, and the gaps are gaps of *foundational structure* — not of competence or vision.

**Proposed Sprint 2 scope refinement:**

| Workstream | Sprint 2 Output |
|---|---|
| Vendor consolidation | Architectural Blueprint + Vendor Shortlist (observability) + Decision Framework for Auth0 |
| Operational foundation | On-call rota design + Incident management process + First 25 runbooks + IAM scope tightening |
| Due-diligence readiness | DD-readiness data room outline + SOC 2 partner shortlist + Compliance-response pack template |
| Governance scaffolding | KPI/OKR/SLA/SLO framework sized for 50 engineers + Quarterly access review process |
| Strategic architecture | Document-ingestion decoupling design + PostgreSQL scaling decision framework + Multi-region option analysis |

The proposed Sprint 2 scope is achievable in two calendar weeks at the engagement's defined cadence.

**Alternative paths considered and rejected:**

- *Diagnostic-only — terminate after Sprint 1.* Rejected: the gap-closure work needs senior strategic guidance to be done correctly. The diagnostic alone gives the picture but not the path.
- *Expand to Sprint 3 (Full Build-Ready).* Considered, not yet recommended. Re-evaluate at the end of Sprint 2. If the document-ingestion decoupling design needs more depth than Sprint 2 can give, Sprint 3 is the right add.

---

## 7 · Methodology Note

### Sources consulted during Sprint 1

- 12 stakeholder interviews (45 minutes each): CEO, CTO, Head of Engineering, 3 squad leads, Head of Product, CFO, Head of Compliance, Head of GTM, 2 senior engineers
- Architecture documentation review: 8 documents, Confluence and Notion
- Codebase: read-access granted, structural review only (no deep audit)
- Vendor contracts: top 5 reviewed (Auth0, New Relic, Sentry, Snowflake, AWS Enterprise Support)
- Recent postmortems: 7 incidents in the last 6 months reviewed
- Last 2 quarterly board updates: reviewed
- Customer SLA: reviewed
- AWS console walkthrough: 90 minutes with the platform squad lead

### Known unknowns

- **Codebase quality (deep)**: Sprint 1 included a structural review but not a deep code audit. The conclusions in §3.1 assume the code reflects what the architecture diagrams show. A formal code audit was out of scope.
- **Customer concentration economics**: financial customer-by-customer churn risk was not analysed in detail. The CFO has a model that was not shared in Sprint 1.
- **Competitive landscape detail**: not in scope of this engagement.

### Confidentiality note

All stakeholder input has been synthesised. Specific quotations or attributions to individual interviewees have been deliberately avoided in this document. The Consultant retains interview notes for the duration of the engagement; they are destroyed at engagement close, per the NDA.

---

## Document Control

| Field | Value |
|---|---|
| Document | Diagnostic Report — Marlowe & Park |
| Engagement | The Foundation Sprint — Sprint 1 |
| Version | v1.0 |
| Author | Lucian Lungu |
| Distribution | CEO, CTO, Head of Engineering (Marlowe & Park) · Consultant |
| Classification | Confidential |

---

> ⚠️ **SAMPLE ARTEFACT — Fictional client "Marlowe & Park."**
> Built to demonstrate structure, depth, and quality bar. No real client data.
> All real client engagements remain under NDA.
> © Lucian Lungu — The Foundation Sprint.
