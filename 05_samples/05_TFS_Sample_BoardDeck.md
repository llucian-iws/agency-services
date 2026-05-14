# BOARD-READY PRESENTATION

### *Architectural Foundation Review*

**Client:** Marlowe & Park *(fictional sample)*
**Engagement:** The Foundation Sprint — Sprint 2
**Presented to:** Board of Directors
**Author:** Lucian Lungu — Consultant
**Document version:** v1.0

---

> ⚠️ **SAMPLE ARTEFACT — Fictional client.**
> Built to demonstrate structure, depth, and quality bar. No real client data.
> Final delivery is a slide deck (PDF / Keynote / Pitch). This document specifies what each slide says and what the presenter says alongside it.
> © Lucian Lungu — The Foundation Sprint.

---

## Deck Overview

| Slide | Title | One-line takeaway |
|---|---|---|
| 1 | Title | Architectural Foundation Review — pre-Series B |
| 2 | One-page summary | Three things the Board needs to know |
| 3 | Current state | Healthy product, mid-stage foundation, time-bound work to close |
| 4 | Top three risks | Quantified, with owners and deadlines |
| 5 | Proposed foundation | Evolutionary, not revolutionary |
| 6 | Vendor decisions | Three decisions on the table, with recommendations |
| 7 | 12-month roadmap | Quarter-by-quarter, Series B-aligned |
| 8 | Governance scaffolding | The discipline that survives DD |
| 9 | Investment required | What it costs, what it saves |
| 10 | Series B readiness | How this work shows up in the round |
| 11 | Decision asked of the Board | The explicit ask |
| 12 | Appendix | Reference to underlying artefacts |

**Total: 12 slides. Presentation time: 25–30 minutes. Q&A: 30 minutes.**

---

## Slide 1 — Title

**On the slide:**

> **Architectural Foundation Review**
> Marlowe & Park · Pre–Series B
> Prepared by Lucian Lungu — The Foundation Sprint
> [date]

**Speaker notes:**

*"Good morning. Over the past four weeks, we've worked through a structured review of Marlowe & Park's technical foundation, focused specifically on whether it's ready to support the Series B raise nine months from now and the regulatory expansion landing in H2. I'll walk you through what we found, what we recommend, and what we're asking the Board to approve. The full underlying documents are in the appendix — this is the executive summary."*

---

## Slide 2 — One-Page Summary

**On the slide:**

> **Three things the Board needs to know.**
>
> 1. The platform is **functionally healthy.** Customer-validated, sound engineering, no rewrite required.
> 2. The **foundation around the platform** — observability spend, on-call discipline, SOC 2 readiness — is **not yet Series B-defensible.** Recoverable in 9 months *if started now*.
> 3. There's approximately **£40,000/year of recoverable observability spend**, plus a clear path to make the foundation fully DD-ready, all without touching the product.

**Speaker notes:**

*"Three things. First — the product itself is in good shape. The architecture decisions the team made were correct for the stage. Second — what surrounds the product, the operational and governance scaffolding, is mid-stage. It will be flagged in any institutional due-diligence process unless we close specific gaps. Third — the good news. There is real, recoverable spend on the table, and the gap-closure work is achievable inside the nine-month Series B window. But it has to start now."*

---

## Slide 3 — Current State

**On the slide:**

> **Where we are.**
>
> - **22 engineers · 3 squads · ~£2.4M ARR · ~30 institutional customers**
> - Modern stack: Next.js / FastAPI / PostgreSQL / AWS eu-west-1
> - Architecture is **monolithic-with-targeted-decoupling** — correct choice for current scale
> - Observability: New Relic + Sentry *(overspend, overlap, slated for consolidation)*
> - SOC 2: not initiated
> - Formal on-call: not in place
> - Recent operating posture: **mid-stage maturity for a Series A fintech**

**Speaker notes:**

*"Quick orientation. Twenty-two engineers, three squads, around two and a half million ARR. The product stack is modern and sound. The architecture is appropriately monolithic — the team has correctly resisted premature decomposition. Where we have gaps is in the layers around the product: observability cost, SOC 2 readiness, and formal operational discipline. These are mid-stage gaps. They are completely normal for a company at this stage. They are not normal for a company entering Series B due diligence."*

---

## Slide 4 — Top Three Risks

