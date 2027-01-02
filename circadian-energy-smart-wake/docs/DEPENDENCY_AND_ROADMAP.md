# Dependency & Roadmap: Circadian Energy, Caffeine Cutoff & Smart Wake

## 1. Technical & Google Play Policy Dependencies
- **Exact Alarm Policy (`USE_EXACT_ALARM` vs `SCHEDULE_EXACT_ALARM`):**
  - Google Play permits `USE_EXACT_ALARM` *exclusively* for apps whose primary user-facing core functionality is an Alarm Clock, Timer, or Calendar. Because this product is fundamentally a **Smart Wake Alarm & Power-Nap Clock**, make the Alarm screen and scheduling core primary in the manifest, store listing, and app flow to pass Play Console review cleanly.
- **OEM Battery Killers & Full-Screen Intent:**
  - Android 14+ restricts `USE_FULL_SCREEN_INTENT` to calling and alarm apps (must verify Play Console Alarms qualification); implement `NotificationManager.canUseFullScreenIntent()` prompt flow + OEM battery optimization checker.
- **Health & Wellness Accuracy Policy:**
  - Declare clearly in Data Safety (`no data shared, local storage`) and UI copy that circadian energy curves are lifestyle estimates, not medical diagnostics.
- **Target SDK & 16KB Alignment:** Target latest Android API (`35+`), pure Kotlin DSP avoids heavy native `.so` alignment pitfalls (if using `Oboe`, verify NDK r27+ 16KB page flags).

## 2. Phased Roadmap
1. **Phase 1 (Alarm & DSP Spike):** Verify `USE_EXACT_ALARM` + `FullScreenIntent` lock-screen wake across Pixel, Samsung, and Xiaomi + procedural Kotlin `AudioTrack` loop-free noise generator.
2. **Phase 2 (MVP Build):** Material 3 Alarm/Nap hub, Circadian curve Canvas card, Caffeine Cutoff engine, Glance widget, OEM Readiness diagnostic screen.
3. **Phase 3 (Pro & Growth):** Custom mixed soundscapes, Jet-Lag / Shift planner, optional Health Connect local sleep import, Play Billing (`Lifetime` + `Annual`).
