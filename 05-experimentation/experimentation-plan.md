# Experimentation Plan — A/B Experiment Brief

> **Module 5 · ★ Deliverable 5.** Scenario 2: **RouteLogic Velocity** (B2B · Risk: Usability).
> Validates **B3 · Shift Handoff Wizard** ([PRD](https://justynaszczepankowska.github.io/pm-final-project/04-roadmap/prd.html) · [Live Prototype](https://justynaszczepankowska.github.io/pm-final-project/04-roadmap/prototype.html)) before general release.

## 🧪 Overview — Unified Pilot Charter

Before committing Next-lane engineering (**B6, B11, B9, B2**), we run a **28-day depot-cluster A/B test** across **8 enterprise depots** (6 regional fleet accounts, **4 Control vs. 4 Variant**) — forming **Weeks 1–4** of the 6-week pilot charter from Module 3 (Weeks 5–6 cover readout, champion packaging, and Tier M GA activation).

**Why cluster randomization:** Randomizing at the depot level prevents Shift A and Shift B leads at the same site from landing in different arms. To account for intra-depot correlation, we size for **≥164 shifts per arm (≥328 shifts total)** — absorbing a **~1.5× cluster design effect** above the unclustered requirement (105 shifts/arm) to detect our **+19 pt minimum viability floor (31% → ≥50%)** at 80% power (p < 0.05) with cluster-adjusted standard errors.

---

## ⚙️ Parameters

| Parameter | Decision |
|---|---|
| **Feature under test** | **B3 · Shift Handoff Wizard** (async 3-step exception-only handoff with Audit Guard & immutable waybill receipt) |
| **Persona** | Fleet Coordinators (Shift A & Shift B dispatch leads) at regional enterprise logistics fleets (40+ stops/day) |
| **Expected outcome** | Coordinators complete shift handoffs inside RouteLogic rather than abandoning to WhatsApp threads and 20-minute phone reconciliations |
| **Primary success metric** | Shift Handoff completion rate (% of shifts with a completed, signed in-app handoff before shift close) |
| **Baseline rate** | **31%** of shifts completed in-app (69% abandon after route assignment; median duration 11.3 min vs. 4.5 min benchmark) |
| **Guardrail metric** | Compliance audit record completeness (zero unverified holds verbally bypassed) |
| **Guardrail boundary** | Must not drop below **99.5%** (max −0.5 pt drop from ~100% baseline) |
| **Second guardrail** | Manager Financial Reporting CSAT — must stay **≥4.3 / 5.0** (baseline 4.5 / 5.0; max −0.2 pt drop) |
| **Minimum Detectable Effect (MDE)** | **+19 percentage points** (31% → ≥50% unified viability floor aligned with M3 kill gate; GA scale target remains ≥65%) |
| **Sample size per arm** | **≥164 shifts per arm** (≥328 shifts total across 8 depots: 4 Control vs. 4 Variant; cluster-adjusted SEs at 80% power, p < 0.05) |
| **Traffic split** | **50 / 50** randomized by depot cluster (4 Control depots / 4 Variant depots across 6 fleet accounts) |
| **Test duration** | **28 days** (4 full weekly shift cycles) inside the 6-week pilot window — covers weekday spikes, weekend rotations, and shift handovers |
| **Significance threshold** | **p < 0.05** (95% confidence, cluster-adjusted) |

---

## 🆚 Control vs. Variant

### 🅰️ Control (4 Depots)

Current RouteLogic post-assignment workflow. After assigning routes (**71%**), Fleet Coordinators complete existing compliance checks (**14.6 min** vs. 3.0 min benchmark) and attempt an unguided shift handoff (**11.3 min** median) — resulting in **69% abandonment** and heavy reliance on WhatsApp groups ("the real system") and 20-minute phone reconciliations (**31 min/day** of manual workarounds).

### 🅱️ Variant (4 Depots)

**B3 · Shift Handoff Wizard** running directly on the existing live route and compliance API feed (3-screen clickable workflow):

1. **Dispatch Board Entry:** Shift changeover stage with proportional fleet-composition bar (cleared / critical holds / advisory) and a single primary handoff CTA that locks to `View handoff receipt` post-sign-off.
2. **Exception Triage & Sign-Off Workbench:**
   - Auto-populated 18-route snapshot with cleared routes collapsed
   - Exception-only ledger requiring an action note (≥8 chars) and a **Carry Over / Escalate** decision per critical hold
   - **Audit Guard** blocking verbal resolution of unverified compliance/POD holds
   - Stale-sync (>15 min) warning state
   - Roster-preselected Shift B lead
3. **Signed Handoff Record (Waybill Receipt):** One-way async sign-off generating an immutable timestamped audit seal, recorded exception decisions, and append-only post-sign-off addenda (no live 2-way chat required).

### 🔒 Held Constant (Isolation Check)

B3 runs standalone on the existing compliance API feed — both Control and Variant depots run the exact same:

- Dispatch Board version
- Existing compliance UI
- Driver mobile app
- Manager Financial Reporting module
- CS support cadence
- Shift schedules

Holding **B1 (One-Click Compliance UI)** and **B5 (Step Progress)** out of the 28-day test isolates B3's standalone handoff impact cleanly; B1 and B5 bundle into full rollout once B3 clears the gate to cut upstream compliance time (**14.6 min → ≤7.0 min**).

---

## 💡 Hypothesis

> **I believe that** B3 · Shift Handoff Wizard (exception-only async 3-step handoff with Audit Guard)
> **for** Fleet Coordinators at regional logistics fleets
> **will result in** completing shift handoffs inside RouteLogic instead of WhatsApp and phone calls,
> **as measured by** lifting Shift Handoff completion rate past the **≥50% viability floor (+19 pts)** toward our **≥65% GA scale target** within **28 days** (4 weekly cycles) across **8 depots (≥328 shifts)**.
> **We will protect** Compliance audit record completeness (**≥99.5%**) and Manager Financial Reporting CSAT (**≥4.3 / 5.0**) throughout the test.

---

## 🚦 Unified Shipping Criteria & Decision Rule (aligned with M3 & M6)

- ✅ **Ship (Proceed to Tier M GA):** Shift Handoff completion reaches **≥65%** (`+34 pts`) with median duration trending toward **≤4.5 min** at p < 0.05 (cluster-adjusted) **AND** Compliance audit completeness stays **≥99.5%** **AND** Manager Financial Reporting CSAT stays **≥4.3 / 5.0** after 28 days.

- 🔁 **Iterate:** Statistically significant lift landing **50%–64%** (`+19 to +33 pts`), **OR** high Dispatch Board CTA clicks (`>70%`) paired with `>35%` Screen 2 (Exception Triage) drop-off — refine Audit Guard copy, quick-note chips, or stale-sync (`>15 min`) latency before GA.

- ❌ **Kill / Pivot:** Completion stays **<50%** after Day 28 (exact match to M3 kill gate), **OR** either guardrail breaches its floor (`<99.5%` audit completeness or `<4.3` Manager CSAT) — halt rollout and pivot to fixing upstream driver capture reliability (`B11` / `B6`) first.

> 🚫 **No peeking rule:** Primary readout is locked to **Day 28** (end of Week 4). Only automated guardrail circuit-breakers (audit completeness `<99.5%` or critical sync outage) are monitored continuously.
