# Sprint 1 Kickoff Session — Agenda & Working Doc

> The 2½-hour working session that opens the engagement. By the end, you have a complete diagnostic plan, a confirmed stakeholder map, and the client's top decisions on the table. The first hour of paid work is **not** improvised.

---

## Purpose

This is **working time, not orientation time.** The client has paid for it. You leave the session with:

1. **A confirmed current-state snapshot** (business + technical + governance)
2. **The top 3–5 decisions on the table** (each with a deadline and cost of getting it wrong)
3. **A stakeholder map** for the week-1 interview round
4. **A document inventory** (architecture, vendors, roadmap, recent incidents)
5. **A working rhythm locked in** (sessions, comms, deliverable cadence)
6. **First hypotheses surfaced** so week 1 doesn't begin from zero

Mood: **diagnostic, peer-to-peer, calm.** You're not auditioning. You're working.

---

## Pre-Session Logistics (1 Week Before)

### Send to the client (5 business days before the session)

- This agenda (or a Notion link to it)
- The **Client Pre-Work Pack** (see below)
- A request for documents (see below)
- The dial-in / room link

### Client Pre-Work Pack — what they prepare

The client should arrive at the session with:

- **A one-page business context brief** *(rough, hand-written is fine)*:
  - Stage, headcount, current ARR / revenue band, capital position, runway
  - Next 12-month roadmap headlines
  - Active board, recent fundraise, near-term M&A or audit signals
- **A one-page technical context brief**:
  - Current architecture diagram (whatever exists, however rough)
  - Stack summary
  - Team org chart (engineering + adjacent)
- **The top 3–5 decisions they came to you with**, written down before the session
- **Recent incident postmortems** (last 2 quarters), if they exist
- **Recent vendor contracts** for the most critical 3–5 vendors
- **NDA signed** and engagement letter countersigned

### Documents to request access to (in advance)

- Architecture diagrams / docs
- Codebase read-access *(optional — only if the client offers)*
- Vendor contracts (top 5)
- Roadmap document
- Last 2 quarterly board updates
- Recent postmortems
- KPI / OKR documents (if any exist)
- Org chart

### What you (the Consultant) bring

- This agenda, printed or open in a tab
- A blank **Live Working Doc** (Notion template — see Appendix below) shared with the client at session start
- The **Mock-Up Pack** ready to reference if the client asks "what will this look like?"
- A blank "Decisions / Risks / Stakeholders" capture template

---

## The Session — 2½ Hours, Time-Boxed

### Segment 0 · Before the call (5 min)

- Open the Live Working Doc, share the link
- Check your camera, audio, screen-share readiness
- Re-read the client's pre-work pack one final time

---

### Segment 1 · Welcome & Frame (0:00 – 0:15) — 15 min

**Your opening:**

> *"Welcome. This is the kickoff for Sprint 1. We have two and a half hours. By the end of it, I want us to have: a confirmed picture of where you are, the top decisions you're facing, the stakeholders I'll talk to this week, and a clear sense of what comes back on the Sprint 1 review.*
>
> *This isn't an orientation session — it's working time. So we'll move briskly. If something needs more depth than 2½ hours allows, I'll flag it and schedule it as a follow-up this week.*
>
> *Ground rules: anything that needs to stay confidential, say so when it's said. I'll capture everything in the working doc you have the link to — by tonight, you'll have a recap. Anyone here who isn't on the project should drop now. Sound good?"*

**Capture:** confirm who's in the room, their roles, decision authority. **Anyone non-essential drops here.**

**Confirm:**
- Engagement scope (which tier was signed)
- Sprint 1 end-review date
- Sprint 2 commencement date (provisional)
- Comms channel — dedicated Slack / Teams space
- Working-session cadence — 2 × 60–90 min per week, days/times locked in now

---

### Segment 2 · Current State Snapshot (0:15 – 0:55) — 40 min

**Goal:** capture the current state in *enough* depth to know where the cracks plausibly are. **Not** to map everything — that's week 1's job. Just enough to direct the interview round.

#### Business context (15 min)

- **CEO / Founder walks through:**
  - What we're building, who it serves, the wedge
  - Stage, capital, runway, next round
  - Top 3 business risks they see right now
  - Regulatory exposure, compliance posture
- **Your job:** listen and capture verbatim. Ask one or two clarifying questions only.

#### Technical context (15 min)

- **Tech lead / CTO walks through:**
  - Current architecture, in one diagram
  - Stack, infrastructure (cloud provider, deployment, CI/CD)
  - Engineering team shape, hiring plan
  - The 2–3 things that worry them most about the current system
