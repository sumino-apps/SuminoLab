# Documented Product Baseline

This baseline reconciles Markdown documents from `D:\GPSLandAreaMeasure` (`README.md`, `docs/MARKET_RESEARCH_AND_GAPS.md`, `PROJECT_AUDIT_REPORT.md`, `LOCATION_PERMISSION_AUDIT_AND_ROADMAP.md`) for version `1.4.75.28` (`versionCode = 8`). Application source code was **not** directly inspected in this workspace.

## Documented Existing Capabilities

| Subsystem | Documentary evidence | Research treatment |
| --- | --- | --- |
| **Hybrid Geodesy Engine & 4 Modes** | `MARKET_RESEARCH_AND_GAPS.md` §2.3 | `AREA` (pin, crosshair, 0.5m D-Pad nudge, DD/DMS, exact edge lock), `GPS_WALK`, `DISTANCE`, `CIRCLE` (72-vertex GIS expansion); planar `<150m` + spherical excess `≥150m` |
| **GPS Walk Foreground Service** | `LOCATION_PERMISSION_AUDIT_AND_ROADMAP.md`, `README.md` (`15 Dec 2026`) | `WalkTrackingService` (`FOREGROUND_SERVICE_TYPE_LOCATION`), `ServiceCompat.startForeground`, `1–5m` displacement & `10–25m` accuracy filters, 15m auto-pause, `GpsWalkDisclosureDialog`, Precise-location enforcement |
| **Parcel Subdivision & Valuation** | `MARKET_RESEARCH_AND_GAPS.md`, `README.md` | Sutherland-Hodgman 2–8 equal/custom shares, 23 area + 17 distance units, 9 state Bigha presets, 9 currencies + stamp duty (Lakhs/Crores) |
| **Surveyor Tools, GIS & PDF** | `MARKET_RESEARCH_AND_GAPS.md`, `README.md` | Compass + 2D spirit level, 40-unit + Bigha converter, GNSS skyplot & NMEA console, KML 2.2 / GeoJSON import & export, vector PDF certificates, SAF JSON backup |
| **UI, Localization & Ads** | `README.md`, `PROJECT_AUDIT_REPORT.md` | Clean Architecture + Retained Master Stage (`TextureView` map), 11 locales (incl. Arabic RTL), AdMob Next-Gen (`1.5.0`) + UMP consent + Firebase Remote Config |

## Documented Gaps & Pending Items

- **P0 Billing Mismatch:** `com.android.vending.BILLING` + `billing:9.1.0` are declared without an active `BillingClient` / Ad-Free purchase flow (`MARKET_RESEARCH_AND_GAPS.md` §4.2).
- **P0 Play Console Forms:** `0/3` Play Console submissions (`ACCESS_FINE_LOCATION` justification, `FOREGROUND_SERVICE_LOCATION` + demo video, Data Safety) pending (`LOCATION_PERMISSION_AUDIT_AND_ROADMAP.md`).
- **P1/P2 Feature Gaps:** Cache-only Offline Maps, missing CSV/DXF/SHP/GPX export, single-ring polygons (no exclusion holes), decimal-only Bigha display (no compound `X Bigha Y Biswa`), no 3D slope area, no external Bluetooth GNSS.
