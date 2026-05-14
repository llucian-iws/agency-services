# VENDOR SHORTLIST & EVALUATION

### Decision: Observability Platform Consolidation

**Engagement:** The Foundation Sprint — Sprint 2
**Client:** Marlowe & Park *(fictional sample)*
**Decision owner:** Head of Engineering
**Decision deadline:** [Sprint 2 + 30 days]
**Author:** Lucian Lungu — Consultant
**Document version:** v1.0

---

> ⚠️ **SAMPLE ARTEFACT — Fictional client.**
> Built to demonstrate structure, depth, and quality bar. No real client data.
> Vendor evaluations are illustrative; weightings would shift per real-client priorities.
> © Lucian Lungu — The Foundation Sprint.

---

## 1 · Context

### The decision

Replace the current **New Relic (APM, infrastructure, logs) + Sentry (errors)** stack with a consolidated observability platform that:

1. Serves Marlowe & Park's current scale (22 engineers, ~30 customers, single-region AWS, FastAPI + Next.js + PostgreSQL)
2. Supports 3–4× growth in transaction volume over 12–18 months without renegotiation
3. Provides the operational telemetry needed for SOC 2 Type II audit (logs retention, access traceability)
4. Compresses current £80,000/year combined spend to a target of £35,000–£45,000/year

### Current pain points

- **Observability cost is anomalous for scale.** Benchmark for 22-engineer Series A SaaS is £35–45k/year; current spend is £80k.
- **Functional overlap.** New Relic's error tracking and Sentry's error tracking solve the same problem. Engineers are split between two tools for similar tasks.
- **No unified incident view.** When an incident occurs, the on-call engineer correlates across New Relic, Sentry, and CloudWatch manually.
- **Renewal trap.** New Relic's contract auto-renews in 90 days at undiscounted list pricing; immediate action required.

### Constraints

- **Time:** decision in 30 days; migration begins within 60 days; old vendor sunset within 120 days.
- **Budget:** target £35k–£45k/year all-in.
- **Team capacity:** ~1.0 FTE-equivalent of platform/SRE-adjacent capacity for migration. No dedicated SRE.
- **SOC 2 alignment:** chosen vendor must support 12-month log retention and provide access audit trail.

---

## 2 · Vendor Universe Considered

The full universe of credible options was reviewed before shortlisting.

| Vendor | Considered? | Outcome |
|---|---|---|
| **Datadog** | ✅ Shortlisted | All-in-one, mature, premium price tier |
| **Grafana Cloud (+ Sentry retained)** | ✅ Shortlisted | Open ecosystem, cost-effective, requires more configuration |
| **Honeycomb** | ✅ Shortlisted | Modern observability for SRE-mature teams |
| **New Relic** | ❌ Eliminated | Incumbent; the consolidation is *away* from this vendor |
| **Splunk Observability Cloud** | ❌ Eliminated | Price tier higher than Datadog; enterprise positioning misaligned with stage |
| **Dynatrace** | ❌ Eliminated | Strong product but enterprise pricing; commercial model unfit for Series A |
| **AWS-native (CloudWatch + X-Ray + Managed Prometheus)** | ❌ Eliminated | Tempting but operationally heavy at current SRE capacity; vendor-locks deeper into AWS |
| **Elastic Stack (self-hosted ELK)** | ❌ Eliminated | Operational burden too high; SRE team does not exist to maintain it |
| **Coralogix** | ❌ Eliminated | Strong cost model, but ecosystem maturity behind shortlisted three; revisit in 18 months |
| **New Relic at renegotiated rate** | ❌ Eliminated | Even at 40% discount, functional overlap with Sentry remains; consolidation goal not met |

**Three finalists carried into detailed evaluation:** Datadog · Grafana Cloud (+ Sentry retained) · Honeycomb.

---

## 3 · Shortlist — Detailed Profiles

### 3.1 Datadog

**Headline:** Integrated, mature, premium price. Lowest operational lift, highest sticker.

**Capability fit:**
- APM, infrastructure metrics, logs, error tracking, RUM, synthetics, security monitoring — all in one platform
- FastAPI / Python instrumentation excellent
- PostgreSQL, Redis, AWS integrations are first-class
- Single pane of glass for incident response

**Commercial fit:**
- Indicative pricing for Marlowe & Park's scale: **£42,000–£52,000/year** at year-1 list; **£35,000–£42,000/year** with negotiated multi-year commit
- Pricing model: per-host + per-million-events for logs (logs are the cost wildcard)
- Risk: cost scales aggressively as traffic and log volume grow; need disciplined log-volume governance from day one
- Negotiation lever: Datadog has Series-A-friendly programmes; sales team is responsive to multi-year commitment with year-1 ramp

**Integration fit:**
- Replaces New Relic and Sentry entirely
- Slack, PagerDuty, GitHub integrations native
- Migration time estimate: **4–6 weeks** (mostly instrumentation changes and dashboard recreation)

**Support fit:**
- 24/7 support included at the relevant tier
- Solid documentation; large engineering community
- Onboarding engineer assigned at this tier

