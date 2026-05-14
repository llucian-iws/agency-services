# 12-MONTH TECHNOLOGY ROADMAP

**Engagement:** The Foundation Sprint — Sprint 2
**Client:** Marlowe & Park *(fictional sample)*
**Period covered:** Q1–Q4 [year]
**Author:** Lucian Lungu — Consultant
**Document version:** v1.0
**Owner (post-handoff):** Head of Engineering, reviewed quarterly with the Board

---

> ⚠️ **SAMPLE ARTEFACT — Fictional client.**
> Built to demonstrate structure, depth, and quality bar. No real client data.
> © Lucian Lungu — The Foundation Sprint.

---

## 1 · Roadmap Narrative

Marlowe & Park enters the next twelve months with **two parallel pressures**: the Series B raise, planned for Q3, and the regulatory expansion landing in H2 that will push document-ingestion volume 10×. The roadmap is shaped accordingly.

The arc is four phases:

- **Q1 — Foundation closure.** Close the due-diligence-readiness gaps surfaced in Sprint 1. Migrate observability. Stand up operational discipline. *Q1 is the unglamorous quarter; it is the one that unlocks every other quarter.*
- **Q2 — Architecture preparation.** Decouple the document-ingestion pipeline. Confirm the PostgreSQL scaling path. Initiate SOC 2 observation period. Hire the senior platform engineer.
- **Q3 — Series B execution.** The data room is ready. The board materials are ready. Engineering operates at investor-ready cadence. Limited new architectural commitments during the raise.
- **Q4 — Post-raise expansion.** Multi-region decision executed. SOC 2 Type II audit window opens. Document-ingestion scaling lands ahead of the regulatory volume surge.

Every milestone in this roadmap has been **chosen because it unblocks the next**. Nothing is here because it's interesting. The judgment principle throughout: *if Marlowe & Park were my company, what would I refuse to defer?*

---

## 2 · 12-Month Visual Timeline

> *(In the final PDF version, this section contains a landscape Gantt-style timeline. Described as a structured table here for the markdown sample.)*

| Workstream | Q1 | Q2 | Q3 | Q4 |
|---|---|---|---|---|
| **Platform / Architecture** | Observability migration | Document ingestion decoupling | PG scaling decision committed | Multi-region option executed |
| **Vendors** | Datadog cutover · Auth0 evaluation | Auth0 decision | (Quiet — Series B period) | Snowflake cost governance refined |
| **Operations** | On-call rota live · 25 runbooks · IAM tightening | DR rehearsal · Incident-mgmt v1 mature | Operational cadence in DD-readable state | Quarterly review process matured |
| **Compliance / SOC 2** | SOC 2 partner selected · observation period start | Type II controls in production | Continuous monitoring | Type II audit window opens |
| **Governance** | KPI/OKR/SLA/SLO baseline | Engineering OKRs cascaded | Board-cadence reporting | Annual review + reset |
| **Hiring** | Senior platform/SRE hired | (Stable) | Hiring frozen during raise | Post-raise hiring plan executed |
| **Series B preparation** | Data room scaffolded | Data room mature · narrative drafted | **Series B raise** | (Closed — focus on execution) |

---

## 3 · Quarter-by-Quarter Detail

### Q1 — Foundation Closure

**Theme:** *"Close the gaps. Build the muscles. Buy nothing new that isn't on the critical path."*

**Milestones:**

| # | Milestone | Target | Success metric | Owner |
|---|---|---|---|---|
| Q1.1 | Datadog contract signed, migration plan finalised | Week 2 | Contract signed; New Relic non-renewal notice issued | CTO |
| Q1.2 | Datadog instrumentation complete across all 3 squads | Week 8 | 100% of services emitting metrics, traces, logs to Datadog | Squad 1 lead |
| Q1.3 | Sentry decommissioned; New Relic retired | Week 12 | Both vendors sunset; cost recovery realised | CTO |
| Q1.4 | Formal on-call rota live with PagerDuty | Week 4 | 24/7 coverage, paging tested, escalation tested | Head of Eng |
| Q1.5 | First 25 runbooks written | Week 10 | Coverage of the 25 most-likely incident scenarios | Squad leads (collectively) |
| Q1.6 | AWS IAM scope tightened to least-privilege per role | Week 6 | Zero engineers with `Administrator` access; per-role policies in place | Head of Eng |
| Q1.7 | Quarterly access review process instantiated | Week 3 | First review complete; departing-engineer offboarding checklist live | Head of Eng + IT |
| Q1.8 | SOC 2 partner selected; observation period started | Week 6 | Vanta / Drata / Secureframe contract live; first scan complete | CEO + Head of Eng |
| Q1.9 | KPI/OKR/SLA/SLO framework v1 baseline | Week 8 | Document published; first SLOs measured against | Head of Eng |
| Q1.10 | Senior platform/SRE hire — offer signed | Week 12 | Signed offer; start date set | Head of Eng + CEO |

