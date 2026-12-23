# Documented Product Baseline

This baseline reconciles Markdown specs from `D:\Live-Location-Sharing` (`docs/01_PRODUCT_REQUIREMENTS_DOCUMENT.md`, `02_TECHNICAL_ARCHITECTURE_AND_SPECS.md`, `03_DATA_MODELS_AND_SYNC_SCHEMA.md`, `04_PERMISSIONS_PRIVACY_AND_PLAY_COMPLIANCE.md`). Application source code was **not** inspected in this workspace.

## Specified Architecture & Core Capabilities

| Subsystem | Spec Evidence | Engineering & Product Scope |
| --- | --- | --- |
| **Live Telemetry & Smoothing** | `02_TECHNICAL_ARCHITECTURE_AND_SPECS.md` | `FusedLocationProviderClient`, `KalmanLocationFilter`, `BatteryAwareThrottler` (30s stationary → 1s charging), 120Hz Slerp map marker smoothing |
| **Typed Foreground Service** | `02_TECHNICAL_ARCHITECTURE_AND_SPECS.md` | `LocationSharingService` (`foregroundServiceType="location"`) with Pause/Stop notification controls |
| **Hardware Geofencing** | `02_TECHNICAL_ARCHITECTURE_AND_SPECS.md` | Android `GeofencingClient` (`ENTER`/`EXIT` transitions at low power during Doze) |
| **Cross-Platform WebViewer** | `01_PRD`, `02_TECH_SPECS` | Encrypted WebSocket / Firebase Realtime DB + tokenized WebGL MapLibre/Mapbox browser links with auto-revocation |
| **Safety, SOS & Privacy** | `01_PRD`, `04_COMPLIANCE` | 3s Emergency SOS countdown + SMS/dispatch card, Neighborhood Ghost Mode (500m Gaussian offset), Room offline buffer, locale auto-units (`mph`/`km/h`) |
| **Compliance Posture** | `04_COMPLIANCE` | Zero third-party ads/brokers, TLS 1.3/WSS, in-app + web deletion portal (`CCPA`/`GDPR`), two-step location disclosure |

## Open Verification Items

- Confirm whether backend WebSocket/Firebase Realtime DB and WebViewer Gateway (`track.beaconlive.app`) are built and costed.
- Validate `ACCESS_BACKGROUND_LOCATION` vs. foreground-only scoping for Geofences in Google Play review.
