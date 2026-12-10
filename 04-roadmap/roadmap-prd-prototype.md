# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Scenario 2: **RouteLogic Velocity** (B2B · Risk: Usability).
> Full PRD sprint log in [`prd-and-prototype.md`](prd-and-prototype.md).

## High-level product roadmap

**Interactive roadmap:** [justynaszczepankowska.github.io/pm-final-project/04-roadmap/roadmap.html](https://justynaszczepankowska.github.io/pm-final-project/04-roadmap/roadmap.html)

The roadmap is drawn as a route map. Each line is an outcome for Fleet Coordinators, and it ends at the number it has to reach. Stations on a line are the features that move it. Now is the 6-week pilot charter (Weeks 1–4 controlled 8-depot / 6-fleet A/B test + Weeks 5–6 GA rollout). Next is post-gate general release expansion. Later is direction only, not a commitment.

### Anchors

- **Goal:** Stop complexity churn in enterprise fleets. 4 of the last 5 lost accounts left because the product got too complex.
- **Crux:** Every stakeholder request shipped, so the core Coordinator flow got slower until teams moved their work to WhatsApp and paper.
- **Hard no during the pilot:** No new manager analytics or training content.
- **Primary metric:** Shift handoff completion, 31% → ≥65%.

### Outcome routes

| Route | Outcome | Today | Target |
|---|---|---|---|
| R1 Compliance in minutes | Coordinators clear compliance checks without re-keying what the system already knows | 14.6 min (benchmark 3) | ≤7.0 min |
| R2 Handoffs that happen | Every shift ends with a complete handoff in the app, not in a WhatsApp thread | 31% complete | ≥65% |
| R3 Drivers back on the system | Drivers confirm stops in the app, so Coordinators stop chasing updates | 31 min a day of workarounds | ≤15 min a day |

### Prioritisation (value vs effort, 1–5)

High value is 4 or more. Low effort is 2 or less.

| Lane | Item | Route | Value | Effort | Quadrant | Why | Change from AI baseline |
|---|---|---|---|---|---|---|---|
| Now | B1 One-Click Compliance Checklist | R1 | 5 | 2 | Quick win | The check takes 14.6 min against a 3 min benchmark, and the funnel breaks here (71% assign, 48% log compliance) | |
| Now | B3 Shift Handoff Wizard | R2 | 5 | 3 | Major project | Only 31% complete a handoff (11.3 min against 4.5). Primary metric step. Reads live compliance API directly in Wks 1–4 A/B; pairs with B1 post-gate | |
| Now | B5 Step Progress Indicator | R2 | 3 | 1 | Fill-in | 69% drop off after assigning routes with no sense of what is left. Costs days | Moved from fill-in to Now |
| Now | T1 Driver message log (experiment) | R3 | 3 | 1 | Experiment | Sizes the driver data gap before committing engineers to B11. Run by the CS lead for 2 weeks | Added |
| Next | B6 Driver Alert Notifications | R3 | 4 | 2 | Quick win | Reroutes take 8–15 min to reach drivers, so WhatsApp is the real system | Value 3 → 4 |
| Next | B11 Offline 1-Tap Delivery Confirmation | R3 | 4 | 3 | Major project | 3 taps across 3 screens, blank route offline, 5 of 7 drivers carry paper. Depends on T1 | Added from discovery |
| Next | B9 Compliance Audit Trail Export | R1 | 3 | 2 | Fill-in | Guardrail: once checks get faster, auditors need proof nothing was skipped | |
| Next | B2 Smart Daily Report Auto-Fill | R2 | 3 | 3 | Time sinker | 18% file the report (9.7 min against 3). Waits until handoff works | |
| Later | B4 Mobile-First Coordinator Dashboard | R2 | 3 | 4 | Time sinker | Right direction, too big for two engineers in a 6-week pilot | Value 4 → 3 |
| Later | B7 Contextual AI ETA Display | R3 | 2 | 3 | Time sinker | Only 11% of drivers use AI ETAs today. Moves neither compliance nor handoff | |

### Cut

| Item | Value | Effort | Requested by | Why we cut it |
|---|---|---|---|---|
| B8 Fleet Analytics Manager View | 1 | 4 | Sales | Managers already rate reporting 4.5 out of 5, and it gives Coordinators nothing. Breaks the hard no |
| B10 In-App Coordinator Training | 1 | 2 | CS | Training people on a broken 14.6-minute flow does not fix the flow. Breaks the hard no |

### Milestones

1. **Pilot A/B validation, weeks 1–4:** Run a 4-vs-4 depot-cluster A/B test of B3 standalone across 8 depots / 6 regional fleets (≥328 shifts), reading the existing live compliance API directly. Run T1 in weeks 1–2.
2. **Pilot decision & GA, weeks 5–6:** Ship to general release (bundling B1 & B5) if handoff completion reaches ≥65% (kill <50%) and guardrails hold (≥99.5% audit completeness, ≥4.3 Manager CSAT).
3. **General release expansion:** B6, B11 (if T1 confirms the gap), B9 and B2.
4. **Later:** Revisit B4 and B7 once B1 and B3 have proved the core flow.

## PRD snippets

**Scoped "Now" feature:** **B3 · Shift Handoff Wizard** (Route R2 — Handoffs that happen). Full sprint log in [`04-roadmap/prd-and-prototype.md`](prd-and-prototype.md).

- **Vision:** Eliminate 11.3-minute manual shift handoffs and WhatsApp workarounds with an exception-only, async 3-step handoff backed by an immutable audit record.
- **Target & guardrails:** Shift handoff completion **31% → ≥65%** (≥328 shifts across 8 depots / 6 fleets; kill `<50%`); median duration **11.3 min → ≤4.5 min**; compliance audit completeness **≥99.5%**; Manager Financial Reporting CSAT **≥4.3 / 5.0**.
- **Finalized Must-Haves (4):**
  1. Auto-populated shift snapshot pulling all 18 routes from live route and existing compliance API feeds (zero re-keying; standalone during Wks 1–4 A/B and paired with B1 at GA; cleared routes auto-verified and collapsed).
  2. Exception triage requiring an action note (≥8 chars) and a Carry Over / Escalate decision per critical hold, with an Audit Guard blocking verbal resolution of unverified compliance/POD holds.
  3. One-way async sign-off pre-selecting the rostered Shift B lead (with off-shift override logging) and locking an immutable timestamped waybill without waiting for Shift B to log in.
  4. Guided 3-step flow (Dispatch Board → Exception Triage → Signed Handoff Record) with live inline validation, clickable error jump links, and append-only post-sign-off addenda.
- **Deliberate cuts (Won't):** Live 2-way incoming acceptance/chat (blocks async handover) and AI-written narrative shift summaries (risks hallucinating compliance states).
- **PRD gaps caught during prototyping:** (1) Removed "Resolved before sign-off" on unverified holds so verbal confirmation cannot bypass compliance; (2) Defined stale-sync (>15 min) behavior — pauses auto-clearance and stamps an immutable warning on the receipt; (3) Locked Screen 1 to "View handoff receipt" post-sign-off and pre-selected the rostered Shift B lead for true 1-click sign-off on 0-exception shifts.

## Wireframes / prototype

**Live interactive prototype:** [justynaszczepankowska.github.io/pm-final-project/04-roadmap/prototype.html](https://justynaszczepankowska.github.io/pm-final-project/04-roadmap/prototype.html)

Three-screen clickable workflow built around **B3 · Shift Handoff Wizard** (with scenario switcher for **3 exceptions**, **All clear (0)**, and **Stale sync (22m)**):

1. **Dispatch Board (Entry):** Full-bleed shift changeover stage with live proportional fleet-composition bar (cleared / critical holds / advisory), filterable 18-route manifest, and single primary handoff CTA (locks to *View handoff receipt* after sign-off).
2. **Exception Triage & Sign-Off Workbench:** Asymmetric split console pairing a hairline-ruled exception ledger (collapsed auto-verified routes, Audit Guard notices, quick-append action chips, compact optional advisory) against a sticky Sign-Off Panel (readiness meter, roster-preselected Shift B lead, inline validation with clickable jump links).
3. **Signed Handoff Record (Waybill Receipt):** Locked immutable audit seal (unique audit ID + local timezone timestamp), 4-column shift metadata, recorded exception decisions, stale/off-shift flags, append-only post-sign-off addenda, and plain-text recap copy.
