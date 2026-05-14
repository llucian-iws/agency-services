# LIVING SYSTEMS MAP

**Engagement:** The Foundation Sprint — Sprint 2
**Client:** Marlowe & Park *(fictional sample)*
**Document type:** Living document — versioned, dated, designed for ongoing maintenance by the Client's engineering organisation
**Author (v1.0):** Lucian Lungu — Consultant
**Document version:** v1.0
**Update cadence:** Quarterly review; ad-hoc updates on material change

---

> ⚠️ **SAMPLE ARTEFACT — Fictional client.**
> Built to demonstrate structure, depth, and quality bar. No real client data.
> © Lucian Lungu — The Foundation Sprint.

---

## 1 · Map Overview

### What this document is

This is the **Living Systems Map** for Marlowe & Park's production platform. It documents:

- How services fit together at the system level
- How data flows through the platform
- Who owns what, who decides what, and where institutional accountability lives
- Where the structural risk currently sits

### What it is *not*

- It is not a runbook collection. Runbooks live in `/runbooks/` in the engineering Notion.
- It is not a service-by-service API spec. API specs live in each service's repository.
- It is not a one-time artefact. **Documents that don't get updated stop being trusted.** Update cadence is quarterly review at minimum; ad-hoc on any material architectural or ownership change.

### How to maintain it

- **Quarterly review** in the Engineering Leadership meeting (Q1, Q2, Q3, Q4)
- **Ad-hoc updates** when: (a) a service is added or removed, (b) a major dependency changes, (c) ownership shifts, (d) a critical risk is closed or surfaced
- **Owner:** Head of Engineering (final accountable owner); maintained day-to-day by the Platform Squad lead
- **Change Log:** every material edit is logged in §7 with date, editor, and one-line reason

### Versioning

| Version | Date | Editor | Summary |
|---|---|---|---|
| v1.0 | [Sprint 2 final week] | Lucian Lungu | Initial map handed off at Foundation Sprint close |

---

## 2 · System Context Diagram

> *(In the final PDF version, this section contains a single diagram. In this markdown sample, the diagram is described textually so the structure is clear.)*

**System context — diagram description:**

At the centre sits the **Marlowe & Park platform**, hosted in AWS eu-west-1.

**External actors connecting INTO the platform:**

- **Asset Manager users** (browser, ~30 customer organisations) → via HTTPS → Web Frontend (Next.js on Vercel)
- **Customer back-office systems** → via REST API + OAuth 2.0 → Public API Gateway
- **Compliance Officers** at customer orgs → via SSO (Auth0) → Web Frontend

**External services the platform DEPENDS ON:**

- **Auth0** — identity & SSO
- **AWS** — compute, storage, networking, data (RDS, ElastiCache, S3, SQS)
- **Snowflake** — analytics warehouse
- **New Relic + Sentry** *(transitioning to Datadog per Vendor Shortlist v1.0)*
- **Stripe** — billing (low volume; institutional customers billed via invoice)
- **SendGrid** — transactional email
- **Document storage provider** — encrypted document blob storage (S3-backed)
- **Regulatory data feeds** — 4 third-party data providers (Bloomberg, S&P, FactSet, ICE)

**Outbound integrations:**

- **Customer back-office systems** — outbound webhooks for compliance event delivery
- **FCA portals** — outbound report submission (low volume)

The platform itself currently runs as **one primary backend service + 4 internal services + 1 worker fleet**. See §3.

---

## 3 · Service Catalogue

Services are grouped by tier. **Tier definitions** at the foot of this section.

### 3.1 Tier 0 (Critical Path — User Outage if Down)

| Service | Purpose | Owner | Runtime | Key Dependencies | Notes |
|---|---|---|---|---|---|
| **Web Frontend** | User-facing application | Squad 1 (Platform) | Next.js on Vercel | Auth0, Core API | Healthy; well-instrumented |
| **Core API** | Primary backend; portfolio & compliance domain | Squad 1 (Platform) | FastAPI on AWS ECS | PostgreSQL primary, Redis, Auth0 | The system-of-record; SPoF concentration |
| **Auth flow (Auth0)** | Identity, SSO, MFA | External (vendor) + Squad 1 oversight | Auth0 hosted | — | Vendor dependency; pricing concern (see §6 / Decision Framework v1.0) |
| **PostgreSQL primary** | System-of-record | Squad 1 (Platform) | AWS RDS PostgreSQL 15 (Multi-AZ) | — | Approaching single-primary ceiling at projected 12-month growth |

### 3.2 Tier 1 (Important — Degraded Function if Down)

