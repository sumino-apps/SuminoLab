# Dependency, Future Scope and Roadmap

Strategic assessment based on `D:\GPS-Run-Tracker` Markdown docs; application source code was not directly inspected.

## Platform, Policy & Technical Dependencies

| Layer | Dependency and possible failure | Business impact | Response |
| --- | --- | --- | --- |
| **Foreground Service (`location|health`)** | OEM battery savers killing `RunSessionService` mid-run; Play Console FGS demo video rejection | Lost runs (top 1-star trigger) or store rejection | Room 10s checkpoints, process-death resume dialog, `01_11` battery optimization guide, FGS video |
| **Google Maps SDK Data Safety** | Even with zero custom servers, Google Maps SDK sends crash/device IDs/IP off-device | Play Data Safety mismatch warning | Declare Maps SDK items per `DATA_POLICY.md` §2.3 |
| **Health Apps Policy & Health Connect** | Fitness + HR falls under Play Health Apps Policy; Health Connect requires per-type justification | Store rejection if medical claims appear | Add fitness/non-medical disclaimer; write-only Health Connect (`WRITE_EXERCISE`, `ROUTE`, `HR`) |
| **BLE HR & Activity Recognition** | `BLUETOOTH_SCAN`/`CONNECT` (API 12+), `ACTIVITY_RECOGNITION` (API 10+), `POST_NOTIFICATIONS` (API 13+) | Permission friction if asked upfront | Request strictly just-in-time (only when pairing HR or starting treadmill/run) |

## Recommended Phased Build Strategy (`IMPLEMENTATION_PLAN.md`)

1. **MVP Core (P0–P8):** Complete design components, app shell, Room/DataStore, pure-Kotlin `RunSessionEngine` (`<1%` GPX error), `RunSessionService` recovery, `Record`, `Live Run`, `Summary`, and `Activities` (history + trim/GPX export).
2. **Startup & Compliance (P9, P15):** Fresh-install permission flows, Play Health Apps + FGS + Maps Data Safety declarations.
3. **Depth Expansion (P10–P14):** Add Audio Coach, Training Plans, Progress PRs, Backup/Restore, BLE HR, Health Connect, and Glance Widget only after MVP core passes real-world 60-min screen-off run tests.
