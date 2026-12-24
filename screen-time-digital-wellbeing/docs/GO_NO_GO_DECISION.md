# Screen Time & Digital Wellbeing: Go / No-Go & Investment Decision

> **Context:** Pre-build concept for an Android **Screen Time & Digital Wellbeing** app. No code or UI has been built yet.

## 1. Go / No-Go Decision
**Verdict: Conditional GO (High Demand, Strict Play Policy Gate) — Worth building ONLY if you pass Google Play's strict Accessibility Service policy AND offer *Shorts/Reels-only blocking* + *anti-bypass Strict Mode* (since basic Screen Time is already built into Android's free Digital Wellbeing).**

- **Why GO:** Zero server cost (`$0`), strong repeat focus demand (*AppBlock* `10M+`, *StayFree*, *Opal*), and stock Android Digital Wellbeing lacks **Reels/Shorts-only blocking**, **pause/mindful breathing friction**, and **Strict anti-bypass locks**.
- **Why Conditional:** Google Play **strictly audits AccessibilityService API** (`BIND_ACCESSIBILITY_SERVICE`) and **Device Admin** permissions. One unclear disclosure or unapproved background monitoring claim causes immediate Play Store rejection or ban!

## 2. Pros & Cons
- **Pros:** `$0` cloud/API cost, high student & Tier-1 focus willingness to pay (`$3–$10/mo` or Lifetime), clear pain point (doomscrolling Reels/Shorts).
- **Cons:** Stock Android Digital Wellbeing is free; **Accessibility API policy review is notoriously strict**; determined users bypass blockers via Safe Mode, Settings force-stop, or OEM battery kills (leading to 1-star "easy to bypass" reviews).

## 3. Market Features: What Works vs. What Is Useless Bloat
- **What Works:** **Reels/Shorts/Explore-only blocker** (lets users keep Instagram/YouTube DMs & search while blocking endless feeds), **Mindful Pause / Breathing delay** ("Wait 5 seconds before opening"), **Strict Mode** (PIN/delay before editing limits), and **Schedules** (Work/Sleep/Study profiles).
- **What Is Useless Bloat:** Just re-displaying Android's built-in screen-time pie chart (users already have Digital Wellbeing in Settings), fake "dopamine detox points", and intrusive banner/interstitial ads inside a focus app.

## 4. Investment Decision
**Prototype the AccessibilityService + UsageStats foreground detector and Play Store prominent disclosure first.** Do NOT invest in full UI until you confirm the Accessibility API justification meets Google Play's exact 2026 rules.
