# Market Research, Feature Gaps & Ground Reality: Screen Posture & Eye Guard

## 1. Real-Life User Friction in Existing Eye/Posture Apps
1. **Blind Timers Ignore Real Usage:** Standard 20-minute timers ring while the phone is locked on a table or during calls, driving instant mute/uninstalls.
2. **Staring at the Screen During an "Eye Break":** Showing dense text instructions forces tired eyes to keep focusing on the phone instead of actually looking 20 feet away.
3. **Overlay & Battery Drain Complaints:** Heavy persistent accessibility/overlay listeners drain battery and feel invasive.

## 2. Exploitable Feature Gaps
- **Screen-On Session Intelligence:** Starts break clock only when screen is actively unlocked (`ACTION_USER_PRESENT` / `SCREEN_OFF`), resetting cleanly if user naturally took a break!
- **Eyes-Free Haptic + Voice Cue Breaks:** Gentle double-pulse vibration starts and ends the `20-second` distance gaze so the user looks out a window without staring at the phone.
- **Accelerometer Tilt + On-Demand ML Kit Posture Check:** Detects prolonged steep downward phone tilt ("tech-neck angle") via low-power accelerometer, plus optional zero-storage front-camera posture calibration.
- **60-Second Targeted Mobility Flows:** Concise vector animations for Neck, Upper Back, and Gaming/Typing Wrists.

## 3. Ground Reality Check
- Position honestly as **Ergonomics, Eye Rest & Break Coaching**—never claim medical cure for myopia, dry-eye disease, or cervical spine disorders.
