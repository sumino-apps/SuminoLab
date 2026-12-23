# Documented Product Baseline

This baseline reconciles Markdown documents from `D:\Gps-Photo-Timestamp-Sumino` (`README.md`, `CHANGELOG.md` through `15 Dec 2026`, `PERFORMANCE_OPTIMIZATION_ROADMAP.md`, `.agents/claude_memory/privacy-copy-constraints.md`, `store-listing/store listing - 24 Mar 2026.md`). Application source code was **not** directly inspected in this workspace.

## Documented Existing Capabilities (`:app-compose` `v2.10.04.02+`)

| Subsystem | Documentary evidence | Research treatment |
| --- | --- | --- |
| **Live GPS Camera & 30+ Templates** | `CHANGELOG.md` (`04 Oct`, `18 Oct`), `store listing` | Custom templates, dual save (stamped + high-res original), project/site folders, selectable geocoder modes, smart Pro camera tools (palm gestures, smile capture, face blur) |
| **Field Survey PDF & Background Stamping** | `CHANGELOG.md` (`29 Sep 2026`) | `PhotoStampingWorker` background stamping + multi-page **Field Survey & PDF Report Generator** |
| **Photos-on-Map Gallery & Saved Places** | `CHANGELOG.md` (`08 Sep`, `29 Sep`, `15 Dec`) | Interactive map pin clustering, location history playback, Scoped Storage EXIF reads, categorized Saved Places |
| **Sensors Status Hub & More Tools** | `CHANGELOG.md` (`08 Sep`, `29 Sep 2026`) | Real-time GNSS/Magnetometer/Gyro/Accel/Barometer diagnostics; Spirit Level, GPS Radar, Sun & Moon, Rangefinder, Speedometer, Altimeter, `DD/DMS/UTM/MGRS/Geohash` Converter, Measure Tool |
| **Permissions, Localization & Ads** | `CHANGELOG.md` (`24 Oct`, `22 Nov`, `15 Dec`) | 9 languages w/ per-app locale, Precise & Approximate location gating, UMP consent aligned with analytics, AdMob + Unity (Yandex removed), App Open, Rewarded unlocks, Lifetime Pro |

## Documented Risks & Verification Items (`privacy-copy-constraints.md` & `PERFORMANCE_OPTIMIZATION_ROADMAP.md`)

1. **Privacy & Listing Copy Mismatch (`privacy-copy-constraints.md`):** `store listing - 24 Mar 2026.md` claims *"Works offline without internet connection"*, whereas `GeocodeRepositoryImpl` falls back to online `GeocoderApi`, and `:app-compose` includes Firebase Analytics/Crashlytics/Remote Config/Messaging, AdMob + Unity + Meta mediation, and `AD_ID`.
2. **Performance Optimization Items (`PERFORMANCE_OPTIMIZATION_ROADMAP.md`):** Verify `MyApplication.onCreate()` IO offloading, `StateFlow.sample(16.ms)` throttling for 100Hz+ sensors, Coil hardware bitmap cache, Room indices, and CameraX aspect ratio alignment.
3. **Play Console Alignment:** Verify `ACCESS_FINE_LOCATION` declaration, Data Safety (Maps/Geocoder + Firebase + AdMob/Unity/Meta + `AD_ID`), Target SDK, and 16KB `.so` alignment.
