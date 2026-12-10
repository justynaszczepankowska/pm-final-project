# Competitive Analysis & Journey Map

> **Module 2 · Lab 2 — ★ Deliverable 2.** Repo file `02-discovery/competitive-and-journey.md` — part of your submission.
> Do the lab in the **Module 2 · Exercise 2 Guide** (linked from the Module 2 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Competitive Analysis & Journey Map** slide of your Module 6 final deck. Builds on your `ai-synthesis.md` and your Module 1 `problem-hook.md`.

## 👤 User Problem Framing

**Role — Who are you solving for?**  
Frontline regional delivery driver running **40+ stops per shift** on Android mobile devices (`UXR-01`, `UXR-03`, `UXR-11`, `UXR-12`).

**Goal — What is this user ultimately trying to achieve?**  
Complete every stop on time and capture clean proof-of-delivery **one-handed**, so dispatch and customers stay updated without extra admin work.

**Friction — The main barrier (moment of misery) stopping them**  
Standing at a doorstep in the rain tapping through **3 buried screens** (`BUG-2055`, `BUG-2079`), while these failures break trust mid-shift:

- **>40-stop Android crashes** (`BUG-2031`)
- **Blank offline routes** (`BUG-2050`)
- **~35% silent POD photo failures** (`BUG-2061`)
- **8–15 min reroute lag** (`BUG-2044`)

**External tools the user is forced to use**

- Printed paper route manifests
- Morning phone screenshots of the stop list
- WhatsApp group chats with dispatch
- Personal phone calls
- Mental or handwritten notes for closed roads and loading docks

**The process — The 3–5 manual steps they take**

1. **Prep a backup:** Screenshot the morning stop list on depot Wi-Fi and grab a printed paper manifest before leaving (`UXR-06`, `UXR-12`).
2. **Monitor WhatsApp:** Watch the WhatsApp group between stops for live reroutes instead of waiting 8–15 min for RouteLogic (`UXR-02`, `BUG-2044`).
3. **Work around the app:** Text dispatch on WhatsApp or cross off stops on paper at the doorstep whenever 3-screen bloat, offline blanks, or crashes interrupt the shift (`UXR-01`, `UXR-03`, `UXR-06`).
4. **Recover lost data:** Retake POD photos up to 3x, or spend 20 minutes on the phone reconstructing lost stops and confirming deliveries (`UXR-03`, `UXR-07`, `BUG-2061`).

**Core frustration — Where the process feels most "broken"**  
**Mid-shift trust collapse:** Standing in the rain holding a package, or losing remaining stops after a crash or dead zone, forces drivers to drop RouteLogic and run daily deliveries over WhatsApp, paper, and phone calls.

**The evidence — A quote or behavior from the research**

> "I'm standing in the rain holding a package and it takes 3 screens to mark it delivered. Half the time I just text my dispatcher." — `UXR-01`

- **5 of 7** focus-group drivers carry paper manifests (`UXR-12`)
- Dispatchers call WhatsApp **"the real system"** (`UXR-02`)
- Frontline usage sits at **~5%** (`UXR-04`), putting enterprise renewals at risk (`UXR-10`)

- ## 🛣️ Future-State Journey Summary (Strip & Accelerate)

### 1. Shift Start — Depot Launch

- **User Action → Benefit:** Tap pinned `Start Route` once → Full 40+ stop manifest caches offline automatically.
- **Internal State:** *Calm and prepared* — trusts the phone will hold the entire route through dead zones.
- **Pain Point Addressed:** Surfaces `Start Route` from buried menus (`BUG-2079`, `UXR-11`) and prevents blank offline stop lists (`BUG-2050`, `UXR-06`, `UXR-12`).

### 2. En Route — Live Reroutes

- **User Action → Benefit:** Accept instant push reroute in one tap → Route updates with saved dock overrides.
- **Internal State:** *Focused and synced* — stays eyes-on-road without checking chat threads between stops.
- **Pain Point Addressed:** Eliminates 8–15 minute reassignment lag (`BUG-2044`, `UXR-02`) and remembers closed roads and loading docks (`BUG-2068`, `UXR-05`).

### 3. Doorstep — One-Handed Proof

- **User Action → Benefit:** Tap `Mark Delivered` and snap POD → Instant receipt confirms while photo retries in background.
- **Internal State:** *Confident and fast* — finishes doorstep handoff one-handed in seconds, even in rain.
- **Pain Point Addressed:** Replaces 3-screen confirmation clicks (`BUG-2055`, `UXR-01`) and stops ~35% silent POD upload failures (`BUG-2061`, `UXR-07`).

### 4. Shift Close — Verified Handoff

- **User Action → Benefit:** Finish final stop on crash-safe app → Dispatch board and enterprise reports update live.
- **Internal State:** *Relieved and done* — clocks out on time with zero end-of-day reconciliation calls.
- **Pain Point Addressed:** Stops mid-route Android crashes past 40 stops (`BUG-2031`, `UXR-03`) and 20–60 minute dispatch board lag (`BUG-2072`, `UXR-09`, `UXR-10`).

---

## 🏆 3 Competitive Advantages Over Manual Workarounds

1. **Zero double-entry, live audit proof**  
   One doorstep tap updates dispatchers and enterprise compliance reports automatically — WhatsApp texts and paper lists require manual re-keying and leave audit gaps.

2. **Offline resilience past 40 stops**  
   Crash-safe local stop caching and background POD retries survive tunnels and dead zones — morning phone screenshots go stale the instant a dispatcher reroutes a stop.

3. **Frontline speed paired with buyer depth**  
   Drivers only see the 5% daily workflow while ops managers keep the deep admin reporting buyers renew for — neither WhatsApp nor leaner rivals deliver both.

<img width="1248" height="722" alt="Screenshot 2026-12-09 at 14 04 57" src="https://github.com/user-attachments/assets/6859cec0-86b8-48eb-9150-0389acc8eb04" />

