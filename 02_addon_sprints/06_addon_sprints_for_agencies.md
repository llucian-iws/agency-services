# Agency Partner Catalogue & Operating Manual

> Agency-specific sprints, the commercial machinery for delivering the full sprint catalogue through agency partners, bundles, and the Specialty Mini-Engagements appendix.

---

## How to read this file alongside the sprint catalogue

The main sprint catalogue — **direct-or-agency offerings that work the same way whether sold direct or through an agency** — lives in [`../sprints/`](../sprints/):

| # | Sprint | Length | Price |
|---|---|---|---|
| 01 | [Foundation Sprint](../sprints/01_foundation_sprint_specs.md) | 4 weeks | €17,000 |
| 02 | [Tech Audit & Heritage Review](../sprints/02_tech_audit_heritage.md) | 4 weeks | €17,000 |
| 03 | [Engineering Health Check](../sprints/03_engineering_health_check.md) | 4 weeks | €17,000 |
| 04 | [Performance & Goals Framework](../sprints/04_performance_goals_framework.md) | 4 weeks | €17,000 |
| 05 | [AI Integration Strategy](../sprints/05_ai_integration_strategy.md) | 4 weeks | €17,000 |
| 06 | [Compliance & DD Readiness](../sprints/06_compliance_dd_readiness.md) | 4 weeks | €17,000 |
| 07 | [GDPR Technical Compliance](../sprints/07_gdpr_technical_compliance.md) | 4 weeks | €17,000 |
| 08 | [Acquisition Tech Due Diligence](../sprints/08_acquisition_tech_dd.md) | 6 weeks | €25,500 |
| 09 | [Senior Engineering Hire](../sprints/09_senior_engineering_hire.md) | 2 weeks | €8,500 |

**This file covers what's specific to the agency channel:**

1. **Three commercial models** (Direct Referral / Pass-Through / White-Label) — apply to *every* sprint in the catalogue, including those in `../sprints/`
2. **Agency-only sprints** that don't translate to direct sale: Mid-Build Validation, End-of-Build Attestation, Pitch Support
3. **Tech Strategist on Retainer** — continuing engagement after a sprint
4. **Bundles** (Build Companion, Compliance & Trust Stack, Scale-Up Stack, Quartet, Agency Partner Annual)
5. **Agency-to-client framings** — language the agency can use when introducing a sprint
6. **Operational notes** — capacity, lead time, IP, branding rules
7. **Specialty Mini-Engagements (Appendix A)** — sub-sprint, named, fixed-price units

The white-label premium (+30%) applies to *every* sprint when sold through the white-label channel — those prices are noted in each sprint spec.

---

## Why this exists

Agencies face a recurring tension. Their **commercial frontline** — pitching, scoping, and selling — sometimes requires senior architectural credibility the in-house team cannot supply. Their **delivery operation** — building for clients — occasionally hits foundation-grade decisions that exceed the seniority of the engineers shipping them. Their **client retention** — keeping the relationship past the project — improves materially when the agency can offer continuing strategic value beyond pure build.

Hiring a senior architect full-time solves the seniority problem but **breaks the agency's margin structure**. The mid-market agency economy works because the cost stack is mostly mid-level. A senior CTO-grade hire blows it.

**Add-on sprints solve this with a different shape.** The agency keeps their economic model intact. They bring in senior strategic capability **only when a specific client moment justifies it** — a pitch, a checkpoint, an audit, an acquisition. The cost is project-borne, not headcount-borne. The agency's positioning improves; the agency's P&L is not disturbed.

---

## How agencies engage — three commercial models

How the agency packages and prices any sprint (from `../sprints/` or from this file) to their clients is a strategic choice. Three patterns work:

### Model 1 — Direct Referral

- **The client pays the Consultant directly.**
- The agency makes the introduction and shapes the brief.
- The agency receives a **10% referral fee** on closed engagements (paid on receipt of client invoice).
- Deliverables carry the Consultant's brand; the agency is publicly credited as referring partner.
- **Best for:** agencies who want senior strategic credibility in their network without operational responsibility.

### Model 2 — Pass-Through Engagement

- **The agency invoices the client at the agency's chosen rate.**
- The Consultant invoices the agency at the standard sprint rate.
- The agency captures the margin between the two.
- Deliverables are **co-branded** — Agency × Consultant, with the agency as lead.
- The Consultant is positioned as the agency's *"named senior strategic partner."*
- **Best for:** agencies who want the deliverable to feel like an extension of their own service.

