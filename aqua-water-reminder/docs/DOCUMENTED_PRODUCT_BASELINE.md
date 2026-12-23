# Documented Product Baseline

This baseline reconciles Markdown documents from `D:\Aqua-Water-Reminder` (`docs/PROJECT_OVERVIEW.md`, `CHANGELOG.md`, `README.md`, `docs/MARKET_AND_UPGRADE_RESEARCH.md`, `docs/TECHNICAL_AUDIT_REPORT.md`, `store-listing/store listing 10 Dec 2026.md`). Application source code was **not** directly inspected in this workspace.

## Documented Existing Capabilities (V2 Complete through `19 Dec 2026`)

| Subsystem | Documentary evidence | Research treatment |
| --- | --- | --- |
| **1-Tap Logging & BHI Drink Types** | `PROJECT_OVERVIEW.md`, `CHANGELOG.md` (`16 Dec`) | Water, coffee, tea, juice, etc. with `countedMl` hydration factors, bottle fractions (`¼`, `½`, `¾`, `Full`), drag-and-drop cups, `ml`/`fl oz` units |
| **Smart Reminder Engine & OEM Diagnostics** | `PROJECT_OVERVIEW.md`, `store listing 10 Dec` | Cross-midnight wake/sleep schedules, reset after drink, skip when on track, stop after goal, slow when ignored, 6 routine reminders, quiet hours, timed pause presets, notification `Log`/`Snooze 30m`/`Off today`, `ReminderHealthChecker` |
| **Zero-App-Open Quick Access** | `PROJECT_OVERVIEW.md`, `CHANGELOG.md` (`18 Dec`) | Glance `WaterWidget` (`2×2` & `4×2` + `WidgetConfigActivity`, WorkManager rendering), Quick Settings Tile (`QuickLogger`), dynamic launcher shortcuts |
| **History, Insights & Goal Estimator** | `PROJECT_OVERVIEW.md`, `CHANGELOG.md` (`16 Dec`) | Week bar chart, month calendar, timing stats, monthly recaps, rest-day streak protection, `GoalEstimatorSheet` (ephemeral weight—never stored), adaptive two-pane tablet UI |
| **Database, Backup & Telemetry** | `PROJECT_OVERVIEW.md`, `TECHNICAL_AUDIT_REPORT.md` | Room v2 (`exportSchema = true`, `MIGRATION_1_2`, composite indexes, soft-delete purge), JSON backup/restore w/ preview, streamed CSV export, consent-gated Firebase Analytics/Crashlytics, `AD_ID` removed |
| **All P0/P1 Audit Fixes** | `TECHNICAL_AUDIT_REPORT.md`, `PROJECT_OVERVIEW.md` A7 | Room migration, cross-midnight `ReminderManager.progress()`, fatal CrashHandler delegation, 20MB SAF backup cap, app-scoped QS tile, IO-thread reset, cancellation race fixes all **Resolved** |

## Open Pre-Release Verification Items

- **P2-8 (`PROJECT_OVERVIEW.md` A7):** Automated test suite expansion + final R8 release verification.
- **Play Console Alignment:** Resolve Play Store header ("Contains ads / IAP") vs. listing copy ("without ads") and inactive ads/billing SDKs (`PROJECT_OVERVIEW.md` A1), plus Firebase Data Safety & Medical Disclaimer.
- **Future Tier-2 Candidates (Unbuilt):** Optional Android Health Connect (`HydrationRecord`) and Wear OS companion (Wear OS currently excluded per `TECHNICAL_AUDIT_REPORT.md`).
