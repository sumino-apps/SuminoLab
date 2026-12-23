# Documented Product Baseline

This baseline reconciles Markdown documents from `D:\GPS-Run-Tracker` (`docs/IMPLEMENTATION_PLAN.md`, `design/docs/RESEARCH.md`, `design/docs/DATA_POLICY.md`, `design/docs/GAP_AUDIT.md`). Application source code was **not** directly inspected in this workspace.

## Current Build State (`IMPLEMENTATION_PLAN.md`, Dec 2026)

| Component | Current Status | Notes |
| --- | --- | --- |
| **Foundation & `:core:designsystem`** | **Done** | Version catalog, `SuminoLabTheme` tokens, fonts, `MetricText`, `StatTile`, `RunButton`, `FloatingNav`, `MapOverlayControls`, `RunTopBar`, previews |
| **App Skeleton** | **Done** | `MainActivity` / `MainNavHost` skeleton, `SplashNavigation`, `RecordNavigation`, `Outcome`, `AppDispatchers`, `AppConfig` |
| **Domain, Data, Engine, Services & Feature Screens (P2–P15)** | **Planned / Empty** | 14 Room tables (`RunDatabase`), `RunSessionEngine` (Kalman + GPX fixtures), `RunSessionService` FGS, 5 tabs (`Record`, `Activities`, `Training`, `Progress`, `You`), Audio Coach, BLE HR, Health Connect, Glance Widget |

## Planned Core Capabilities (`RESEARCH.md` & `IMPLEMENTATION_PLAN.md`)

- **Tracking & Recovery:** Foreground-only `RunSessionService` (`location|health`), 10-second Room checkpoints, process-death resume dialog (`01_09`), 3% battery auto-save, post-run trim & GPS-spike removal.
- **Workouts & Coaching:** Intervals, planned workouts (auto-matched to runs), audio cues surviving pause/calls/music, Treadmill/Cycle/Walk/Hike modes.
- **Privacy & Export:** Zero account, Privacy Zones (hiding start/end on share cards), GPX import/export, local ZIP backup, optional Health Connect write-only.
