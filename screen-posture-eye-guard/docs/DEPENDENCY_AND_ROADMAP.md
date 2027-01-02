# Dependency & Roadmap: Screen Posture & Eye Guard

## 1. Technical & Google Play Policy Dependencies
- **Background & Overlay Hygiene:** Avoid `AccessibilityService` and avoid mandatory `SYSTEM_ALERT_WINDOW` lockouts. Use `POST_NOTIFICATIONS` + full-screen/heads-up break prompt + gentle haptics (`VibrationEffect`) + optional user-approved overlay mode.
- **Sensor & Camera Policy:** Accelerometer (`SensorManager.TYPE_GRAVITY`) needs zero runtime permission. If user taps optional Camera Posture Check, request `CAMERA` JIT with clear disclosure (*"Analyzes head angle in memory; no photos are ever saved or uploaded"*).
- **Play Health & Wellness Compliance:** Position strictly as general desk/screen break ergonomics; avoid diagnosing eye disease or orthopedic conditions.
- **OEM Battery Resilience:** Schedule active-session reminders only while screen is unlocked + show clear OEM battery exemption helper for Xiaomi/Samsung/OnePlus devices.

## 2. Phased Roadmap
1. **Phase 1 (Screen & Sensor Spike — 1–2 Weeks):** Build `ACTION_SCREEN_ON`/`OFF` session tracker + accelerometer downward-tilt classifier + `20s` eyes-free vibration cue.
2. **Phase 2 (MVP App — 3 Weeks):** Material 3 Break Dashboard, 60-second Canvas stretch guides, Session Mode presets, Quick Tile.
3. **Phase 3 (Pro Features — 1–2 Weeks):** On-demand ML Kit head-pitch calibration, weekly strain analytics, Play Billing.