| Service | Purpose | Owner | Runtime | Key Dependencies | Notes |
|---|---|---|---|---|---|
| **Portfolio Analytics Service** | Compute portfolio risk metrics | Squad 2 (Analytics) | FastAPI on ECS | Core API, Snowflake, regulatory feeds | Compute-heavy; should remain decoupled from Core API |
| **Regulatory Reporting Service** | Report generation, submission tracking | Squad 3 (Reporting) | FastAPI on ECS | Core API, regulatory feeds, FCA portals | Will scale 10× under H2 regulatory expansion |
| **Document Ingestion Service** | Customer document upload, parsing, indexing | Squad 1 (Platform) | FastAPI on ECS — **monolithic, slated for decoupling** | S3, PostgreSQL, OCR vendor | **Architectural decoupling planned — see Decision 5 in Diagnostic Report** |
| **Document Storage (S3)** | Encrypted document blob storage | Squad 1 (Platform) | AWS S3 + KMS | — | Healthy; access patterns well-governed |

### 3.3 Tier 2 (Auxiliary — Internal/Reporting if Down)

| Service | Purpose | Owner | Runtime | Key Dependencies | Notes |
|---|---|---|---|---|---|
| **PostgreSQL read replica** | Read offload for analytics | Squad 1 (Platform) | AWS RDS read replica | PostgreSQL primary | One replica today; add second in Q1 |
| **Redis (ElastiCache)** | Session cache, rate limit, hot data | Squad 1 (Platform) | AWS ElastiCache | — | Healthy |
| **Snowflake warehouse** | Analytics / BI / business reporting | Data lead (cross-squad) | Snowflake | Core API (CDC), regulatory feeds | Adopted 6 months ago; usage governance to be added in Sprint 2 |
| **Worker fleet (general)** | Background jobs, retries, scheduled tasks | Squad 1 (Platform) | AWS ECS Fargate | Core API, SQS, third-party APIs | Healthy; scale tested to ~5× current volume |

### Tier definitions

- **Tier 0** — If down, the customer cannot use the product. Page immediately. SLO: 99.95% monthly.
- **Tier 1** — If down, the customer experiences degraded function but core workflows remain accessible. Page during business hours; lower priority overnight. SLO: 99.5% monthly.
- **Tier 2** — If down, internal or reporting impact only. Investigate next business day. SLO: 99% monthly.

---

## 4 · Data Flow Map

> *(In the final PDF version, this section contains a directional data-flow diagram. Described textually here.)*

### Primary data flows (six flows; the others either branch from or feed into these)

**Flow 1 — User action to system-of-record write**

User browser (Web Frontend) → Core API (validation, business logic) → PostgreSQL primary (write) → CDC stream to Snowflake (eventual, ~5 min lag) → audit log to S3 (immutable, 7-year retention)

**Flow 2 — Customer document ingestion**

Customer upload → Web Frontend → Document Ingestion Service → S3 (encrypted at rest, KMS-managed) → OCR vendor → parsed metadata to PostgreSQL → notification to Core API → user notified via email (SendGrid)

**Flow 3 — Portfolio analytics computation**

Scheduled trigger → Portfolio Analytics Service → reads PostgreSQL read replica + regulatory data feeds → computes metrics → writes back to Core API → user-facing dashboards refresh

**Flow 4 — Regulatory report generation**

Customer-triggered or scheduled → Regulatory Reporting Service → reads PostgreSQL primary (point-in-time) + regulatory feeds → generates report → S3 (encrypted) → optional outbound submission to FCA portal → audit log to S3

**Flow 5 — Compliance event webhook to customer back-office**

Compliance event in Core API → outbound webhook → customer back-office system (with retry and dead-letter via SQS) → audit log to S3

**Flow 6 — Business analytics**

PostgreSQL primary → CDC stream → Snowflake → BI tools (Looker, internal) → leadership dashboards

### PII / sensitive data inventory

| Data category | Stored where | Retention | Encryption at rest |
|---|---|---|---|
| Customer org metadata | PostgreSQL primary | Lifetime + 7 years post-termination | Yes (RDS-managed KMS) |
| End-user identity (name, email) | PostgreSQL primary, Auth0 | Lifetime + 7 years | Yes (RDS + Auth0) |
| MFA secrets | Auth0 only | Lifetime | Yes (Auth0-managed) |
| Portfolio data | PostgreSQL primary, Snowflake | 7 years | Yes |
| Regulatory documents | S3 | 7 years (regulatory minimum) | Yes (KMS-managed CMK) |
| Audit logs | S3 (immutable, Object Lock) | 7 years | Yes (KMS) |
| Application logs (with redaction) | Datadog *(post-migration)* | 90 days hot, 12 months cold | Yes (vendor-managed) |

### Data residency

All primary data resides in **AWS eu-west-1**. Snowflake account is **EU-region (eu-west-1)**. No US-region data residency today. *(Multi-region option analysis is in Decision Framework v1.0.)*

---

## 5 · Ownership & Decision Rights

Decision rights are documented at the **area** level (not the service level) to avoid micro-bureaucracy. For each area: **Accountable** (one person; final call), **Consulted** (must be heard before deciding), **Informed** (notified after).