### Model 3 — White-Label

- **The agency owns the deliverable end-to-end.**
- The Consultant works in the agency's name; no public credit, no case-study rights, no introduction visibility.
- A **30% premium** applies on the standard sprint rate, paid by the agency.
- The agency is fully accountable to the client; the Consultant is operationally and reputationally invisible.
- **Best for:** agencies whose competitive positioning depends on appearing fully senior in-house.
- **Capped:** maximum 2 white-label engagements per year per agency to protect brand integrity.

| | Direct Referral | Pass-Through | White-Label |
|---|:---:|:---:|:---:|
| Who invoices the client | Consultant | Agency | Agency |
| Who pays the Consultant | Client | Agency | Agency |
| Sprint rate to agency/client | Standard | Standard | **+30% premium** |
| Deliverable branding | Consultant's | Co-branded | Agency's only |
| Agency margin | 10% referral fee | Agency's discretion | Agency's discretion (premium absorbed) |
| Public credit to Consultant | ✅ | ✅ | ❌ |
| Case-study rights | ✅ | Joint | ❌ |
| Capacity cap | Standard 2 clients/month | Standard 2 clients/month | Max 2 engagements / agency / year |

A single agency may use **different models for different client engagements** — the choice is per-engagement, not per-relationship.

---

## Agency-Only Sprints

These three sprints only make sense in agency context — they're tied to the agency's build / pitch moments and don't translate to direct sale.

### A · Mid-Build Validation Sprint

> **A two-week checkpoint review on an in-flight build, before too much is committed to the wrong path.**

**Trigger:** Agency is 30–60% into a build and wants senior eyes on whether what's being shipped will hold up — to the client's needs, to scale, to scrutiny.

**Length:** 1 sprint (2 weeks)
**Standard price:** €8,500 (Pass-Through / Direct) · €11,050 (White-Label)

**What's delivered:**
- Architecture-fit review: is what's being built aligned with the foundation it needs to support?
- Code-level structural review (not deep audit; structural)
- Vendor / tooling sanity check
- Operational-readiness review
- Top 5 risks flagged with owners and proposed mitigations
- One-page sign-off note: green / yellow / red with reasoning

**Best fit:** Builds at the 50%-done mark, agencies that want to catch the boomerang before it hits.

---

### B · End-of-Build Attestation Sprint

> **A signed-off attestation document the agency presents to their client at handover.**

**Trigger:** Agency is closing a build and wants senior independent attestation that what's being delivered meets industry-standard foundational practices — for the agency's reputation, for the client's confidence, and for any future DD.

**Length:** 1 sprint (2 weeks)
**Standard price:** €8,500 (Pass-Through / Direct) · €11,050 (White-Label)

**What's delivered:**
- Independent structural review of the delivered system
- Validation that foundational practices (architecture, observability, security, governance) meet stage-appropriate standards
- Issue list with severity and remediation recommendations
- **Signed Attestation Document** — formal, dated, signed by the Consultant in personal name — that the agency hands to the client

**Best fit:** End-of-engagement closure where the agency wants the deliverable to be *demonstrably reviewed* rather than just delivered.

**Note on the Attestation:** the Attestation Document is the Consultant's professional opinion; it does not constitute a regulatory audit, a security certification, or a SOC report. The Attestation's value is reputational and procurement-grade, not regulatory.

---

### C · Pitch Support Sprint

> **Two weeks of senior strategic firepower during a pitch the agency cannot afford to lose.**

**Trigger:** Agency is pitching for a build that requires senior architectural credibility *in the room* — typically a regulated-industry build, a Series B+ client, or a competitive pitch against larger firms.

**Length:** 1 sprint (2 weeks)
**Standard price:** €8,500 (Pass-Through / Direct) · €11,050 (White-Label)

**What's delivered:**
- Pre-pitch strategic review of the agency's proposal
- Architecture and approach narrative — what the agency will build and why
- The Consultant **named in the pitch** as the agency's senior strategic partner
- The Consultant **attends one pitch meeting** (in person if local, video otherwise)
- Post-pitch debrief and adjustment recommendations for any follow-up

**Best fit:** £150k+ pitches where the agency's chance improves materially with senior credibility in the room.