**Risk:**
- **Vendor concentration:** consolidating all observability in one vendor increases switching cost in 24 months. Mitigated by negotiating exit terms upfront.
- **Cost runaway:** without log-volume governance, year-2 spend can balloon 1.5–2×. Mitigated by setting log-retention and sampling policy in Sprint 2.

**Skin-in-the-game read:** *If Marlowe & Park were my company, Datadog is what I would pick. The team does not have SRE bandwidth to operate an open-stack solution. The premium is the price of getting time back, and time is the scarce resource pre-Series B.*

---

### 3.2 Grafana Cloud (+ Sentry retained)

**Headline:** Open-ecosystem, cost-effective, more configuration up front. Best long-term flexibility; highest operational lift in year one.

**Capability fit:**
- Grafana Cloud: metrics (Prometheus), logs (Loki), traces (Tempo), profiling — all backed by open standards
- Sentry retained for error tracking — the team already knows it, error-tracking workflow is well-tuned
- Less out-of-the-box; more "build the dashboard you actually want"
- FastAPI / Python instrumentation via OpenTelemetry — modern but requires deliberate setup

**Commercial fit:**
- Indicative pricing for Marlowe & Park's scale: **£18,000–£26,000/year** (Grafana Cloud Pro) + **£18,000/year** (Sentry Business retained) = **£36,000–£44,000/year**
- Pricing model: per-active-series for metrics + ingest-based for logs
- More predictable cost trajectory at scale than Datadog

**Integration fit:**
- Requires instrumenting services with OpenTelemetry — strategic investment; portable to any OTel-compatible vendor in future
- Replaces New Relic; retains Sentry
- Migration time estimate: **6–10 weeks** (longer due to OTel instrumentation and dashboard build-out)

**Support fit:**
- Grafana Cloud support is community-strong, enterprise-tier support available at higher price
- Sentry support already understood and adequate
- Onboarding burden falls on the team; some SRE-adjacent skill required

**Risk:**
- **Operational lift in year one.** The team will spend ~15–20 engineer-weeks on instrumentation and dashboards before reaching parity with current state.
- **Two tools, not one.** Pane-of-glass consolidation goal is partially met, not fully.
- **Skill gap:** team is Python-strong but lacks deep observability-ops experience.

**Skin-in-the-game read:** *This is the right pick if Marlowe & Park hires a senior platform/SRE engineer in the next 90 days. Without that hire, the operational burden offsets the savings. Reconsider this option at Sprint 2 review, contingent on the platform-hire decision.*

---

### 3.3 Honeycomb

**Headline:** Best-in-class for high-cardinality, modern, opinionated observability. Best fit for SRE-mature teams. Wrong fit for current Marlowe & Park.

**Capability fit:**
- Exceptional for production debugging at scale — query-driven, high cardinality, fast
- Excellent for service-mesh and distributed-traces scenarios
- Less strong on infrastructure metrics (relies on integrations)
- Error tracking via integrations rather than first-class feature

**Commercial fit:**
- Indicative pricing: **£28,000–£36,000/year** at Marlowe & Park's scale
- Pricing model: event-volume-based; predictable if event-volume is governed
- Free tier exists; useful for proving out before commit

**Integration fit:**
- OpenTelemetry-native; same instrumentation investment as Grafana option
- Less out-of-the-box dashboarding; team builds their own queries

**Support fit:**
- Strong community, smaller than Datadog or Grafana
- Documentation excellent but assumes observability sophistication
- Enterprise support at premium tier

**Risk:**
- **Maturity mismatch.** Honeycomb's strengths land most clearly with teams who have SRE discipline and ask sophisticated production-debugging questions. Marlowe & Park is approaching that maturity but is not there yet.
- **Capability gaps.** Infrastructure metrics, log retention, and error tracking are all less first-class than the alternatives — meaning the consolidation goal isn't fully met.

**Skin-in-the-game read:** *Wrong vendor at the wrong stage. Honeycomb is the right pick in 18–24 months once Marlowe & Park has SRE discipline and is asking debugging questions of a sophistication Datadog cannot answer well. Revisit then.*

---

## 4 · Evaluation Matrix

**Weighting** *(agreed with Head of Engineering, [date])*:

| Criterion | Weight | Rationale |
|---|---|---|
| Capability fit | 30% | The vendor must cover the consolidation scope without forcing the team back to a second tool |
| Cost | 20% | Recovery of £35–45k/year is a primary engagement goal |
| Integration / time to parity | 20% | Migration speed matters with the Series B clock; long migrations consume scarce engineer time |
| Support & operational lift | 15% | Reflects current SRE-adjacent capacity (low) |
| Risk & switching cost | 15% | Reflects strategic optionality over 24 months |

### Scoring *(1–5 scale; 5 = best fit; weighted scores in italics)*