**Investment envelope:**
- Vendor: Datadog year-1 (~£42k), SOC 2 platform (~£15k), PagerDuty (~£6k)
- Hiring: 1 senior platform engineer (compensation envelope ~£140k)
- Engineer time: ~30% of Squad 1, ~15% of Squads 2 & 3

**Critical dependencies:** none external. Q1 is the quarter Marlowe & Park controls fully.

---

### Q2 — Architecture Preparation

**Theme:** *"Make the platform investor-defensible and customer-resilient. Document-ingestion decoupling is the headline."*

**Milestones:**

| # | Milestone | Target | Success metric | Owner |
|---|---|---|---|---|
| Q2.1 | Document ingestion decoupling design approved | Week 2 | Architecture decision record signed off by Head of Eng + CTO | Squad 1 lead |
| Q2.2 | Document ingestion decoupling shipped to staging | Week 8 | SQS + worker fleet operating against staging traffic | Squad 1 |
| Q2.3 | Document ingestion live in production | Week 12 | 100% of new document uploads through the decoupled pipeline | Squad 1 lead |
| Q2.4 | Auth0 alternative shortlist + decision | Week 4 | Vendor chosen; migration plan or stay-with-Auth0 renegotiation finalised | CTO |
| Q2.5 | PostgreSQL scaling-path decision committed | Week 6 | Architecture decision record approved: shard / read-split / boundary | CTO + Squad 1 lead |
| Q2.6 | DR rehearsal conducted | Week 10 | Rehearsal report; remediation items identified and scheduled | Head of Eng |
| Q2.7 | Incident-management v1 maturity (5 incidents observed) | Ongoing | All 5 have postmortems within 5 business days; remediation tracking live | Head of Eng |
| Q2.8 | Engineering OKRs cascaded from company OKRs | Week 4 | Per-squad OKRs published; squad leads accountable | Head of Eng |
| Q2.9 | SOC 2 controls in production for observation | Week 8 | All defined controls running and measured | Head of Eng + SOC 2 partner |
| Q2.10 | Series B data room — first draft populated | Week 12 | All sections drafted; gap list scoped for Q3 | CTO + CEO |

**Investment envelope:**
- Vendor: ongoing Datadog + SOC 2 + PagerDuty
- Auth0: potential migration cost (£10–25k depending on chosen alternative)
- Engineer time: ~40% of Squad 1 (document decoupling is dominant)

**Critical dependencies:**
- Q1.10 (platform/SRE hire) → Q2.6 (DR rehearsal quality)
- Q2.1 (decoupling design) → Q2.2 (shipping)

---

### Q3 — Series B Execution

**Theme:** *"The data room is ready. The narrative is ready. The platform is investor-defensible. We do not start anything new during the raise."*

**Milestones:**

| # | Milestone | Target | Success metric | Owner |
|---|---|---|---|---|
| Q3.1 | Series B data room — production-ready | Week 2 | All sections complete; reviewed by external advisor | CEO + CTO |
| Q3.2 | Board materials for Series B pitch | Week 4 | Tech section reviewed and rehearsed | CTO |
| Q3.3 | Engineering operating cadence at DD-readable state | Ongoing | Weekly snapshots match DD-checklist expectations | Head of Eng |
| Q3.4 | New architectural commitments frozen during raise | Q3 entire | Zero new vendor commits >£10k/yr until raise closes | CTO |
| Q3.5 | Customer compliance-response pack mature | Week 6 | Response time on customer questionnaires <5 business days | Head of Compliance |
| Q3.6 | Hiring frozen during raise *(typical)* | Q3 entire | Open roles parked or filled by week 1 | Head of Eng + CEO |
| Q3.7 | Series B raise closes *(target)* | Week 12 | Term sheet → close | CEO |

**Investment envelope:** materially lower than Q1/Q2. Q3 is consolidation, not expansion.

**Critical dependencies:** all prior quarters land before Q3.1. If Q1/Q2 slip, Q3 slips proportionally and Series B timing is at risk.

---

### Q4 — Post-Raise Expansion

**Theme:** *"Use the capital. Land multi-region. Open the SOC 2 audit window. Scale ahead of the regulatory document surge."*

**Milestones:**