**Conversion mechanic:** if the agency wins the pitch and the engagement converts to a [Foundation Sprint](../sprints/01_foundation_sprint_specs.md) within 60 days, the Pitch Support Sprint fee is credited against the Foundation Sprint engagement. Agency captures both.

---

## Tech Strategist on Retainer *(continuing engagement, not a sprint)*

> **Ongoing senior strategic partnership for the agency's most important clients, after a Foundation Sprint or similar entry engagement.**

**Trigger:** A Foundation Sprint or comparable engagement has closed. The agency and the client both want continuing senior strategic presence — not full-time, not fractional-CTO-heavy, but available in the room when it matters.

**Length:** Minimum 3 months; rolling thereafter
**Standard price:** €5,000–€7,500 / month (depending on engagement intensity)

**What's delivered:**
- 1 × monthly strategy session (90 minutes, virtual)
- Asynchronous strategic advisory via dedicated Slack/email (~5 hours/month)
- Quarterly board-cadence summary the agency can co-present
- Two ad-hoc deep-dives per quarter (each ~½ day) — for unblockable decisions
- Direct access to the Consultant for the client's CEO / CTO

**Best fit:** Clients who have signed off The Foundation Sprint and want to keep senior thinking present in their leadership cadence.

**Conversion mechanic:** if a Foundation Sprint client converts to retainer within 90 days of Sprint 2 close, the **first month is at half-rate** as a closure incentive. Agency captures their margin on the retainer.

---

## Bundle Structures

Sprints can be bought à la carte or bundled. Bundles offer a modest commercial discount and operational benefits.

### Trio Bundle — *"The Build Companion"*

- **[Foundation Sprint](../sprints/01_foundation_sprint_specs.md) + Mid-Build Validation Sprint + End-of-Build Attestation Sprint**
- **Standard price:** €34,000 → bundled €30,500 *(saves €3,500)*
- **Delivery window:** typically spread across the agency's full client engagement (3–9 months)
- **Best fit:** Agencies offering full-lifecycle senior cover on serious builds

### Trio Bundle — *"The Compliance & Trust Stack"*

- **[Compliance & DD Readiness](../sprints/06_compliance_dd_readiness.md) + [GDPR Technical Compliance](../sprints/07_gdpr_technical_compliance.md) + End-of-Build Attestation Sprint**
- **Standard price:** €42,500 → bundled €37,500 *(saves €5,000)*
- **Delivery window:** typically 4–6 months across the agency's client engagement
- **Best fit:** Regulated-industry clients (fintech, healthtech, marketplace, edtech) where multiple compliance regimes converge — SOC 2 / DORA on one axis, GDPR on the other — and where an independent attestation closes the trust loop with the customer base

### Trio Bundle — *"The Scale-Up Stack"*

- **[Engineering Health Check](../sprints/03_engineering_health_check.md) + [Performance & Goals Framework](../sprints/04_performance_goals_framework.md) + [Senior Engineering Hire](../sprints/09_senior_engineering_hire.md)**
- **Standard price:** €42,500 → bundled €37,500 *(saves €5,000)*
- **Delivery window:** typically 4–6 months across the client's scaling moment
- **Narrative:** audit current operating posture → install the operating system that survives scale → hire the leader who maintains it
- **Best fit:** Companies between 30–80 engineers facing the next stage of growth — Series B raise, regulatory volume surge, customer concentration moment, or the transition from founder-as-CTO to a professional engineering organisation. Distinct from the Compliance & Trust Stack: this bundle addresses *operational and human* scaling; the Compliance & Trust Stack addresses *regulatory* scaling. Buyers facing both can take the Quartet Bundle.

### Quartet Bundle — *"The Strategic Year"*

- **Any 4 sprint products** (from the [`../sprints/`](../sprints/) catalogue and/or the agency-only sprints above), drawn down across a 12-month window
- **Standard price:** €34,000–€67,000 (depending on mix) → bundled at **15% off the à-la-carte total**
- **Delivery window:** 12 months from first sprint commencement
- **Best fit:** Agencies with multiple concurrent clients who can draw on different sprint types across the year

### Agency Partner Annual — *"The Strategic Backbone"*

