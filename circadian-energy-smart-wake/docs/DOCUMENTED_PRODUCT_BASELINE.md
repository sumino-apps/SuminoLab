# Documented Product Baseline: Circadian Energy, Caffeine Cutoff & Smart Wake Studio

## 1. V1 Core Scope (100% Offline, `$0` Server Cost)
1. **Core Alarm Engine (`USE_EXACT_ALARM` Eligible Primary Feature):**
   - Weekday/weekend schedules, progressive fade-in volume ramp, gentle vibration precursor, optional light-math/shake wake check, and `20-min` / `90-min` Power Nap shortcuts.
2. **Circadian Alertness & Sleep-Debt Timeline:**
   - Pure Kotlin circadian + homeostatic model generating daily Deep Focus Peak, Afternoon Dip, and Recommended Sleep Window from logged sleep/wake times.
3. **Caffeine & Stimulant Cutoff Tracker:**
   - Presets for Espresso, Drip Coffee, Chai, Matcha, and Energy Drink (`mg`) with live half-life curve showing remaining `mg` at target bedtime.
4. **On-Device Procedural Soundscape Synthesizer:**
   - Real-time `AudioTrack` / DSP noise generator (Brown, Pink, Warm Rain, Wind) with auto sleep-fade timer.
5. **Glance Widget + OEM Reliability Diagnostics:**
   - Live energy-window widget + clear 1-tap OEM battery exemption checker and test-alarm verifier.

## 2. Deliberately Excluded from V1
- Continuous overnight bedroom audio recording/cloud snoring servers (avoids battery drain, mic privacy panic, and backend cost).
- Clinical sleep-apnea diagnosis or medical treatment claims.
- Mandatory account sign-up.
