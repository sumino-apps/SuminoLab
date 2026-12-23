# Documented Product Baseline

This baseline reconciles Markdown documents from `D:\Gps-Camera-Sumino` (`README.md`, `AGENTS.md`, `docs/MARKET_RESEARCH_AND_GAPS.md`, `LOCATION_PERMISSION_POLICY_SETUP.md`, `.claude/todo/PREMIUM_FEATURES_TODO.md`, and `.claude/todo/CAMERA_FEATURES_TODO.md`). Application source code was **not** directly inspected in this workspace.

## Documented Existing Capabilities

| Capability | Documentary evidence | Research treatment |
| --- | --- | --- |
| **Live GPS Photo Capture & 25 Templates** | `AGENTS.md`, `README.md`, `MARKET_RESEARCH_AND_GAPS.md` | Core workflow (`Template0`–`Template23`, `TEMPLATE_10_1`); RAW (DNG) + JPEG + `_original` backup |
| **Offline + Online Geocoding & Map Snapshots** | `AGENTS.md`, `README.md`, `MARKET_RESEARCH_AND_GAPS.md` | 20m/24h cache in `GeocodeRepositoryImpl`; LiteMode `GoogleMap` snapshots with 4s watchdog |
| **Bulk Photo Stamping (W1a)** | `README.md` (`02 Oct 2026`), `PREMIUM_FEATURES_TODO.md` | `[x]` Done (shared location, per-photo EXIF date, soft gate at 3 free); device testing pending |
| **PDF "Site Report" Export (W2)** | `README.md` (`02 Oct 2026`), `PREMIUM_FEATURES_TODO.md` | `[>]` In progress; saves to Documents folder |
| **Gallery, EXIF Editor, Cropper & 11+ Locales** | `README.md` (`24 Oct`, `12 July 2026`), `MARKET_RESEARCH_AND_GAPS.md` | 3-column grid gallery, EXIF editor, custom logo cropper, per-app language support |
| **Pro Camera Controls & Lens Presets (C3)** | `README.md` (`11–13 July 2026`), `CAMERA_FEATURES_TODO.md` | Manual ISO/shutter/focus, histogram, burst, `0.5x/1x/2x` lens presets; kept free |
| **Activity-Scoped Foreground Location** | `LOCATION_PERMISSION_POLICY_SETUP.md`, `README.md` (`15 Dec 2026`) | `ON_RESUME` → `ON_PAUSE` only; approximate location support + feature-scoped checks added |
| **Play Billing & `:core:ads` Waterfall** | `README.md` (`30 Oct`, `15 Dec 2026`), `AGENTS.md` | Subscriptions + lifetime (`BillingManager`), GMA Next-Gen + Unity (Yandex removed), UMP consent |

## Documented Gaps & Unbuilt Items

- **Interactive Map Gallery (P0 Listing Mismatch):** Store listing (`28 March 2026`) advertises an interactive map-pin gallery, but `GalleryScreen.kt` only has a 3-column grid.
- **Video GPS Stamp (F1 + A1, P0):** `MediaRepositoryImpl.saveVideo()` does not burn the GPS/address/map stamp into recorded video yet.
- **Weather, Altitude & Speed on Stamps (P0/A2):** Shown in viewfinder (`GpsStatusRow`), not yet rendered on `Template0`–`Template23`.
- **Tamper-Resistant Proof Mode (V1 / P0):** No NTP network-synced time or `Location.isMock()` anti-fake-GPS badge yet.
- **Unbuilt Premium Backlog:** W1b (per-photo EXIF GPS bulk stamp), W3 (Projects/job sites), W4/W5 (Custom stamp builder & fields), V2 (Attendance), V3 (4K/60 & unlimited video), BK1 (Brand kit), UTM/MGRS/Plus Code on stamps, QR codes, CSV/KMZ export.
- **Third-Party SDK Posture:** Unity Ads is still documented in `:core:ads` if aiming for a strict Google/Firebase-only "No data shared with third parties" Data Safety posture.