- **6 sprints + 4 pitch-support sessions + 12 monthly strategy calls** across the year
- **Standard price:** **€70,000 / year**, billed quarterly (€17,500 per quarter)
- **What it locks in:** the Consultant reserves capacity for the agency at a known cost, with priority scheduling
- **Best fit:** Mid-to-large agencies running 4+ qualifying client engagements per year
- **Capped:** **maximum 2 Agency Partner Annual contracts active concurrently** to preserve quality
- **Pricing rationale:** roughly €77,000 of à-la-carte value (6 sprints at the per-sprint rate + pitch sessions + strategy calls), bundled at €70,000 — a modest ~9% discount that reflects the value of reserved capacity, priority scheduling, and known-cost predictability for the agency's annual planning. The premium positioning is deliberate: this is a year-long senior strategic partnership, not a discount bundle.

---

## The Four Guarantees — carried across every sprint

Every sprint in the catalogue (`../sprints/` or this file), regardless of commercial model or bundle, carries the same four binding guarantees as the core Foundation Sprint:

> **1. Sprint 1 Escape Hatch.** If after the first sprint (Diagnostic or initial sprint of a multi-sprint engagement) the work isn't justifying continuation, the client/agency pays only for the first sprint and the engagement ends.

> **2. Board / Client-Ready Quality Guarantee.** Every deliverable is structured to survive substantive scrutiny — by the client's board, by their auditor, by their acquirer. If a deliverable is rejected on on-point grounds within 30 days, it's reworked at no charge.

> **3. Two-Client Cap.** The Consultant maintains a hard cap of **two concurrent engagements at any time**, across all sprint types. Capacity is real; the cap is published.

> **4. Skin-in-the-Game Pledge.** Every recommendation is one the Consultant would execute personally if the agency or its client were the Consultant's own. If the Consultant wouldn't do it, the Consultant won't propose it.

---

## How to position with the agency's client

The agency partner can use any of these framings when introducing the sprints to their client. Each framing matches a different client emotional state. Sprint links point to the relevant spec.

| Client emotional state | Framing the agency uses | Sprint |
|---|---|---|
| "I'm about to commit serious capital and I'm not sure it'll hold up." | *"Before we build, we're bringing in our senior strategic partner for a four-week foundation review. It de-risks the build before we write a line of code."* | [Foundation Sprint](../sprints/01_foundation_sprint_specs.md) |
| "I'm mid-build and something feels off." | *"We're running a senior architectural checkpoint at the midpoint of this build. If anything's off, we catch it now — not at delivery."* | Mid-Build Validation (above) |
| "I'm about to hand this build to my internal team." | *"We're closing the engagement with a senior independent attestation document — so you and your stakeholders have written assurance from a non-vendor that what we delivered meets industry-standard practices."* | End-of-Build Attestation (above) |
| "I'm being acquired / acquiring." | *"We're bringing in our senior tech-DD partner for the deal process. He's lived through three acquisitions including the Bitstamp–Robinhood transaction. Your buyer's tech team will recognise the work."* | [Acquisition Tech DD](../sprints/08_acquisition_tech_dd.md) |
| "I need AI but I don't know how." | *"We're scoping the AI integration with our specialist partner — co-author of the WARRANT Standard, frontier-grade work. It's six weeks ahead of where most agency AI work lands."* | [AI Integration Strategy](../sprints/05_ai_integration_strategy.md) |
| "My GDPR posture won't survive an enterprise DPA review." | *"We're running a four-week GDPR technical compliance sprint — data flow mapping, ROPA, DPIA process, vendor DPAs, breach-response runbook. The work is led by the architect who ran the GDPR RASCI implementation at imobiliare.ro across a two-million-user platform."* | [GDPR Technical Compliance](../sprints/07_gdpr_technical_compliance.md) |
| "I'm about to hire a senior engineer / Head of Eng / CTO and I can't interview at that level." | *"We're running a two-week Senior Engineering Hire Sprint — role definition, scorecard, market scan, interview architecture. Our partner scaled imobiliare.ro engineering from 35 to 300 and ran senior-bench hiring through three M&A processes."* | [Senior Engineering Hire](../sprints/09_senior_engineering_hire.md) |
| "My engineering team is fine but I want an honest read on whether they're operating where they should be." | *"We're running a four-week Engineering Health Check — independent audit across architecture, delivery, observability, security, on-call, governance. Practice-maturity scorecard against industry good practice, risk register, prioritised roadmap."* | [Engineering Health Check](../sprints/03_engineering_health_check.md) |
| "We're past the point where ad-hoc goals work, but every OKR attempt has fizzled." | *"We're running a four-week Performance & Goals Framework Sprint — OKRs cascaded with your exec team and squad leads, SLOs defined for your critical services, performance-management cycle installed."* | [Performance & Goals Framework](../sprints/04_performance_goals_framework.md) |
| "We took on this client and their stack is opaque." | *"We're running a four-week Tech Audit & Heritage Review — full estate inventory, technical-debt assessment, risk-prioritised remediation list."* | [Tech Audit & Heritage](../sprints/02_tech_audit_heritage.md) |
| "We're approaching SOC 2 / DORA / FCA OR and need gap-closure." | *"We're running a four-week Compliance & DD Readiness Sprint — gap analysis against the relevant framework, remediation roadmap, vendor selection for SOC 2 readiness platforms, evidence pack for the audit."* | [Compliance & DD Readiness](../sprints/06_compliance_dd_readiness.md) |

