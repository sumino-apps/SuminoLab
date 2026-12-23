# Dependency, Future Scope and Roadmap

Strategic assessment based on `D:\GPSLandAreaMeasure` Markdown docs; application source code was not directly inspected.

## Platform, Policy & Technical Dependencies

| Layer | Dependency and possible failure | Business impact | Response |
| --- | --- | --- | --- |
| **Location & FGS (`WalkTrackingService`)** | `ACCESS_FINE_LOCATION` + `FOREGROUND_SERVICE_LOCATION` mandatory Play Console enforcement (Jan 27, 2027) | Store warning/rejection if Console forms & demo video aren't submitted | Code items `6/6` done (`15 Dec 2026`); submit `3/3` Play Console forms + demo video |
| **Billing Manifest Hygiene** | `com.android.vending.BILLING` declared without active IAP products | Play review confusion & missed ad-free revenue | Wire `BillingClient` Ad-Free IAP or remove `BILLING` until ready |
| **Google Maps & Geocoding** | Cache-only offline maps; `GeocodeRepositoryImpl` sends coords to `maps.googleapis.com` online | Blank rural map tiles; Data Safety mismatch if copy claims "100% offline" | Privacy copy aligned (`15 Dec 2026`); build guided pre-cache/MBTiles flow in P1 |

## Prioritized Roadmap (`MARKET_RESEARCH_AND_GAPS.md`)

- **P0 (Immediate):** Resolve `BILLING` wiring vs. manifest removal; submit Play Console `ACCESS_FINE_LOCATION` + `FOREGROUND_SERVICE_LOCATION` + Data Safety declarations; verify `v1.4.75.28` on real devices.
- **P1 (High-ROI Upgrades):** Compound regional units (`X Bigha Y Biswa`), pure-Kotlin CSV & ASCII DXF export, and guided map pre-cache / offline tile overlay.
- **P2–P3 (Pro Expansion):** Polygon exclusion holes (ponds/buildings), slope-corrected surface area, and external Bluetooth GNSS (NMEA) bridge—gated behind 90-day retention & Ad-Free conversion data.