| # | Milestone | Target | Success metric | Owner |
|---|---|---|---|---|
| Q4.1 | Multi-region architecture decision executed | Week 4 | First production traffic in second region (likely eu-central-1) | CTO + Squad 1 |
| Q4.2 | Document-ingestion capacity scaled for 10× volume | Week 6 | Load test confirms 10× capacity; autoscaling policies in place | Squad 1 lead |
| Q4.3 | SOC 2 Type II audit window opens | Week 8 | Auditor engaged; audit period begins | Head of Eng + auditor |
| Q4.4 | Post-raise hiring plan executed | Ongoing | Headcount plan delivered to plan ± 1 hire | Head of Eng |
| Q4.5 | Snowflake cost governance v2 (post-scale) | Week 10 | Per-query cost ownership in place; quarterly review cadence | Data lead |
| Q4.6 | Annual KPI/OKR review and reset for next year | Week 12 | Year-end review; next-year OKRs published | CEO + Head of Eng |

**Investment envelope:** materially higher post-raise. Multi-region build is the single largest line item.

**Critical dependencies:** Series B close (Q3.7) → all Q4 milestones. Without the raise, Q4 narrows substantially.

---

## 4 · Critical Dependencies

These are the cross-quarter dependencies that, if slipped, cause downstream slippage and threaten the Series B timing.

```
Q1.1 Datadog signed
  └─→ Q1.2 instrumentation
       └─→ Q1.3 decommission
            └─→ Q1 cost recovery realised (NEEDED for Series B margin story)

Q1.4 on-call rota
  └─→ Q1.5 runbooks
       └─→ Q2.6 DR rehearsal
            └─→ Q3.3 DD-readable operational cadence

Q1.8 SOC 2 partner selected
  └─→ Q1 observation start (NEEDED — 6-12 months observation REQUIRED for Type II)
       └─→ Q2.9 controls in production
            └─→ Q3.5 customer compliance pack mature
                 └─→ Q4.3 SOC 2 audit window opens

Q1.10 platform/SRE hire
  └─→ Q2.6 DR rehearsal quality
       └─→ Q2.2 document decoupling shipping quality

Q2.1 decoupling design
  └─→ Q2.2 shipped to staging
       └─→ Q2.3 live in production
            └─→ Q4.2 10× capacity ready (NEEDED for H2 regulatory surge)

Q3.7 Series B raise closes
  └─→ Q4.1 multi-region
  └─→ Q4.4 post-raise hiring
```

### Single-point-of-failure dependencies

- **Q1.8 (SOC 2 observation start).** If this slips, the Type II audit window cannot open in Q4. There is no compression possible — observation period is calendar-bound.
- **Q1.10 (platform/SRE hire).** If this slips beyond Q1, Q2.6 and Q2.2 quality both degrade. Backup plan: contract a senior fractional SRE for 6 months.

---

## 5 · Reporting Cadence

The roadmap is reviewed at multiple cadences. Each cadence has a specific audience and decision type.

| Cadence | Audience | Format | Decision Type |
|---|---|---|---|
| **Weekly** | Engineering leadership | Slack thread + 1-page snapshot | Tactical adjustments; blocker escalation |
| **Monthly** | Executive team (CEO, CTO, Head of Eng, CFO) | 4-page deck | Milestone slippage; investment-envelope adjustments |
| **Quarterly** | Board | Slide deck + Q&A | Major architectural decisions; budget reset; OKR review |
| **Quarterly** | All Engineering | Town hall | Communication; team-level adjustments |
| **Annual** | Board + Executive | Full review and reset | Next-year roadmap; budget; org changes |

### Re-baseline triggers

The roadmap is re-baselined (rather than incrementally adjusted) only on these triggers:

- Material change in Series B timing (acceleration or delay >30 days)
- Material change in regulatory environment landing earlier than projected
- Material strategic event (acquisition conversation reaches LOI)
- Material capacity change (loss of >2 senior engineers, or material new hire)

Re-baselines are approved by the **CEO + CTO** jointly and communicated to the Board.

---

## 6 · Document Control

| Field | Value |
|---|---|
| Document | 12-Month Technology Roadmap — Marlowe & Park |
| Engagement | The Foundation Sprint — Sprint 2 |
| Version | v1.0 |
| Author | Lucian Lungu |
| Distribution | Executive team, Board, all engineering leadership |
| Classification | Confidential |
| Owner (post-handoff) | Head of Engineering |
| Review cadence | Weekly tactical · Quarterly strategic · Annual reset |
| Related artefacts | Diagnostic Report v1.0; Vendor Shortlist v1.0; Living Systems Map v1.0; Board-Ready Slide Deck v1.0 |

---

> ⚠️ **SAMPLE ARTEFACT — Fictional client "Marlowe & Park."**
> Built to demonstrate structure, depth, and quality bar. No real client data.
> All real client engagements remain under NDA.
> © Lucian Lungu — The Foundation Sprint.