- **Your job:** absorb. Don't critique yet. Note where you have follow-up questions.

#### Governance & process snapshot (10 min)

- Existing KPIs / OKRs / SLAs / SLOs — what's tracked, what isn't
- On-call / incident management — does it exist, who owns it
- Decision-making cadence — leadership cadence, board cadence
- Documentation discipline — where docs live, who maintains them

**Capture in the Live Working Doc** under the "Current State" heading: 3–5 bullets per sub-area, verbatim where possible.

---

### Segment 3 · The Decisions on the Table (0:55 – 1:40) — 45 min

**This is the heart of the session.** Most clients have already named 1–3 decisions in their pre-work pack. Sharpen each one.

For each decision the client brings:

1. **Restate the decision in one sentence** — out loud, in your words. They correct you if wrong.
2. **Capture the deadline** — by when must this be decided?
3. **Capture the cost of getting it wrong** — in money, time, or strategic terms. Push for specificity.
4. **Capture their current hypothesis** — what do they *think* they should do?
5. **Capture what's holding them back** — what's the friction that brought them to you?
6. **Probe the assumptions** — at least one assumption per decision should be challenged out loud.

**Your job here:** make the decisions sharper than the client made them. If they came in with a fuzzy *"we need to rethink our infrastructure,"* leave with *"by end Q3, we decide whether to consolidate the three observability vendors into one, accept a 3-month integration cost, and shift €60k/year of spend."*

**Capture in the Working Doc** under "Decisions On The Table" as a table:

| # | Decision | Owner | Deadline | Cost of Wrong | Current Hypothesis | Held Back By | Sprint 1 Output |
|---|---|---|---|---|---|---|---|
| 1 | …  | … | … | … | … | … | … |

**Pause at the end** of this segment and say:

> *"Is there a decision you haven't named that's been bothering you, but you weren't sure if it was in scope? Now's the time."*

Often the most important decision lives here — the one they almost didn't say.

---

### Segment 4 · Break (1:40 – 1:50) — 10 min

Use it. Refresh. Let the client check Slack / email. Resume on time.

---

### Segment 5 · Stakeholder Map & Interview Plan (1:50 – 2:15) — 25 min

**Goal:** by the end, the week-1 interview schedule is provisionally set.

#### Identify (10 min)

Working from what you've heard, propose the list of stakeholders you want to interview in week 1. Typical:

- 2–3 senior engineers / tech leads / CTO
- 1–2 product or business leads
- 1 ops / DevOps lead
- 1 finance / commercial lead (if vendor decisions are in scope)
- 1 board member (optional, if the engagement is due-diligence-readiness flavoured)

For each: **name, role, why they're on the list, what you want to learn from them.**

#### Schedule (15 min)

- Confirm who books the interviews — usually the client's CoS / EA / the CEO themselves
- Target: **all interviews complete by end of week 1**
- Format: 30–45 minute video calls; you do them; client need not attend
- Confidentiality framing: each interviewee told their input feeds the diagnostic, attribution will not be made to leadership

**Capture in the Working Doc** as a table:

| Stakeholder | Role | Goal of Interview | Booked? | Date |
|---|---|---|---|---|
| … | … | … | … | … |

---

### Segment 6 · Initial Hypotheses & Risk Surface (2:15 – 2:35) — 20 min

You've now heard the picture. Surface what's already visible — out loud.

**Your script (adapt to what you actually heard):**

> *"Before we close, let me share what I'm already hearing — these are hypotheses, not conclusions. The diagnostic this week will confirm, correct, or reframe them.*
>
> *First, [name a likely architectural risk surfaced in Segment 2]. Second, [name a likely governance gap]. Third, [name a likely vendor risk]. Fourth, [name something they brought up that surprised you and is worth deeper inspection].*
>
> *Any of those land hard? Any feel off?"*

**Capture in the Working Doc** under "Initial Hypotheses" as a list. Mark each one **(H1, H2, H3…)** — you'll explicitly close each one out during Sprint 1.

This segment does three jobs:

1. Demonstrates you've already absorbed the material (signals senior judgment in real time)
2. Gives the client confidence the engagement is delivering value from hour one
3. Pre-loads the diagnostic with directional hypotheses, so week 1 isn't a fishing expedition

---

### Segment 7 · Cadence, Outputs, and Close (2:35 – 2:50) — 15 min

**Confirm in this order:**

