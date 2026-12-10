# PRD & Prototype Sprint

> **Module 4 · Lab 2.** Scenario 2: **RouteLogic Velocity** (B2B · Risk: Usability).
> Deepens the top "Now" feature from [`roadmap-prd-prototype.md`](roadmap-prd-prototype.md): **B3 · Shift Handoff Wizard** ([PRD](https://justynaszczepankowska.github.io/pm-final-project/04-roadmap/prd.html) · [Live Prototype](https://justynaszczepankowska.github.io/pm-final-project/04-roadmap/prototype.html)).

## Responses

- **The "Now" feature I'm scoping (name + one-line core description):** **B3 · Shift Handoff Wizard** — an exception-only, async 3-step handoff flow that pulls all 18 active routes from live route and compliance feeds so Fleet Coordinators complete end-of-shift handoffs in under 4.5 minutes with an immutable audit record.
- **My finalized Must-Haves (after overriding the AI):**
  1. **Auto-populated shift snapshot:** pulls all 18 routes, cleared compliance status, and open holds automatically from live route and existing compliance API feeds (zero re-keying; standalone during Weeks 1–4 A/B, pairs with B1 post-gate).
  2. **Exception triage with Safety Guard:** critical holds require an action note (≥8 chars) and a Carry Over to Shift B or Escalate to Depot Ops Lead decision; unverified compliance/POD holds cannot be marked resolved verbally.
  3. **Roster-preselected async sign-off and immutable audit waybill:** pre-selects the rostered Shift B lead (with off-shift override logging), locks a timestamped audit record immediately without waiting for Shift B to log in, and queues Shift B's 14:00 banner.
  4. **Guided 3-step flow with live inline validation:** Dispatch Board → Exception Triage → Signed Handoff Record, with clickable error jump links and append-only post-sign-off addenda.
- **What I demoted from Must → Should/Won't, and why:** Demoted **live 2-way incoming coordinator acceptance & chat** and **AI-written narrative shift summaries** to Won't. Shift changeovers rarely overlap cleanly, so waiting for Shift B to accept blocks completion and pushes coordinators back to WhatsApp; AI-generated summaries risk hallucinating compliance clearances and weaken the ≥99.5% audit completeness guardrail.
- **One thing my PRD makes explicit that a vague brief would have missed:** The **Safety Guard and async audit contract**: unverified cold-chain and offline POD holds cannot be marked resolved verbally (Carry Over or Escalate only), sign-off locks an immutable timestamped audit record without waiting for Shift B to log in, and post-sign-off updates can only append as timestamped addenda rather than editing the original record.
- **Where the prototype revealed a gap in my PRD logic (what I updated):** Building and interactively testing the prototype exposed 3 real logic gaps that we fed back into the PRD:
  1. *Resolution authority vs. Safety Guard:* FR-3 originally allowed closing items before sign-off while the Safety Guard forbade clearing unverified compliance holds — updated to remove "Resolved before sign-off" on unverified compliance/POD holds (Carry Over or Escalate only).
  2. *Stale compliance sync trust boundary (>15 min lag):* PRD required a stale warning without specifying whether stale feeds invalidate auto-clearance — updated to switch cleared routes from green "Auto-verified" to amber "Last verified 22m ago" and stamp an immutable stale-sync warning onto the audit waybill and plain-text recap.
  3. *Post-sign-off lifecycle & 1-click happy path:* PRD omitted post-sign-off Screen 1 lock behavior (allowing an audit overwrite) and conflicted on 0-exception 1-click sign-off vs. incoming lead selection — updated to lock Screen 1 into "View handoff receipt" after sign-off and pre-select the rostered Shift B lead (Maya Lin) with an off-shift override group.
- **My shareable prototype URL:** [https://justynaszczepankowska.github.io/pm-final-project/04-roadmap/prototype.html](https://justynaszczepankowska.github.io/pm-final-project/04-roadmap/prototype.html)

## Simplified PRD Summary (B3 · Shift Handoff Wizard)

- **Target persona:** Fleet Coordinators (paired with Delivery Drivers running 40+ stops/day).
- **Primary success metrics:** Shift handoff completion **31% → ≥65%** across ≥328 pilot shifts (8 depots / 6 regional fleets, 4-week cluster A/B inside the 6-week pilot charter; kill `<50%`); median handoff duration **11.3 min → ≤4.5 min**.
- **Guardrail metrics:** Compliance audit completeness **≥99.5%** (zero unverified holds closed verbally); Manager Financial Reporting CSAT **≥4.3 / 5.0** (baseline 4.5).
- **Interactive test scenarios in prototype:**
  - **3 exceptions (default):** 15 auto-verified routes collapsed, 2 critical holds (RT-112 temp log, RT-119 offline POD) with Audit Guard, 1 compact optional advisory (RT-125 ETA slip).
  - **All clear (0 exceptions):** 18/18 cleared with pre-selected Shift B lead for 1-click async sign-off.
  - **Stale sync (22m lag):** amber stale banners, auto-clearance paused, stale-sync badge stamped onto the locked waybill and copied recap.