| Area | Accountable | Consulted | Informed |
|---|---|---|---|
| Production architecture changes | Head of Engineering | CTO, Squad leads | Whole engineering org |
| Vendor selection >£10k/year | CTO | CFO, Head of Engineering | CEO |
| Vendor selection <£10k/year | Head of Engineering | Squad leads | CTO |
| Production deployment authorisation | Squad lead (own service) | On-call engineer | Head of Engineering |
| Production incident command | On-call primary | On-call secondary, Squad lead of affected service | Head of Engineering (and CTO if Tier 0) |
| Security & access policy | Head of Engineering | CTO, Head of Compliance | Whole engineering org |
| Customer-facing SLA changes | CTO | CEO, Head of GTM | Whole company |
| Regulatory commitment changes | Head of Compliance | CTO | CEO, Head of Engineering |
| Hiring (engineering) | Head of Engineering | Squad lead of the target squad | CTO, CEO |
| Disaster recovery readiness | Head of Engineering | CTO, Squad 1 lead | CEO |

### Boundary clarifications

- **The CTO does not authorise production deployments.** The on-call engineer + squad lead does.
- **The CEO does not authorise vendor selections under £10k/year.** Head of Engineering does, with squad-lead consultation.
- **The Head of Compliance owns the regulatory commitment, not the implementation.** Implementation is owned by the engineering organisation.

These boundaries should be reviewed in Q1 once headcount crosses 30 engineers; team scaling will pressure several of these (notably "production deployment authorisation").

---

## 6 · Risk Surface

This section mirrors the Risk Map from the Diagnostic Report v1.0 but expressed against the systems above. Each entry links to the service or area where the risk lives.

| Risk ID | Risk | Affected Area | Status | Mitigation Owner |
|---|---|---|---|---|
| R1 | Series B DD surfaces material gaps | Cross-system | Active — Sprint 2 closing | CEO |
| R2 | New Relic renewal trap | Observability stack | Closing — Datadog migration committed | CTO |
| R3 | No formal on-call | Operations | Closing — rota stands up in Sprint 2 + 30 days | Head of Eng |
| R4 | DORA / customer compliance questionnaire risk | Regulatory area | Active — compliance pack in build | Head of Compliance + CTO |
| R5 | PostgreSQL primary ceiling | Tier 0 (Core API, PG primary) | Open — decision framework drafted, decision in Q2 | Squad 1 lead |
| R6 | Departing engineer access not revoked | Cross-cutting (IAM, Auth0) | Closing — quarterly review process active in Q1 | Head of Eng + IT |
| R7 | Snowflake cost runaway | Snowflake area | Closing — query-cost telemetry in Sprint 2 deliverables | Data lead |
| R8 | Acquirer-led DD pre-empts Series B | Cross-system | Active — DD data room in build | CEO |
| R9 | AWS IAM over-scoped credentials | AWS account | Closing — IAM scope tightening committed | Head of Eng |
| R10 | Auth0 cost trajectory | Tier 0 (Auth flow) | Open — alternative shortlist drafted | CTO |
| R11 | DR procedure untested | Cross-system | Open — DR rehearsal scheduled Q1 | Head of Eng |
| R12 | SOC 2 not initiated | Cross-cutting | Closing — partner selection in Sprint 2 | CEO + Head of Eng |

### Single Points of Failure (current)

- **PostgreSQL primary** — Multi-AZ today; not multi-region. Becomes more critical as PG ceiling approaches.
- **Auth0 dependency** — single auth vendor; outage = total customer outage. No documented fallback today.
- **Core API monolith** — most platform logic lives here. Cross-cutting outage if it goes down. Decoupling work is *targeted* in Sprint 2 (document ingestion first).

---

## 7 · Change Log

Maintained chronologically. Every material edit logged with date, editor, and one-line reason. Entries are append-only; corrections are added as new entries that reference the prior one.

| Date | Editor | Change | Reason |
|---|---|---|---|
| [Sprint 2 final week] | Lucian Lungu | Initial document v1.0 | Foundation Sprint handoff |
| | | | |
| | | | |

*(Subsequent edits to be appended by the Marlowe & Park engineering organisation.)*

---

## 8 · Document Control

| Field | Value |
|---|---|
| Document | Living Systems Map — Marlowe & Park |
| Engagement | The Foundation Sprint — Sprint 2 |
| Version | v1.0 |
| Author | Lucian Lungu |
| Distribution | All engineering staff (Marlowe & Park) · Consultant |
| Classification | Confidential — Internal |
| Update cadence | Quarterly review + ad-hoc on material change |
| Owner (post-handoff) | Head of Engineering; day-to-day: Squad 1 (Platform) lead |

---

> ⚠️ **SAMPLE ARTEFACT — Fictional client "Marlowe & Park."**
> Built to demonstrate structure, depth, and quality bar. No real client data.
> All real client engagements remain under NDA.
> © Lucian Lungu — The Foundation Sprint.
