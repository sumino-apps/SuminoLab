# Dependency, Future Scope and Roadmap

Strategic assessment based on `D:\Live-Location-Sharing\docs\`.

## Platform, Infrastructure & Policy Dependencies

| Layer | Dependency and possible failure | Business impact | Response |
| --- | --- | --- | --- |
| **Background & FGS Location** | `ACCESS_BACKGROUND_LOCATION` + `FOREGROUND_SERVICE_LOCATION` + `POST_NOTIFICATIONS` | **Play Store rejection** if disclosures, demo video, or non-persistent usage fail review | Keep `ACCESS_BACKGROUND_LOCATION` strictly gated behind explicit Geofence setup; show persistent notification with 1-tap Stop |
| **Cloud Backend & WebViewer** | WebSocket/Firebase latency, Mapbox/MapLibre tile bills, server downtime | "Stale location" complaints or negative margins | Adaptive speed throttling, Room offline buffer, and 1-hour free web-link limits |
| **Regulatory (CCPA/GDPR/Play)** | Public web deletion URL, EU server routing, Data Safety accuracy | Legal fines or store removal | Implement in-app + web deletion (`beaconlive.app/privacy/delete`) before launch |

## 30 / 60 / 90-Day Validation Plan

- **Days 1–30:** Validate backend cost per active user and Play Console `ACCESS_BACKGROUND_LOCATION` / `FOREGROUND_SERVICE_LOCATION` policy feasibility.
- **Days 31–60:** Run closed Tier-1 beta (mixed Android + iOS WebViewer families) to measure battery drain, stale-pin rate, and geofence reliability.
- **Days 61–90:** Measure trial-to-Pro conversion and churn before any paid acquisition.
