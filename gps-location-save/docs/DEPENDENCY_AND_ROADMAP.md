# Dependency, Future Scope and Roadmap

Strategic assessment based on `D:\Coordinate-Saver` Markdown docs; application source code was not directly inspected.

## Platform, Privacy & Technical Dependencies

| Layer | Dependency and possible failure | Business impact | Response |
| --- | --- | --- | --- |
| **Foreground Route Service (`RouteRecordingService`)** | `foregroundServiceType="location"` + `ACCESS_FINE_LOCATION` | Play Store rejection if FGS declaration/demo video or disclosures mismatch | Verify Play Console FGS + Location declarations and `POST_NOTIFICATIONS` |
| **Google Maps, Geocoding & Directions** | No downloadable offline OSM vector tiles; `DirectionsApi` & `GeocoderApi` need network | Blank off-grid map tiles; Data Safety mismatch if claiming "100% offline" | Clearly frame Compass Radar + Offline GPS + GPX/DeviceGeocoder as zero-data tools; declare Maps/Geocoding/Routes in Play listing (`playstore-assests/` listing Markdown) |
| **SQLCipher + AES-GCM + `.gpsbak`** | Encrypted local storage + `UpdateAvailableActivity` placeholder | Data loss on uninstall if `.gpsbak` isn't discovered; placeholder activity leak | Surface `.gpsbak` backup clearly; remove/finish `UpdateAvailableActivity` |
| **Unity Ads vs. Data Safety** | Unity Ads fallback SDK shares Ad ID/IP with Unity Technologies | Requires accurate "Shared with third parties" Data Safety disclosure | Ensure Play Console Data Safety matches AdMob + Unity SDKs |

## 30 / 60 / 90-Day Validation Plan (`PRODUCT_UX_GAP_BLUEPRINT.md` §5)

- **Days 1–30 (Discoverability & P0 Polish):** Surface `Measure`, `1-tap Park Car`, `Compass Radar` on cards, and `Widget/Tile` discovery in Settings; fix `W1/W2` dark-mode brand blue, `values-night`, Pro CTA contrast, `UpdateAvailableActivity`, and `E1` bitmap state handoffs.
- **Days 31–60 (Human Copy & Ergonomics):** Roll out 10-language goal-oriented Onboarding/Empty States, shrink Home sheet peek (`<60%` height), and pull 90-day cohort/conversion data.
- **Days 61–90 (Field/Survey Expansion Gate):** If retention & Lifetime Pro conversion justify it, add **Live GPS Drop Corner** in `MeasureScreen`, **MGRS** format, **Bigha/Marla/Guntha** units, and **Elevation Profile** charts.