---

## Operational Notes

### Capacity discipline

- The Consultant maintains a global cap of **2 concurrent engagements** across all sprint products.
- Agencies booking sprints reserve capacity on a **first-confirmed-first-served basis** — no holds without a signed engagement letter.
- For Agency Partner Annual contracts, the Consultant reserves priority capacity (two engagement slots per quarter guaranteed).
- White-Label engagements count against capacity at **1.0 weight**; the premium does not buy additional capacity, only invisibility.

### Lead time

- **Standard sprint engagement:** 2–4 weeks from signed engagement letter to Sprint 1 kickoff.
- **Pitch Support Sprint:** can be expedited to 5 business days from signature, given pitch timelines.
- **Acquisition Tech DD Sprint:** can be expedited to 7 business days from signature, given deal-tempo realities.

### IP and confidentiality

- All deliverables produced for a specific engagement: **owned by the paying party** (the agency or the client per the commercial model).
- The Consultant retains background IP, methodologies, and templates.
- Mutual NDAs required for every engagement.
- For Pass-Through and White-Label engagements, the agency carries the client-facing confidentiality obligations and is the contracting counterparty to the client.

### Branding rules per model

- **Direct Referral:** Consultant's brand on all deliverables; agency credited as "introducing partner."
- **Pass-Through:** Agency × Consultant co-branding on cover and footer; substantive content reads as Consultant's voice.
- **White-Label:** Agency's brand only. The Consultant is not mentioned in any deliverable, footer, metadata, or signature.

### Quality consistency across models

The work is the same work regardless of which commercial model the agency picks. The premium on White-Label compensates for **loss of brand-equity and case-study capture**, not for reduced quality.

---

## Appendix A — Specialty Mini-Engagements

> Sub-sprint, named, fixed-price units for specific bounded deliverables. Designed for clients and agencies who have a single concrete need rather than a programme — and as the entry tier into the corresponding full sprint when the need turns out to be larger than they first articulated.

### Operating rules — different from sprints

- **Length:** typically 4–10 working days
- **Capacity weight:** counts against the global two-client concurrency cap; high-density mini-engagements may absorb a sprint slot for the week they run
- **Booking:** 2-week lead time standard; expedited bookings (3 business days) carry **+25% rush premium**
- **Payment:** 100% on signature, given the short engagement window
- **Escape hatch:** if the initial scoping call (typically day 1) reveals the need is actually sprint-shaped rather than mini-engagement-shaped, the mini is cancelled and the buyer is routed to the appropriate sprint — **no fee owed for the mini**
- **Carries the four guarantees** as adapted: Board-Ready Quality (rework on substantive rejection within 30 days); Two-Client Cap; Skin-in-the-Game Pledge; Escape Hatch as above

### The Catalogue

