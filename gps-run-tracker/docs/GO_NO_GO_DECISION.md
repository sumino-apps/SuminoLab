# GPS Run Tracker: Go / No-Go & Investment Decision

> **Context:** `D:\GPS-Run-Tracker` is a 100% free, no-account, privacy-first Android run & workout tracker (`:app` + `:core:designsystem`, Room + DataStore, Foreground-only `RunSessionService`, Kalman GPS filtering, Audio Coach, Intervals, Training Plans, Route Builder, Gear Tracking, Run Comparison, Privacy Zones, and optional Health Connect write). Per `IMPLEMENTATION_PLAN.md` (Dec 2026), `:core:designsystem` and nav skeletons are built while domain/data/service/feature screens are planned across Phases P0–P15.

---

## 1. Go / No-Go Decision

**Verdict: Conditional GO (Privacy-First Fitness Niche) — Strong product differentiation ("full depth, zero account, zero paywall"), NO-GO as a direct revenue earner while kept 100% free.**

- **Why GO:** It fills a genuine gap on Google Play: big incumbents either lock core history/route-building behind `$30–$80/yr` paywalls (*Strava*, *Map My Run*, *Runkeeper*) or suffer catastrophic "lost run" sync bugs (*Nike Run Club*), while existing "no-account" privacy trackers are thin (track + basic history only).
- **Why Conditional:** Building Phases P2–P15 (303 artboards, Kalman engine, FGS recovery, BLE HR, Health Connect, intervals, training plans) is a **large engineering commitment** with `$0` direct revenue if there is no Pro tier or monetization—and Play Store requires strict Health Apps + `FOREGROUND_SERVICE_LOCATION` compliance.

---

## 2. Pros & Cons

### Pros
- **Solves top 1★–3★ competitor complaints directly:** GPS drift/phantom distance (`~27%` of low reviews) is countered with Kalman filtering + post-run trim/spike-fix; paywall anger (`~22%`) is eliminated with zero "Pro" locks; lost-run bugs (*Nike Run Club*) are prevented with Room 10-second checkpoints + process-death resume.
- **No server/sync costs & zero account bugs:** Unlike *Runkeeper* (SSO login lockouts) and *Strava* (cloud sync fails), all runs stay local on-device with SAF ZIP backup.
- **Privacy & Policy discipline already mapped:** Foreground-only location (`FOREGROUND_SERVICE_LOCATION`, no `ACCESS_BACKGROUND_LOCATION`), Health Connect write-only (`WRITE_EXERCISE`, `WRITE_EXERCISE_ROUTE`, `WRITE_HEART_RATE`), and privacy zones hiding start/end on share cards.

### Cons
- **High build scope (P0–P15):** Currently only `:core:designsystem` and navigation skeletons exist—the tracking engine, Room DB, 300+ screen states, audio coach, and BLE HR pairing still need to be built.
- **Zero direct revenue:** With no ads and no Pro badge (`$0`), it will not pay back development hours directly unless an optional supporter/Pro tier is added later.
- **Strict Play Policy surface:** Falls under Play's **Health Apps Policy**, **Location FGS** (requires demo video), **Health Connect** per-permission justification, and BLE `BLUETOOTH_SCAN`/`CONNECT`.

---

## 3. Competitor Research Summary

| Competitor | Pricing | Strengths | Common 1★–3★ Complaints / Gaps |
| --- | --- | --- | --- |
| **Strava** | Free + `~$11.99/mo` (`~$79.99/yr`) | Gold-standard social community, segments, analytics | Aggressive paywall shifts (route builder/segments locked), watch sync failures, false vehicle-flagging |
| **Map My Run** | Free (ads) + `~$5.99/mo` (`~$29.99/yr`) | 600+ activity types, routes, challenges | Intrusive ads/upsells, erratic GPS distance bugs, battery drain |
| **ASICS Runkeeper** | Free + `~$9.99/mo` (`~$39.99/yr`) | Beginner-friendly, audio cues, shoe tracker | Workout data corruption during cloud sync, SSO login lockouts |
| **Nike Run Club** | **100% Free** (account required) | Free audio-guided runs & training plans, no ads | Frequent "lost run" save failures after long runs, Wear OS sync glitches |
| **Small privacy trackers** | Free, no account | Local-only privacy | Thin depth (no plans, intervals, gear, audio coach, or run compare) |

---

## 4. Investment Decision (Should You Put Time & Money Into It?)

**Short Answer: Do NOT build all 15 phases blindly at once. Ship a rock-solid P2–P8 core (Engine + Service + Record + Live + Summary + Activities) first, validate 90-day runner retention, and spend ZERO on paid UA.**

1. **Validate the Riskiest Core First (P3–P4):** Prove `<1%` distance error on GPX fixtures and 60-minute screen-off `RunSessionService` survival across process death before building training plans (P11) or BLE/Health Connect (P14).
2. **Play Policy Pre-Check:** Complete Health Apps declaration, `FOREGROUND_SERVICE_LOCATION` demo video, and Google Maps SDK Data Safety disclosure.
3. **Decide Long-Term Economics:** Keep as a 100% free portfolio flagship for ratings/trust, or evaluate an optional non-intrusive supporter/advanced-analytics pack only after D30 retention is proven.