**On the slide:**

> **The three risks that matter most.**
>
> | Risk | Likelihood | Impact | Deadline | Owner |
> |---|:---:|:---:|---|---|
> | DD surfaces material foundation gaps; round delayed or repriced | **High** | **High** | 9 months | CEO |
> | Production incident with no formal on-call coverage | Medium | High | Now (ongoing) | Head of Eng |
> | New Relic auto-renewal locks £80k/yr commit for another 24 months | Medium | Medium | 90 days | CTO |
>
> All three are **closable** inside the Sprint 2 + Q1 window.

**Speaker notes:**

*"Three risks. The biggest is that we enter Series B due diligence with foundation gaps that the investor or their tech advisor will surface. The likely outcome is not a deal breaker — it's a delayed close or a haircut on terms. Both are material. The second is operational — at 3am, an incident happens, and the on-call answer right now is essentially 'the engineering manager picks it up.' That is not a defensible institutional answer. The third is a vendor trap that closes in ninety days unless we act. All three of these are closable on the timeline we have, if we start now."*

---

## Slide 5 — Proposed Architectural Foundation

**On the slide:**

> *(In the final deck, this is a single architecture diagram. Described textually here.)*
>
> **The architecture remains. The foundation around it grows.**
>
> - Core platform stack: **unchanged**
> - Document ingestion: **decoupled** to queue + worker fleet
> - PostgreSQL: **scaling-path committed** (decision in Q2)
> - Observability: **consolidated** to single vendor
> - Operations: **on-call + incident management formalised**
> - Compliance: **SOC 2 Type II observation period starts Q1**
>
> **No platform rewrite. No team disruption. Evolutionary changes only.**

**Speaker notes:**

*"This is the key message of the deck. We are not asking the Board to fund a rewrite. The core architecture stays exactly where it is. What changes is targeted: one specific service is decoupled, the PostgreSQL scaling path is decided, and observability is consolidated. Everything else is operational and compliance discipline. The team's velocity is not disrupted; in fact, it improves because they stop spending time on tooling friction and unstructured incident handling."*

---

## Slide 6 — Vendor Decisions

**On the slide:**

> **Three vendor decisions on the table.**
>
> | Decision | Current | Recommended | Annual Impact |
> |---|---|---|---|
> | Observability platform | New Relic + Sentry (~£80k) | **Datadog** (~£42k) | **Save ~£38k/yr** |
> | Identity provider | Auth0 (~£24k, scaling to £55k) | Evaluate Clerk / WorkOS in Q2 | Mitigate £30k/yr trajectory |
> | SOC 2 readiness | None | Vanta / Drata / Secureframe (~£15k setup) | Required for Series B |
>
> **Two recover spend. One enables the round.**

**Speaker notes:**

*"Three vendor decisions. Observability is the headline — Datadog as the consolidation pick, with a hard recommendation to negotiate the contract before New Relic's renewal lands in ninety days. Auth0 is a forward-looking call — we don't replace it now; we evaluate alternatives in Q2 before the cost trajectory becomes a margin discussion in DD. SOC 2 is the new commitment — modest cost, non-negotiable for Series B. The detailed vendor evaluation is in the appendix."*

---

## Slide 7 — 12-Month Roadmap

**On the slide:**

> *(In the final deck, this is a visual quarterly Gantt. Compressed table form here.)*
>
> | Quarter | Theme | Headline |
> |---|---|---|
> | **Q1** | Foundation closure | Observability migration · On-call rota · SOC 2 partner |
> | **Q2** | Architecture preparation | Document-ingestion decoupling · Auth0 decision · DR rehearsal |
> | **Q3** | Series B execution | Data room ready · Engineering at DD-readable cadence |
> | **Q4** | Post-raise expansion | Multi-region · SOC 2 Type II audit window opens |
>
> **The roadmap is built backwards from Series B close.**

**Speaker notes:**

*"This is how the next twelve months sequence. Q1 is the unglamorous quarter; it's also the one that unlocks every other quarter. Q2 is when the real architectural work lands — document-ingestion decoupling and the PostgreSQL decision. Q3 is the raise; engineering goes quiet by design. Q4 uses the capital to fund multi-region and scaling for the regulatory volume surge. Every milestone in this roadmap was chosen because it unblocks the next; nothing is here because it's interesting."*

