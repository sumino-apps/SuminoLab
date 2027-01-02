# Concept & Feature Possibilities: Circadian Energy, Caffeine Cutoff & Smart Wake Studio

## 1. Core Real-Life Problem & Concept
Millions of people aged `13–45` sleep poorly, hit an unexpected afternoon energy crash, drink coffee or tea too late in the day, and wake up groggy to harsh alarms. Most calendars track tasks, not biological energy.

**Core Concept:** An offline-first daily energy and sleep-timing companion running pure circadian math and procedural audio DSP directly on-device (`$0` server cost). It maps the user's daily alertness peaks and dips, computes an exact caffeine cutoff countdown, supports power-nap presets, and wakes the user gently with procedural fade-in audio.

## 2. What Can Be Included in the App (Feature Scope)

### Core Offline V1 Modules
1. **Circadian Energy Curve:** Visual timeline showing today's Deep Focus peak, afternoon dip, wind-down window, and cumulative sleep-debt gauge from simple local sleep/wake logging.
2. **Caffeine & Stimulant Cutoff Timer:** One-tap logging for espresso, filter coffee, chai, matcha, or energy drinks (`mg` presets) with a live half-life decay curve showing when stimulants clear before bedtime.
3. **Smart Gentle Wake & Power-Nap Studio:** Progressive volume-ramp alarms with optional wake-up challenge (light math or shake) plus `20-min` Power Nap and `90-min` Recovery cycle presets.
4. **Procedural Soundscape Synthesizer (Kotlin DSP):** Real-time on-device brown noise, pink noise, rain, and wind synthesis using mathematical noise shaping—keeping APK size small with zero audio streaming servers.
5. **Glance Home-Screen Widget & Quiet Reminders:** Instant read of `"Peak Focus Window"`, `"Caffeine Cutoff In..."`, and `"Recommended Bedtime"` on the home screen.

### Unlimited Expansion Roadmap (Still Offline-First)
- **Jet-Lag & Shift Transition Planner:** Step-by-step light exposure and meal/sleep shift schedule for travelers or changing work schedules.
- **Health Connect Passive Sync:** Optional local read of sleep duration from watches/fitness bands without uploading data to any external server.
- **Evening Wind-Down Breathing Pacer:** Haptic + visual `4-7-8` and box-breathing timer paired with screen warm-dimmer cues.
- **Weekly Sleep-Debt & Focus Correlation:** Local Room analytics showing which bedtime/cutoff patterns produce the highest self-reported morning energy.

## 3. Technical & Server Discipline
- **Server / Cloud Dependency:** None (`$0` backend). Local `Room` + `DataStore` + optional user-triggered Google Drive SAF JSON backup.
- **Key Kotlin & Android Stack:** Compose Material 3 Canvas curves, Kotlin audio DSP (`AudioTrack` / `Oboe`), `AlarmManager` exact wake scheduling (`USE_EXACT_ALARM` / `SCHEDULE_EXACT_ALARM` policy check required), Glance widgets.
