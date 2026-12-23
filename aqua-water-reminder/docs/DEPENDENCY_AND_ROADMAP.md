# Dependency, Future Scope and Roadmap

Strategic assessment based on `D:\Aqua-Water-Reminder` Markdown docs; application source code was not directly inspected.

## Platform, Policy & Technical Dependencies

| Layer | Dependency and possible failure | Business impact | Response |
| --- | --- | --- | --- |
| **OEM Background & Exact Alarms** | Xiaomi/Samsung/OnePlus/Vivo battery killers silencing `AlarmManager` reminders | Missed reminders → churn & 1-star reviews | `CheckRemindersScreen` (`ReminderHealthChecker`) + optional `SCHEDULE_EXACT_ALARM` w/ graceful inexact fallback |
| **Play Health Apps & Medical Disclaimer** | Goal Estimator or future Health Connect (`READ/WRITE_HYDRATION`) falls under Health Apps Policy | Store rejection if medical claims or unused scopes appear | Keep medical disclaimer prominent (`store listing 10 Dec`); keep Goal Estimator weight ephemeral (never stored) |
| **Play Listing & Telemetry Alignment** | Inactive ads/billing SDKs + consent-gated Firebase Analytics/Crashlytics vs. "no ads" copy | Play Data Safety / badge mismatch | Remove/reconcile inactive SDK declarations before release; declare consent-gated Crashlytics/Analytics accurately |
| **Glance Widget & Room v2** | Widget refresh races & schema upgrades | Stale widgets or wiped user history | Resolved (`18 Dec 2026` WorkManager fix + `MIGRATION_1_2` + `exportSchema = true`) |

## 30 / 60 / 90-Day Validation Plan

- **Pre-Launch (`P2-8`):** Finish unit/migration tests + R8 release verification, and align Play Console listing badges & Data Safety.
- **Days 1–30:** Launch V2 cleanly; track D1/D7/D14/D30 retention, reminder reliability, and widget/QS-tile engagement.
- **Days 31–60:** Optimize ASO keywords (*water reminder*, *hydration tracker*, *no ads water tracker*) and gather user feedback on Health Connect demand.
- **Days 61–90:** Decide whether to keep 100% free or introduce an optional `$4.99–$9.99` Supporter/Pro pack (with Health Connect / extra themes) based on retention data.
