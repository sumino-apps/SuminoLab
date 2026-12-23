# Dependency, Future Scope and Roadmap

Strategic assessment based on `D:\Gps-Photo-Timestamp-Sumino` Markdown docs; application source code was not directly inspected.

## Platform, Policy & Technical Dependencies

| Layer | Dependency and possible failure | Business impact | Response |
| --- | --- | --- | --- |
| **Store Copy & Data Safety (`privacy-copy-constraints.md`)** | Store listing claims *"Works offline without internet"* while `GeocoderApi`, Firebase, AdMob/Unity/Meta, and `AD_ID` are active | **Play Store Data Safety rejection** | Remove offline-only/no-data-shared claims; declare Maps/Geocoder, Firebase, and Ad mediation SDKs accurately |
| **Location Permissions & Geocoding** | `ACCESS_FINE_LOCATION` + Approximate fallback (`15 Dec 2026`), indoor GPS lag | Mandatory Play Console `ACCESS_FINE_LOCATION` justification (Jan 27, 2027); 1-star drift reviews | Submit Play Console Location declaration; keep `GeocoderMode` fallback clear |
| **100Hz+ Sensors & Bitmap Memory** | Unthrottled Gyro/Accel/Magnetometer streams + full-res bitmaps | UI jank, battery drain, or OOMs on budget phones | Verify `StateFlow.sample(16.ms)` throttling, Coil hardware bitmaps, and `MyApplication` IO offloading (`PERFORMANCE_OPTIMIZATION_ROADMAP.md`) |

## 30 / 60 / 90-Day Validation Plan

- **Days 1–30 (Compliance & Performance):** Fix Play Store offline-claim copy, verify Data Safety + `ACCESS_FINE_LOCATION` declaration, test `PERFORMANCE_OPTIMIZATION_ROADMAP.md` on budget devices, and pull 90-day baseline metrics.
- **Days 31–60 (Ad Pacing & Feature Usage):** Evaluate App Open / Rewarded ad impact on retention and measure repeat usage of Field Survey PDF Reports & Photos-on-Map.
- **Days 61–90 (Differentiation & Scale):** Test **NTP Network Time + Anti-Mock-GPS flag** (if field/delivery users demand tamper-proof verification) and scale ASO on proven countries.