| Criterion | Weight | Datadog | Grafana Cloud + Sentry | Honeycomb |
|---|---:|:---:|:---:|:---:|
| Capability fit | 30% | 5 → *1.50* | 3.5 → *1.05* | 3 → *0.90* |
| Cost | 20% | 3 → *0.60* | 4.5 → *0.90* | 4 → *0.80* |
| Integration / time to parity | 20% | 4.5 → *0.90* | 3 → *0.60* | 3.5 → *0.70* |
| Support & operational lift | 15% | 5 → *0.75* | 3 → *0.45* | 3.5 → *0.525* |
| Risk & switching cost | 15% | 3 → *0.45* | 4 → *0.60* | 3.5 → *0.525* |
| **Weighted total** | **100%** | **4.20** | **3.60** | **3.45** |

### Sensitivity note

If the team **adds a senior platform/SRE hire in the next 90 days**, the *Support & operational lift* weight effectively drops and Grafana Cloud's score improves materially — recalculated to **~4.05**, closer to Datadog. **Re-run the matrix at Sprint 2 review if the platform hire is committed.**

If the team **does not add the platform hire**, Datadog's lead widens.

---

## 5 · Recommendation

**Recommended vendor: Datadog.**

**Why:**

1. **Highest capability fit** for the consolidation goal — one vendor replaces both incumbents.
2. **Fastest time to parity** — the team gets observability time back in ~4–6 weeks rather than 6–10.
3. **Lowest operational lift** — matches current SRE-adjacent capacity (low).
4. **Cost is within target band with negotiation** — multi-year commit pricing reaches the £35–42k/year range.

**Why not Grafana Cloud (+ Sentry):**

Excellent option *if* a senior platform/SRE hire is committed in the next 90 days. Without that hire, the operational lift in year one offsets the modest cost advantage. **Re-evaluate at Sprint 2 review** based on the hiring decision.

**Why not Honeycomb:**

The right vendor at the wrong stage of company maturity. Revisit in 18–24 months once SRE discipline is established and the team is asking debugging questions of a complexity that Honeycomb uniquely answers.

---

## 6 · Negotiation Notes

Three points to push on before signing the Datadog contract:

### 6.1 Multi-year commit with year-1 ramp pricing

- **Ask:** 2-year commitment with **40% discount** on year 1 (vs list), reducing to 25% in year 2
- **Rationale:** Datadog Series-A programmes routinely grant year-1 ramp discounts; their sales team can authorise this without exec-team escalation if the deal is framed as a multi-year strategic commit
- **Walk-away:** if year-1 discount drops below 25%, structure as 1-year only and re-evaluate at renewal

### 6.2 Exit terms enumerated explicitly

- **Ask:** Contract clause enabling data export in standard formats (Parquet, JSON) at no charge during the final 90 days of the contract, regardless of renewal decision
- **Rationale:** vendor concentration risk requires planned switching cost
- **Walk-away:** non-negotiable. Without an exit clause, the contract creates a 24-month lock that cannot be priced

### 6.3 Log-volume governance built into commit

- **Ask:** Commit log volume at p75 (not peak) of last 90 days, with overage billed monthly, not annualised
- **Rationale:** Datadog's "renewal trap" historically lands here — customers commit at peak, then are billed at peak-plus-growth-rate forever. Committing at p75 with overages gives natural cost discipline
- **Walk-away:** if commit must be at peak, reduce commit tier and accept higher per-unit overage rates

### 6.4 Additional asks worth raising

- Free onboarding engineer for 90 days *(typically granted)*
- 30-day side-by-side with New Relic at no charge for cutover validation *(typically granted)*
- Quarterly cost-review meetings with vendor included in contract *(typically granted, useful for managing year-2 expansion)*

---

## 7 · Implementation Roadmap

If Datadog is approved within 14 days of this document:

| Phase | Duration | Activity |
|---|---|---|
| **Week 1–2** | 2 weeks | Contract negotiation per §6; New Relic non-renewal notice issued |
| **Week 3–4** | 2 weeks | Datadog instrumentation in 2 of 3 squads; dashboard parity for top 20 services |
| **Week 5–6** | 2 weeks | Full instrumentation rollout; alert migration from New Relic |
| **Week 7–8** | 2 weeks | Side-by-side validation; Sentry workflow integration via Datadog |
| **Week 9–10** | 2 weeks | New Relic cutover; Sentry decommissioning |
| **Week 11–12** | 2 weeks | Stabilisation; log-volume governance policy enforcement |

**Total: 12 weeks from contract signature to old-vendor sunset.**

**Estimated team effort:** ~25 engineer-days spread across the platform-adjacent squads.

---

## 8 · Document Control

| Field | Value |
|---|---|
| Document | Vendor Shortlist — Observability Consolidation |
| Engagement | The Foundation Sprint — Sprint 2 |
| Version | v1.0 |
| Author | Lucian Lungu |
| Distribution | CEO, CTO, Head of Engineering, Head of Finance (Marlowe & Park) · Consultant |
| Classification | Confidential |
| Related artefacts | Diagnostic Report v1.0; Decision Framework v1.0 |

---

> ⚠️ **SAMPLE ARTEFACT — Fictional client "Marlowe & Park."**
> Built to demonstrate structure, depth, and quality bar. No real client data.
> All real client engagements remain under NDA.
> © Lucian Lungu — The Foundation Sprint.