---

## Slide 8 — Governance Scaffolding

**On the slide:**

> **The discipline that survives due diligence.**
>
> | Area | Status today | After Q1 |
> |---|---|---|
> | Formal on-call rota | ❌ Absent | ✅ Operational |
> | Incident management + postmortems | ⚠️ Ad-hoc | ✅ Process + tracking |
> | KPI / OKR / SLA / SLO | ⚠️ Partial | ✅ Baseline live |
> | IAM least-privilege | ❌ Over-scoped | ✅ Tightened |
> | Quarterly access review | ❌ Absent | ✅ Process active |
> | SOC 2 readiness | ❌ Not started | ✅ Observation underway |
> | DR rehearsal | ❌ >12 months untested | ✅ Rehearsal scheduled Q2 |
>
> **None of this is expensive. All of it shows up in DD.**

**Speaker notes:**

*"This is the slide that tells the Board what 'mid-stage maturity' actually means in concrete terms. Each row is a checklist item a financial-grade due-diligence process will inspect. Each row, in its current state, will be raised as a concern. After Q1, each row becomes a non-issue. The investment required to move from the left column to the right column is modest — it's leadership tempo and process discipline, not budget."*

---

## Slide 9 — Investment Required

**On the slide:**

> **What this costs. What it saves.**
>
> **Year-1 new spend (incremental):**
> - Datadog: £42k *(replacing £80k — net saving £38k)*
> - PagerDuty: £6k
> - SOC 2 platform: £15k
> - SOC 2 Type II audit (Q4): ~£25k
> - Senior platform/SRE hire: £140k *(compensation)*
> - **Total incremental:** ~£148k
>
> **Year-1 savings:**
> - Observability consolidation: **£38k**
> - Auth0 cost containment *(if Q2 alternative adopted)*: £20k potential
>
> **Net Year-1 cost:** ~£90–£110k
>
> **Value enabled:** Series B readiness · Customer DORA-pass-down readiness · Operational resilience that survives an incident on the wrong night

**Speaker notes:**

*"The numbers. Year-one new spend totals about a hundred and fifty thousand, of which roughly half is the senior platform hire. Set against that, we recover thirty-eight thousand in observability spend immediately, and depending on the Auth0 decision in Q2, another twenty thousand within the year. Net out-of-pocket is somewhere between ninety and a hundred and ten thousand. The value enabled is qualitatively different — it's the difference between entering Series B with a mature file and a defensible operational posture, versus entering it with the gaps we have today."*

---

## Slide 10 — Series B Readiness Implication

**On the slide:**

> **How this work shows up in the round.**
>
> **Without this work:**
> - DD takes longer (2–4 extra weeks)
> - Material gaps raised in technical DD (likely 5–8 items)
> - Possible valuation friction or covenant additions
> - Acquirer-led DD (if it pre-empts) materially exposed
>
> **With this work:**
> - DD timeline compressed
> - Technical narrative: *"investor-ready foundation, mid-stage maturity, on a deliberate trajectory"*
> - Tech-due-diligence report comes back **clean or near-clean**
> - Acquirer optionality preserved (both strategic paths defensible)

**Speaker notes:**

*"What does the work earn us in the actual round? Three things. One — DD goes faster. The tech-DD report comes back materially cleaner. Two — the narrative we go in with shifts from 'Series A fintech with normal gaps' to 'mature foundation, deliberate trajectory.' That changes who's at the table and how the room feels about the deal. Three — and this is the one that matters most for the strategic optionality conversation — if either of the acquirer conversations heats up before the round, we're ready for that DD too. We don't have to choose between the two paths today; the work prepares for both."*

---

## Slide 11 — Decision Asked of the Board

**On the slide:**

> **The ask.**
>
> The Board is asked to approve:
>
> 1. **Vendor commitments** — Datadog (Year 1 ~£42k), SOC 2 platform (~£15k), PagerDuty (~£6k)
> 2. **Headcount** — One senior platform/SRE hire in Q1
> 3. **Roadmap commitment** — Q1–Q2 foundation-closure programme as scoped
> 4. **Authority to engage** — SOC 2 Type II audit partner for Q4 audit window
>
> **No new platform technology commitments. No team-structure changes. No customer-facing changes.**

