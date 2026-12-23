# Competitors and Review Evidence

Sources are linked in [SOURCES.md](SOURCES.md).

## Competitor Map (`MARKET_AND_UPGRADE_RESEARCH.md` §1 & Play Store Search)

| Product | Positioning / Scale | Strengths | Common 1★–3★ Complaints / Gaps |
| --- | --- | --- | --- |
| **Hydro Coach** [S2, S3] | Top Android benchmark | Health Connect, Samsung Health, Wear OS, shift-work schedules, 7-day insights | Free tier shows ads; paywalls coffee/tea & custom hydration factors |
| **WaterMinder** [S2, S3] | Multi-device / Wear OS | Body-fill visual, weight/climate calculator, Wear OS & widgets | Free tier limited with ads; `~$15/yr` subscription |
| **Waterllama** [S2] | **iOS only** design benchmark | 150+ beverages with Hydration Index, 140+ animal fills, challenges | **Not on Android**; `~$10/yr` or lifetime |
| **Plant Nanny** [S2] | Gamified virtual pet | Cute greenhouse motivation loop | Heavy ads + `~$70/yr` subscription; ADHD/clutter fatigue |
| **Water Goose** [S2] | Privacy minimalist | Zero accounts, zero ads, 13 drink types, BHI factors | `~$9.99` one-time unlock |

## Top 1★–3★ Category Review Failure Themes (`MARKET_AND_UPGRADE_RESEARCH.md` §2)

1. **Paywalled Basics:** Locking coffee/tea logging, entry editing, or home-screen widgets behind subscriptions.
2. **Intrusive Ads Breaking 1-Tap Habit:** Full-screen interstitials firing after logging a glass.
3. **Silent Missed Notifications (OEM Battery Killers):** Xiaomi/Samsung/OnePlus/Vivo killing alarms (directly addressed by Aqua's `CheckRemindersScreen`).
4. **Rigid / Inflated Goals & History Loss:** Arbitrary 4L+ targets without formula transparency and lost history on phone change (solved by `GoalEstimatorSheet` formula transparency + JSON/CSV backup).
5. **Punishing Streaks:** Wiping 30-day streaks after one rest/sick day (solved by Aqua's rest-day streak protection).
