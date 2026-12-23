# Documented Product Baseline

This baseline reconciles Markdown documents from `D:\Coordinate-Saver` (`README.md`, `docs/DEEP_MARKET_AND_PROJECT_RESEARCH.md`, `docs/PRODUCT_UX_GAP_BLUEPRINT.md`, `playstore-assests/store listing 18 sep 2026.md`) for `:app-compose` (`v1.2.42.76` / `versionCode = 7`). Application source code was **not** directly inspected in this workspace.

## Documented Existing Capabilities (`DEEP_MARKET_AND_PROJECT_RESEARCH.md` §1)

| Domain | Documentary evidence | Research treatment |
| --- | --- | --- |
| **1. Core GPS & Map Pinning** | `DEEP_RESEARCH` §1 | Live telemetry, draggable/manual pin, `parseCoordinates()` + voice search + Room recent searches, Normal/Satellite/Terrain/Hybrid, Traffic/Buildings, 2D/3D 45° tilt, online + offline `DeviceGeocoder` |
| **2. Coordinate Formats** | `DEEP_RESEARCH` §1 | `DD`, `DDM`, `DMS`, `UTM`, `PLUS_CODE` (`DEC_4..6` precision), 1-tap Copy & Share |
| **3. Saved Places & Find My Car** | `DEEP_RESEARCH` §1, `README.md` (`18 Oct`) | List/2-col Grid, 7 categories (`HOME..PARKING..SITE`), SQLCipher + AES-GCM encrypted photos & map snapshots, Parking Meter Timer (`30m–3h`), 360° `CompassRadarDialog` (`≤10m` arrival), marker clustering, batch GPX/KML/CSV export |
| **4. Multi-Point Measure & Routing** | `DEEP_RESEARCH` §1 | `MeasureActivity`: spherical distance, leg bearings, polygon area (ha/acres), Driving/Walking/Cycling road routes (`DirectionsApi`), Planned Routes |
| **5. Offline Route Recording** | `README.md` (`18 Oct`), `DEEP_RESEARCH` | `RouteRecordingService` (`foregroundServiceType="location"`), 6 activity types, pause/resume, waypoints, GPX/KML import, GPX (free) / KML & CSV (Pro) export |
| **6. Zero-Open Quick Save & Backup** | `README.md` (`24 Oct`), `DEEP_RESEARCH` | Glance `QuickSaveWidget`, `QuickSaveTileService`, `.gpsbak` portable ZIP backup (Merge/Replace), 10-language runtime switching, AdMob Next-Gen + Unity + Lifetime Pro (`lifetime_gps_save_sumino`) |

## Documented Product, UX & Technical Gaps (`DEEP_RESEARCH` §4 & `PRODUCT_UX_GAP_BLUEPRINT.md`)

- **P0 Feature Discoverability:** `MeasureActivity`, `ParkingAlarmScheduler`, `CompassRadarDialog`, and `QuickSaveWidget` are buried 2–4 taps deep behind technical `"Coords / Route / Save"` framing.
- **P0 Visual & Polish (`UI-POLISH-TRACKER.md`):** Dark-mode primary flips `#0B57D0` → `#FFB74D`, missing `values-night` causes cold-start white flash, Pro CTA Gold `#F59E0B` + White fails 4.5:1 contrast, `UpdateAvailableActivity` shows placeholder copy.
- **P1 Field/Ergonomic Gaps:** `HomeScreen` `250.dp` sheet peek crowds `360×720` maps; duplicate route controls; `CoordinateBadge` infinite marquee runs off-screen; missing **MGRS**, **Live GPS Drop Corner** in `MeasureScreen`, **Elevation Profile** chart, **Bigha/Marla/Guntha** units, and optional **Bluetooth car-disconnect** parking trigger.
- **P2 Debt:** Unused `RoadsApi` in `:core:network`, `HomeViewModel` (`1,276` lines) holding `Bitmap` state handoffs (`E1`), and `core/encyption/` typo.