**Speaker notes:**

*"Specifically, four things. The vendor commitments — Datadog, the SOC 2 platform, and PagerDuty. The hire — one senior platform engineer in Q1. The roadmap commitment for the first two quarters as scoped. And authority to engage a SOC 2 Type II audit partner for the Q4 audit window. To be clear about what we are not asking — no new platform technology commitments, no team-structure reorganisation, no changes to anything customer-facing. This is foundation work, deliberately scoped."*

---

## Slide 12 — Appendix

**On the slide:**

> **Underlying artefacts.**
>
> 1. **Diagnostic Report v1.0** — full Sprint 1 diagnostic, risk map, decision-priority list
> 2. **Vendor Shortlist v1.0** — detailed observability evaluation with weighted matrix
> 3. **Living Systems Map v1.0** — service catalogue, data flow, ownership, risk surface
> 4. **12-Month Roadmap v1.0** — quarter-by-quarter milestones, critical dependencies, reporting cadence
> 5. **Decision Frameworks** — Auth0 evaluation criteria; PostgreSQL scaling decision; multi-region option analysis
>
> *All artefacts are confidential and available to Board members on request.*

**Speaker notes:**

*"Everything I've shown you is the executive summary of substantially deeper underlying documents. The Diagnostic Report runs about thirty pages. The vendor evaluation has a full weighted matrix. The systems map documents service-level ownership and risk. All of these are in the data room and available on request. Happy to take questions."*

---

## Q&A — Anticipated Questions & Suggested Responses

These are the questions the Board is likely to ask, with suggested responses for the CEO / CTO.

### Q: "Why don't we just renegotiate New Relic instead of switching?"

**A:** *"We considered that. Even at a 40% discount — the upper end of what New Relic typically offers — the functional overlap with Sentry remains, and the consolidation goal is not met. The cost recovery would be roughly half what consolidation delivers, and the operational pain of two tools persists. Switch is the right call."*

### Q: "Is the senior platform hire really necessary?"

**A:** *"It enables three things at once: the DR rehearsal lands at quality, the observability migration runs smoothly without burning out the existing team, and the Q2 architectural decoupling has senior bandwidth dedicated to it. Without the hire, we delay one of those three or compromise on quality. The hire effectively buys back six engineer-months of capacity from the existing squads."*

### Q: "Can SOC 2 wait until after Series B?"

**A:** *"No. SOC 2 Type II requires a six-to-twelve-month observation period before audit. If we start in Q1, the audit window opens in Q4. If we wait until after Series B closes — call it Q4 — the audit window doesn't open until Q4 of next year, twelve months into the post-raise period. Several Series B investors will read 'SOC 2 not in progress' as a maturity signal in DD. Start now."*

### Q: "What's the risk that we deliver this roadmap and Series B still doesn't close?"

**A:** *"Foundation closure does not guarantee a Series B close — market conditions, growth metrics, and competitive dynamics dominate that decision. What this work guarantees is that the technical and operational story does not become the friction point. We move the round's success criteria entirely into the commercial column, which is where the executive team and the Board can exert the most leverage."*

### Q: "What's the consequence if we delay this by one quarter?"

**A:** *"Two compounding consequences. First, SOC 2 Type II observation period starts a quarter later, which pushes the audit window past Series B close. Second, the New Relic renewal locks for another twenty-four months, which means the £38k/year cost recovery is deferred for two years. Combined: roughly a hundred thousand pounds of opportunity cost and one material DD red flag we have to negotiate around. A quarter of delay is not free."*

---

## Document Control

| Field | Value |
|---|---|
| Document | Board-Ready Presentation — Architectural Foundation Review |
| Engagement | The Foundation Sprint — Sprint 2 |
| Version | v1.0 |
| Author | Lucian Lungu |
| Distribution | Board of Directors · Executive team · Consultant |
| Classification | Confidential — Board materials |
| Related artefacts | Diagnostic Report v1.0; Vendor Shortlist v1.0; Living Systems Map v1.0; 12-Month Roadmap v1.0 |

---

> ⚠️ **SAMPLE ARTEFACT — Fictional client "Marlowe & Park."**
> Built to demonstrate structure, depth, and quality bar. No real client data.
> All real client engagements remain under NDA.
> © Lucian Lungu — The Foundation Sprint.
