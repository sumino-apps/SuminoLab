# Documented Product Baseline: Screen Posture & Eye Guard

## 1. V1 Core Scope (100% Offline, `$0` Server Cost)
1. **Active-Screen 20-20-20 Timer:** Tracks continuous unlocked usage intervals via `SCREEN_ON`/`SCREEN_OFF` listeners and triggers gentle eyes-free haptic + audio cues.
2. **60-Second Mobility & Eye Relief Library:** Illustrated Compose Canvas animations + countdown pacers for Neck Release, Wrist/Thumb Relief, Shoulder Opener, and Blink/Palming Rest.
3. **Low-Power Tilt Angle Nudge:** Uses device accelerometer/gravity sensor locally during active reading to flag sustained downward neck angles (`<35°`).
4. **Optional On-Demand Camera Posture Check:** User-triggered front-camera ML Kit Face/Head pitch check (`0` photos stored, instant RAM-only feedback).
5. **Work/Study/Gaming Modes + Quick Settings Tile:** Preset interval profiles (`20m Eyes`, `45m Desk Stretch`) + ambient evening screen tint reminder + daily break-consistency chart.

## 2. Deliberately Excluded from V1
- Invasive `AccessibilityService` usage-spying or aggressive lock-out overlays (prevents Play Policy friction and user frustration).
- Fake "blue-light medical cure" claims or mandatory login accounts.
