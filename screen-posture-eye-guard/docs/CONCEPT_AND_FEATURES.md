# Concept & Feature Possibilities: Screen Posture, 20-20-20 Eye & Desk Mobility Guard

## 1. Core Real-Life Problem & Concept
People aged `13–45` spend more hours staring downward at smartphones and laptops than sleeping—causing chronic "tech neck," dry irritated eyes, tension headaches, wrist strain, and stiff lower backs. Generic countdown timers get swiped away because they lack context or practical relief guidance.

**Core Concept:** An offline-first **Anti-Screen-Fatigue Body Guard** that detects active phone usage streaks or desk work blocks, triggers smart **20-20-20 eye relaxation cues**, offers an optional **on-device posture angle check** (zero photos saved), and guides users through `60-second` eyes-free neck, shoulder, and wrist mobility resets (`$0` server dependency).

## 2. What Can Be Included in the App (Feature Scope)

### Core Offline V1 Modules
1. **Smart Active-Screen Break Engine:** Counts continuous unlocked screen-on time (pausing automatically when the phone screen turns off—never firing useless alarms while the phone sits in a pocket).
2. **20-20-20 Eye Relief & Blink Flow:** Subtle, non-jarring break overlay or notification with a `20-second` distance-gaze countdown, eye-rolling/palming audio+haptic cues so users don't even have to stare at the screen during the break.
3. **60-Second Guided Desk & Mobile Resets:** Illustrated minimal vector animations + haptic timers targeting **Tech-Neck Release**, **Wrist & Thumb Tendon Stretch**, and **Upper-Back Posture Openers**.
4. **Private On-Device Posture Tilt Coach:** Uses device accelerometer tilt angle (during reading) plus optional on-demand front-camera ML Kit head/face pitch check—running purely in RAM with zero image capture or storage.
5. **Daily Strain & Break Score:** Clean local summary tracking unbroken screen marathon streaks vs. completed micro-breaks.

### Unlimited Expansion Roadmap (Still Offline-First)
- **Session Modes (`Study` / `Coding` / `Gaming` / `Late-Night Reading`):** Tailored break intervals, warm evening screen tint/dimmer integration, and silent haptic mode.
- **Quick Settings Tile & Desk Companion Mode:** Tap once when sitting at a laptop so the phone sits beside the monitor as a minimalist ambient posture & break pacer.
- **Adaptive Break Pacing:** Learns which time of day (`4 PM–10 PM`) eye strain spikes and shifts stretch suggestions automatically.

## 3. Technical & Server Discipline
- **Server / Cloud Dependency:** None (`$0` backend). Local Room session history + `BroadcastReceiver` screen-on/off awareness + Compose Canvas vector stretches + optional ML Kit Face Detection pitch angle (strictly local, prominent camera prompt only if enabled).
