# Documented Product Baseline: Musician Slow-Downer, Pitch Shifter & A-B Loop Studio

## 1. V1 Core Scope (100% Offline, `$0` Server Cost)
1. **Real-Time Pitch-Preserved Audio Engine:** Speed `0.25x–2.0x` independent of Pitch (`-12..+12` semitones + `-50..+50` cents fine tuning) via `Media3 SonicAudioProcessor` / `SoundTouch` with low-latency seek.
2. **Precision Waveform & Named Loop Banks:** Pinch-to-zoom waveform display, tap `A` / `B` on the fly, `+/- 50ms` fine nudge buttons, save unlimited named sections per song in Room, and 1-tap Loop Step-Up Speed Ramp (`+2%/+5%` per loop).
3. **Practice Toolkit:** Count-in pre-roll (`1–2` bars before loop restarts), Tap Tempo BPM estimator, Multi-Band Parametric EQ (isolate vocal/bass/guitar frequencies), and Left/Right Channel Pan/Center-Cancel toggle.
4. **Media3 Background & Pedal/Key Controls:** Background audio playback (`FOREGROUND_SERVICE_MEDIA_PLAYBACK`), lock-screen transport, and Bluetooth pedal / keyboard shortcut mapping (Play/Pause, Jump to Loop A, Slower/Faster).
5. **Slowed/Transposed Track Export (Pro):** Render pitch-shifted or slowed practice `.wav`/`.m4a` clips offline for sharing with bandmates + Google Drive SAF preset backup.

## 2. Deliberately Excluded from V1
- On-device neural stem separation (`4 GB+` RAM requirement and large model bloat) and Spotify/DRM streaming integrations.
