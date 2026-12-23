# Dependency, Future Scope and Roadmap

Strategic assessment based on `D:\ScriptTake` Markdown docs; application source code was not directly inspected.

## Platform, Policy & Technical Dependencies (`PRODUCTION_AND_MARKET_UPGRADE_AUDIT.md`)

| Layer | Dependency and possible failure | Business impact | Response |
| --- | --- | --- | --- |
| **Play Photo & Video Policy (`READ_MEDIA_VIDEO`)** | Audit flagged `READ_MEDIA_VIDEO` + `tools:ignore="PhotoAndVideoPolicy"` in Manifest | **Play Store rejection** | Remove `READ_MEDIA_VIDEO`; use `PickMultipleVisualMedia` (System Photo Picker) exclusively |
| **Manifest & Backup Hygiene** | Unused `POST_NOTIFICATIONS`; empty `backup_rules.xml` restoring broken `TakeEntity` URIs; unused `billing-ktx` / `AdMob` vs Data Safety | Policy warnings or broken restored takes | Strip unused permissions, fix `backup_rules.xml`, align Data Safety with `google-services.json` / AdMob |
| **Long-Script GPU / Mirror Bugs** | `CompositingStrategy.Offscreen` exceeding `GL_MAX_TEXTURE_SIZE` (`SCR-48`); vertical mirror guide mismatch (`SCR-16`) | Crashes on 10k–50k word scripts or broken mirror-rig filming | Clip fade to viewport bounds; fix flipped guide Y-math |
| **CameraX & Media3 Hardware Quirks** | 4K/60fps availability, BT mic SCO latency, thermal throttling | Dropped frames or silent audio | Already mitigated with `CameraCapabilitiesProbe`, `AudioLevelMeter`, thermal notices |

## 30 / 60 / 90-Day Validation Plan

- **Pre-Launch (P0/P1 Gate):** Verify all P0 Manifest/Policy items (`READ_MEDIA_VIDEO`, `POST_NOTIFICATIONS`, `backup_rules.xml`, Data Safety) and P1 (`SCR-16`, `SCR-48`) fixes are active on the release branch.
- **Days 1–30 (Baseline):** Launch V1 100% free; pull D1/D7/D30 retention, crash-free rate, and country mix.
- **Days 31–60 (Differentiation):** Build **offline on-device Voice-Follow Scroll** and localize into **Hindi + top 8–10 creator languages**.
- **Days 61–90 (Monetization Gate):** Introduce V2 Pro (`$29.99/yr` / `$59.99` Lifetime per `pro.md`) only after retention and Voice-Follow accuracy pass real-device benchmarks.