| # | Mini-Engagement | Scope | Effort | Standard (Pass-Through / Direct) | White-Label |
|---|---|---|---|---|---|
| A1 | **DPIA (standard)** | One DPIA on a well-bounded processing activity, single-system, with existing data-flow documentation | 5 days | **€5,500** | €7,150 |
| A2 | **DPIA (complex)** | One DPIA on cross-system, multi-vendor, special-category, or novel ML/AI processing — including supervisory-authority consultation prep | 8–10 days | **€7,500–€8,500** | €9,750–€11,050 |
| A3 | **DPIA Bundle (×3)** | Three DPIAs across distinct processing activities, sequenced and cross-referenced | 12–15 days | **€14,000** *(saves €2,500)* | €18,200 |
| A4 | **ROPA Build** | Article 30-compliant Record of Processing Activities for a single business unit or product line, structured for ongoing maintenance | 5 days | **€5,500** | €7,150 |
| A5 | **Vendor DPA Review** | Sub-processor inventory + DPA gap-list + Standard Contractual Clauses status + transfer-impact assessment scoping | 4 days | **€3,500** | €4,550 |
| A6 | **Breach Response Runbook** | 72-hour notification clock, decision tree, supervisory-authority drafting templates, internal communication plan, one tabletop exercise | 4 days | **€4,500** | €5,850 |
| A7 | **Postmortem Facilitation** | Independent facilitator for a high-stakes incident postmortem; structured write-up; remediation register with owners | 2 days | **€2,500** | €3,250 |
| A8 | **Single Senior Interview Round** | One senior-round technical interview (panel participation + structured write-up + calibration debrief), for ad-hoc need outside a [Senior Engineering Hire Sprint](../sprints/09_senior_engineering_hire.md) engagement | 0.5 days | **€1,500** | €1,950 |
| A9 | **Vendor Selection (single decision)** | One vendor decision (observability / IAM / CDP / search / data warehouse / similar) — weighted matrix, TCO math, recommendation memo | 3 days | **€3,500** | €4,550 |
| A10 | **Customer Compliance Questionnaire Response** | One enterprise security / DPA / vendor-risk questionnaire drafted, reviewed, returned with the supporting evidence pack | 2 days | **€2,500** | €3,250 |
| A11 | **On-Call Health Check** | Audit on-call rota, paging discipline, incident-response posture, runbook coverage; prioritised remediation list | 3 days | **€3,500** | €4,550 |
| A12 | **LLM Vendor / Routing Decision** | One decision: OpenAI vs Anthropic vs open-source vs gateway routing — cost / latency analysis, recommendation, eval-gate plan; informed by WARRANT-Standard authorisation principles where agent behaviour is in scope | 3 days | **€4,000** | €5,200 |
| A13 | **Data-Room Tech Section Audit** | Review of the tech section of a data room before opening to buyers — gap list, narrative coherence, risk pre-flagging | 3 days | **€4,500** | €5,850 |
| A14 | **ADR Facilitation** | One Architectural Decision Record-shaped engagement — option framing, weighted trade-off, design-review session, signed ADR artefact | 3 days | **€3,500** | €4,550 |
| A15 | **Vendor Portfolio Cost Review** | Review of the existing vendor / SaaS portfolio for overspend, overlap, renewal traps, and consolidation opportunities — quantified rationalisation plan with renewal-window calendar | 4 days | **€4,500** | €5,850 |
| A16 | **Annual Tech Budget Advisory** | Pre-fiscal-year working session with CFO + CTO — tech budget model, headcount-vs-SaaS trade-offs, quarterly allocation, board-ready financial narrative and Q&A pack | 5 days | **€5,500** | €7,150 |
| A17 | **Cloud Cost Architecture Review** | Architecture-led review of cloud spend — right-sizing decisions, scaling pattern review, environment hygiene, identification of architectural inefficiencies driving cost. *Not* a line-item FinOps audit (specialist tool territory). | 3 days | **€4,000** | €5,200 |
| A18 | **SBOM & License Audit** | Software Bill of Materials across the codebase, open-source license inventory, copyleft / viral-license flagging, license-compatibility matrix, remediation list for violations or risky combinations, regulatory-readiness note (EU CRA, enterprise procurement, M&A buyer-side legal). SCA tooling (Snyk / Sonatype / FOSSA / Black Duck) does the heavy lifting; the value-add is interpretation. | 4 days | **€4,500** | €5,850 |

### Conversion mechanics — when a mini becomes a sprint

If during a mini-engagement the work reveals a larger underlying need, the mini's fee converts as a credit against the relevant full sprint, provided the sprint is contracted within 30 days of mini close.