- **Working sessions:** 2 per week × 60–90 minutes. Lock days & times for both weeks of Sprint 1.
- **Weekly status:** Friday end-of-day email from you, ~½ page, what's been learned this week + what's coming next week.
- **Slack channel:** name it, members confirmed, message-volume expectation set (responsiveness within 24 hrs business days, not real-time).
- **Sprint 1 Review session:** 60–90 minutes, end of week 2, confirmed in calendars now. **Decision-makers required to attend** — that's where the Go/No-Go decision happens.
- **Document access:** confirm what's been shared, what's still pending. Anything not shared by end of business tomorrow risks slipping the schedule.

**Close with:**

> *"By end of day tonight you'll receive: a recap of this session, the working doc populated with everything we captured, the proposed interview schedule, the document-access checklist, and the day/time for our first working session this week.*
>
> *Questions? If not — first working session is [day/time]. Let's go to work."*

---

## Post-Session — Within 24 Hours

Send to the client:

1. **Session Recap email** — 5 bullets summarising what was captured, the working doc link, the next steps
2. **Working Doc** (already shared; confirm access for all stakeholders who should see it)
3. **Interview schedule** — provisional, requesting confirmation
4. **Document-access checklist** — what's still outstanding
5. **First working session** — calendar invite, with agenda preview

The recap email is short. Five bullets, one Slack-DM-able link.

---

# Appendix — Live Working Doc Template

Use this as a Notion / Confluence / Google Doc template, shared with the client at session start. Populate live, in front of them. They see senior thinking in real time.

```markdown
# Foundation Sprint — {{Client Name}}
Sprint 1 Kickoff · {{date}}

## Attendees
- {{Name, Role}}
- {{Name, Role}}
- Lucian Lungu — Consultant

## Engagement Scope
- Tier: {{Foundation / Diagnostic / Full Build-Ready}}
- Sprint 1 dates: {{date}} – {{date}}
- Sprint 1 Review: {{date}}, {{time}}
- Sprint 2 (provisional): {{date}} – {{date}}

## Working Rhythm
- Working sessions: {{Day Time}} and {{Day Time}}
- Weekly status: Friday EOD email
- Slack channel: #{{channel-name}}
- Response expectation: 24h business days

## Current State Snapshot

### Business Context
- Stage: …
- Capital / runway: …
- 12-month roadmap headlines: …
- Top 3 business risks: …
- Regulatory exposure: …

### Technical Context
- Architecture summary: …
- Stack: …
- Infrastructure: …
- Team shape: …
- The 2–3 things that worry the CTO most: …

### Governance & Process Snapshot
- KPIs / OKRs in place: …
- On-call / incident management: …
- Decision-making cadence: …
- Documentation discipline: …

## Decisions On The Table

| # | Decision | Owner | Deadline | Cost of Wrong | Hypothesis | Held Back By | Sprint 1 Output |
|---|---|---|---|---|---|---|---|
| 1 | … | … | … | … | … | … | … |
| 2 | … | … | … | … | … | … | … |

## Stakeholder Map / Interview Plan

| Stakeholder | Role | Goal of Interview | Booked? | Date |
|---|---|---|---|---|
| … | … | … | … | … |

## Initial Hypotheses

- **H1:** …
- **H2:** …
- **H3:** …
- **H4:** …

*Each hypothesis will be confirmed, corrected, or reframed by end of week 1.*

## Documents Requested

- [ ] Architecture diagrams
- [ ] Stack inventory
- [ ] Org chart
- [ ] Roadmap doc
- [ ] Last 2 board updates
- [ ] Vendor contracts (top 5)
- [ ] Recent postmortems (last 2 quarters)
- [ ] KPI/OKR docs (if exist)

## Open Items / Parking Lot
- …
- …

## Next Steps
- {{Date/Time}} — first working session
- {{Date}} — interviews complete by
- {{Date/Time}} — Sprint 1 Review

---
*Document maintained by Lucian Lungu. Sensitive. Confidential. Not for redistribution.*
```

---

## Quality Bar — Self-Check After the Session

If the answer to any of these is "no," the kickoff fell short:

- [ ] Did I leave the session knowing the top 3 decisions in sharper words than the client brought?
- [ ] Did I name at least 3 hypotheses out loud, with the client validating or correcting each?
- [ ] Did I confirm a stakeholder list with target dates for every interview?
- [ ] Did I lock the working-session days/times in calendars before ending the call?
- [ ] Did I send the recap email by end of business that day?
- [ ] Did I demonstrate senior judgment in real time — at least three moments where the client felt the engagement was already paying off?

If five or six are "yes," the engagement is on a healthy trajectory. If three or fewer, debrief with yourself: what slipped, and how do you adjust in working session #1?

---

*Kickoff Session Agenda · Sprint 1 · The Foundation Sprint · Lucian Lungu*
