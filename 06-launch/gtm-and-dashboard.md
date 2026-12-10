# GTM Strategy & Success Dashboard — RouteLogic Velocity (B2B)

> **Module 6 · ★ Deliverable 6.** Scenario 2: **RouteLogic Velocity** (B2B · Risk: Usability).
> **Interactive GTM & Dashboard:** [justynaszczepankowska.github.io/pm-final-project/06-launch/gtm.html](https://justynaszczepankowska.github.io/pm-final-project/06-launch/gtm.html)
> Launches **B3 · Shift Handoff Wizard** ([PRD](https://justynaszczepankowska.github.io/pm-final-project/04-roadmap/prd.html) · [Live Prototype](https://justynaszczepankowska.github.io/pm-final-project/04-roadmap/prototype.html)).

| Field | Decision |
|---|---|
| **Feature** | **B3 · Shift Handoff Wizard** (async 3-step exception-only handoff with Audit Guard & immutable waybill receipt) |
| **Primary GTM goal** | **Engagement** (deepen in-product adoption among active Fleet Coordinators) |
| **Launch tier** | **M · Targeted** (focused in-app + CS-led rollout to existing enterprise accounts; `$0` paid media) |

## Go-to-market summary

### Goal & Audience
- **Primary goal — Engagement:** B3 lives inside an existing B2B workflow where **91% of Fleet Coordinators** already open the Live Dispatch Board daily, yet **69% abandon after route assignment** (only **31%** complete Shift Handoff) to run WhatsApp groups and 20-minute phone reconciliations. The job is converting active dispatchers from off-platform workarounds into completing shift handoffs inside RouteLogic—not building net-new market awareness.
- **Primary audience:** Existing **Fleet Coordinators (Shift A & Shift B dispatch leads)** at regional enterprise logistics fleets (`40+` stops/day) who assign routes in RouteLogic (`71%`) but drop off before handoff (`31%` complete).
- **Secondary audience (champions & renewal buyers):** **Fleet Operations Managers** and **Customer Success Managers (CSMs)** at renewal-sensitive accounts (`4 of 5` recent churns cited complexity), who champion rollout and inspect signed audit receipts while keeping their `4.5 / 5.0` Financial Reporting untouched.

### Launch Tier — M · Targeted
- **Launch, not a silent release:** Coordinators have an entrenched WhatsApp and phone habit (`UXR-02`, `UXR-03`), so shipping silently risks zero behavior change and leaves churning accounts unaware we resolved their #1 complexity complaint.
- **Right-sized vs. L/XL:** Because this upgrades a core workflow for existing enterprise accounts rather than entering a new market, press events or paid social would waste spend outside our user base. **Tier M** concentrates high-touch in-app cues and CS-led account enablement directly on retention revenue.

### Top 3 Channels
1. **Owned — In-app Dispatch Board prompt & guided first-handoff banner:** Reaches `91%` of daily active Fleet Coordinators inside Live Dispatch Board at the exact shift-changeover moment they normally switch to WhatsApp (zero external clicks required).
2. **Owned — CSM-led account rollout kit & Ops Manager launch email:** Equips Customer Success to brief Fleet Managers and Shift Leads at renewal-window accounts ahead of go-live with pilot proof and explicit confirmation that Manager Financial Reporting stays untouched.
3. **Earned — Pilot depot peer champions & before/after customer brief:** Shift Leads from the 8 Q1 pilot depots (6 regional fleets) share concrete results (`11.3 min → ≤4.5 min`, zero end-of-shift phone calls) in Ops peer roundtables and QBRs, neutralizing skepticism among veteran dispatchers.

### Enablement & Assets
- **90-second interactive walkthrough** recorded directly from the live B3 prototype (`prototype.html`).
- **1-page Shift Lead desk card** ("Zero-WhatsApp Shift Handoff in 3 Steps") for depot handover desks.
- **Ops Manager QBR / renewal proof one-pager** highlighting compliance audit seal integrity and confirming Manager Financial Reporting is unchanged.
- **CS & Support FAQ** covering Audit Guard enforcement (no verbal bypass on unverified holds), stale-sync (`>15 min`) warnings, and append-only post-sign-off addenda (Teams briefed 1 week before GA).
- **In-app release note** linked from the Dispatch Board banner.

### Ownership, Budget & Timeline
- **Named owners:**
  - **Product Manager (Justyna):** GTM plan, launch gates, and post-launch KPI dashboard.
  - **CS Lead:** Account rollout schedule, Ops Manager emails, QBR briefs, and pilot champion recruitment.
  - **Product Designer:** In-app Dispatch Board banner, 1-page Shift Lead desk card, and 90-second prototype demo.
  - **Engineering Lead:** Feature-flag rollout, shift-funnel telemetry, and stale-sync (`>15 min`) alerting.
  - **Support Lead:** Audit Guard & addendum FAQ readiness and launch-week escalation triage.
- **Budget & resource gaps:** `$0` paid media spend (runs on existing squad + in-app tooling). Gap surfaced upfront: **no dedicated video/marketing producer** on the pilot squad—mitigated by Designer + CS Lead recording the 90-second demo directly from the live clickable prototype (`~$1.5k` optional budget only for pilot champion roundtable recognition).
- **Phased timeline:**
  - **Phase 1 · Pilot / Beta (Weeks 1–4):** 8 pilot depots across 6 regional fleets (`4 Control vs. 4 Variant`, `≥328` shifts); validate `≥65%` GA target (`+19 pt` / `≥50%` unified viability floor at `p < 0.05`, cluster-adjusted) and `≥99.5%` audit completeness; collect champion quotes and edge-case FAQs.
  - **Phase 2 · Launch Moment (Weeks 5–6):** Feature-flag GA rollout across enterprise accounts; activate in-app Dispatch Board prompt; CS Lead sends Ops Manager emails & QBR proof briefs; Support live-briefed before Day 1.
  - **Phase 3 · Post-Launch (Weeks 7–10 / Days 1–30):** Weekly cohort reviews (completion, duration, Screen 2 drop-off, guardrails), segmented by veteran vs. new Coordinators and high-exception depots; formal Day 30 ship/iterate decision.

---

## Success dashboard

| KPI | Role | Baseline | Target | Measurement window |
|---|---|---|---|---|
| **Shift Handoff completion rate** | Primary (Engagement) | `31%` of shifts | `≥65%` of shifts (`+34 pts`) | Weekly cohorts, 30 days post-GA |
| **Median Shift Handoff duration** | Primary (Speed) | `11.3 min` (benchmark `4.5 min`) | `≤4.5 min` | Weekly cohorts, 30 days post-GA |
| **Dual-shift account adoption** | Adoption breadth | `0%` (new wizard) | `≥80%` of eligible accounts active on Shift A & Shift B | 30 days post-GA |
| **Compliance audit completeness** | Guardrail (Integrity) | `~100%` | `≥99.5%` (max `−0.5 pt` drop) | Continuous / weekly post-GA |
| **Manager Financial Reporting CSAT** | Guardrail (Buyer) | `4.5 / 5.0` | `≥4.3 / 5.0` (max `−0.2 pt` drop) | 30 & 60 days post-GA |
| **Daily workaround time (WhatsApp / phone)** | Lagging health | `31 min / day` | `≤15 min / day` | 60–90 days post-GA |
| **Coordinator NPS** | Lagging North Star | `−12` (down from `+18`) | `≥+10` | 60–90 days post-GA |

### Early-warning signal & post-launch decision rule
- **Bad signal to watch for:** High Dispatch Board CTA click rate (`>70%`) paired with **`>35%` abandonment on Screen 2 (Exception Triage)** indicates demand is strong, but Audit Guard friction or stale-sync lag (`>15 min`) is blocking sign-off (**fix UX/sync, not comms**). Secondary bad signal: `<50%` of incoming Shift B leads opening signed waybill receipts (**async trust gap**).
- **Most likely post-launch decision:**
  - **Double down:** Proceed to Next-lane roadmap (**B6** Driver Alert Notifications, **B9** Compliance Audit Trail Export, and **B11** Offline 1-Tap Delivery Confirmation if **T1** validates) if GA sustains `≥65%` completion and `≥99.5%` audit completeness at Day 30.
  - **Iterate:** Refine Screen 2 exception triage / quick-note defaults if completion lands `50–64%` or Screen 2 drop-off exceeds `35%` (kill / pivot if completion falls `<50%` or either guardrail breaches its floor).
