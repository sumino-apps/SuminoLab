# GPS Location Save: Go / No-Go & Investment Decision

> **Context:** `com.sumino.gpscoordinates.savecurrentlocation.gpssave` (`D:\Coordinate-Saver`, `v1.2.42.76` / `versionCode = 7`, also listed as *GPS Save: Find My Car & Map*) is an already-built offline-first Jetpack Compose utility (`:app-compose`, SQLCipher + AES-GCM encrypted local media, 10 languages, `.gpsbak` ZIP backup) combining **5 distinct tools**: Coordinate Saver (`DD/DDM/DMS/UTM/Plus Code`), Find My Car (Parking Meter Timer + 360° Compass Radar), Multi-Point Measure & Polygon Area (plus road routing), Foreground Route Logger (`RouteRecordingService`, GPX/KML/CSV), and Glance Quick-Save Widget / QS Tile. Monetizes via AdMob Next-Gen + Unity Ads fallback (with UMP) and a single Lifetime Pro IAP (`lifetime_gps_save_sumino`).

---

## 1. Go / No-Go Decision

**Verdict: Strong Conditional GO (Standalone Utility Product) — Fix Home feature discoverability (`PRODUCT_UX_GAP_BLUEPRINT.md`) and `UI-POLISH-TRACKER.md` P0s first; put ZERO paid-marketing money in until 90-day unit economics pass.**

- **Why GO:** Zero third-party social/API dependency; all-in-one depth that beats single-purpose apps (*My GPS Coordinates*, *ParKing*, *GPS Fields Area Measure*, *BasicAirData*) with modern Material 3 UX, encrypted local storage, 10 languages, and a fair **Lifetime Pro** model (`lifetime_gps_save_sumino`) instead of predatory monthly subscriptions.
- **Why Conditional:** Per `PRODUCT_UX_GAP_BLUEPRINT.md`, users opening the app currently miss **Find My Car, Polygon Area Measure, Compass Radar, and Quick-Save Widget** because they are buried 2–4 taps deep behind technical `"Coords / Route / Save"` labels—causing first-time users to mistake it for a basic lat/lng viewer. Also, `UI-POLISH-TRACKER.md` flags dark-mode brand-flip (`#0B57D0` → `#FFB74D`), missing `values-night`, Pro CTA contrast fail, and an unfinished `UpdateAvailableActivity` placeholder.

---

## 2. Pros & Cons

### Pros
- **5-in-1 offline privacy utility:** Coordinate Saver + Find My Car + Area/Distance Measure + Foreground GPX/KML Route Logger + Glance Widget in one Material 3 app (`SQLCipher` + `AES-GCM` + `.gpsbak` backup).
- **Solves top 1★–3★ competitor complaints:** Mitigates cold-start GPS jumps (`LocationHelper` + `GpsDriftFilter`), data loss on phone switch (`.gpsbak` portable ZIP), hard-to-copy coordinates (1-tap Copy/Share), and subscription resentment (fair Lifetime Pro IAP).
- **10-language runtime switching:** Instant per-app locale switching across 10 languages without activity recreate.

### Cons
- **Feature discoverability & mental-model gap:** `MeasureActivity` has zero entry point from `HomeScreen`; `Parking` meter timer and `CompassRadarDialog` are hidden behind Edit/Map sub-flows; `QuickSaveWidget` has zero in-app discovery prompt.
- **UI/Engineering polish items (`UI-POLISH-TRACKER.md`, `ENGINEERING-TRACKER.md`):** Dark-mode white launch flash (`values-night` missing), Gold `#F59E0B` + White Pro button failing WCAG 4.5:1 contrast, Home bottom-sheet crowding on `360×720` screens (`250.dp` peek), `HomeViewModel` (`1,276` lines) holding `Bitmap` state handoffs, and unused `RoadsApi`.
- **Play Policy surface:** `RouteRecordingService` (`foregroundServiceType="location"`) + `ACCESS_FINE_LOCATION` + AdMob/Unity Data Safety must remain verified before updates.

---

## 3. Competitor Research Summary

| Niche / Competitor | Strengths | Common User Complaints / Gaps |
| --- | --- | --- |
| **My GPS Coordinates / Save Location GPS / Pinny** | MGRS, photo+GPS, CSV export, 1-click save, multi-stop itinerary | Dated XML/Holo UIs, steep technical learning curve, or data loss on reinstall |
| **ParKing / Find My Parked Car** | 1-tap "Park Here", offline compass radar, parking meter countdown | Limited to parking only; intrusive ad interruptions |
| **GPS Fields Area Measure** | Walk-perimeter boundary mode, Undo button, local land units | Aggressive mid-pin interstitial ads, expensive recurring subscriptions |
| **BasicAirData / Organic Maps / Tracklia** | Offline GPX/KML logging, elevation charts, OSM offline tiles | Technical UI; lacks everyday parking timer, coordinate formats, or area measure |
| **Google Maps** | Pre-installed, easy pin drop | Poor UTM/DMS/DDM/Plus Code support, no CSV/GPX/KML export, no polygon area, no parking radar, heavy tracking |

---

## 4. Investment Decision (Should You Put Time & Money Into It?)

**Short Answer: Complete the 3-phase UX/Discoverability & Polish pass (`PRODUCT_UX_GAP_BLUEPRINT.md`) first, pull 90-day Play Console metrics, and put ZERO paid-marketing money in until LTV > CAC passes.**

1. **Phase 1–3 Product Polish (High ROI, Zero New SDKs):** Surface `Measure` + `1-tap Park Car` + `Compass Radar` + `Widget Discovery` on Home/Saved/Settings; fix `values-night` + Pro CTA contrast + `UpdateAvailableActivity` placeholder; clean `HomeViewModel` bitmap state (`E1`).
2. **Pull 90-Day Baseline:** Measure DAU/MAU, D1/D7/D30 retention, feature adoption (Coords vs Parking vs Measure vs Route), AdMob/Unity eCPM by country, and `lifetime_gps_save_sumino` conversion/refunds.
3. **High-Impact Next Features (Only After Baseline):** Add **MGRS** format, **Live GPS Drop Corner** inside `MeasureScreen`, and **Bigha/Marla/Guntha** regional units to convert surveyors and agricultural users.