| If you've bought | And the need turns out to be | Convert to | Credit applied |
|---|---|---|---|
| A1, A2, A3, A4, A5, or A6 | Multiple GDPR concerns at once — ROPA + DPAs + DPIAs + breach prep | [GDPR Technical Compliance Sprint](../sprints/07_gdpr_technical_compliance.md) (€17,000) | Mini fee credited, max €5,500 |
| A7 or A11 | Pattern across multiple incidents or operating-discipline gap | [Engineering Health Check Sprint](../sprints/03_engineering_health_check.md) (€17,000) *or* [Performance & Goals Framework Sprint](../sprints/04_performance_goals_framework.md) (€17,000) if the gap is goals/metrics/cadence | Mini fee credited, max €5,500 |
| A8 | Full hire needs systemic scaffolding — role def, scorecard, market scan, interview architecture | [Senior Engineering Hire Sprint](../sprints/09_senior_engineering_hire.md) (€8,500) | Mini fee credited |
| A9 or A14 | Multiple decisions / full foundation review | [Foundation Sprint](../sprints/01_foundation_sprint_specs.md) (€17,000) *or* [Tech Audit & Heritage Review Sprint](../sprints/02_tech_audit_heritage.md) (€17,000) | Mini fee credited |
| A10 | Multi-framework compliance gap or pre-DD readiness | [Compliance & DD Readiness Sprint](../sprints/06_compliance_dd_readiness.md) (€17,000) | Mini fee credited |
| A12 | Full AI integration design across multiple use cases | [AI Integration Strategy Sprint](../sprints/05_ai_integration_strategy.md) (€17,000) | Mini fee credited |
| A13 | Full buy- or sell-side tech DD | [Acquisition Tech Due Diligence Sprint](../sprints/08_acquisition_tech_dd.md) (€25,500) | Mini fee credited |
| A15 or A17 | Pattern across the stack — full estate audit or operating-discipline gap | [Tech Audit & Heritage Review Sprint](../sprints/02_tech_audit_heritage.md) (€17,000) *or* [Engineering Health Check Sprint](../sprints/03_engineering_health_check.md) (€17,000) | Mini fee credited |
| A16 | Ongoing budget ownership rather than annual advisory | **Fractional CIO** (continuing engagement — see [`../fractional_roles/07_fractional_roles.md`](../fractional_roles/07_fractional_roles.md)) | First month at half-rate if contracted within 30 days |
| A18 | Full buy- or sell-side tech DD with SBOM as one dimension | [Acquisition Tech Due Diligence Sprint](../sprints/08_acquisition_tech_dd.md) (€25,500) *or* [Tech Audit & Heritage Review Sprint](../sprints/02_tech_audit_heritage.md) (€17,000) if licensing is part of a heritage estate audit | Mini fee credited |

### Why these are appendix-classed, not numbered sprints

The numbered catalogue is built around **2-week sprint units** because that's the discipline that makes premium-tier productization work: fixed shape, fixed price, fixed outcome, fixed time. Sub-sprint engagements would break that discipline if they lived inside the numbered catalogue. The appendix structure keeps both intact:

- **Numbered sprints** are the productized core — they are how the offer scales.
- **Appendix mini-engagements** are the entry tier and the niche tier — they exist to (a) give a price-published answer to specific concrete requests, and (b) route buyers up the stack when their need turns out to be larger than they first articulated.

A mini-engagement should never be sold to a buyer whose real need is sprint-shaped. The discipline lives in the conversion mechanic, not in the mini-engagement price.

### Adding to this appendix

New mini-engagements added here over time should meet three tests:

1. **Recurring demand** — at least two real buyer requests have surfaced the same shape
2. **Bounded scope** — under 10 working days, with a single named deliverable
3. **Converts upward** — there exists a numbered sprint that absorbs the mini when the need scales

If a candidate doesn't meet all three, it shouldn't be on the appendix.

---

## Document Control

| Field | Value |
|---|---|
| Document | Agency Partner Catalogue & Operating Manual |
| Engagement product | The Foundation Sprint — Agency Channel |
| Version | v3.0 |
| Author | Lucian Lungu |
| Classification | Confidential — Agency Partners |
| Related | [Foundation Sprint](../sprints/01_foundation_sprint_specs.md), all sprints in [`../sprints/`](../sprints/), [Fractional Roles](../fractional_roles/07_fractional_roles.md), [Engagement Letter Template](../guidelines/03_engagement_letter_template.md) |

---

*Agency Partner Catalogue & Operating Manual · The Foundation Sprint · Lucian Lungu · lucian@prismalOS.com*
