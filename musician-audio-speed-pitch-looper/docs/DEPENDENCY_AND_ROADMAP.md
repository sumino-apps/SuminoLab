# Dependency and Roadmap: Musician Slow-Downer, Pitch Shifter & A-B Loop Studio

## 1. Technical & Play Policy Dependencies
- **Audio DSP Stack:** Test built-in `androidx.media3.common.audio.SonicAudioProcessor` vs. JNI `SoundTouch` / `Rubber Band` (`NDK r26b/r27+` with `-Wl,-z,max-page-size=16384` if shipping native `.so` files for mandatory **16KB page alignment**).
- **Playback & Storage:** `Media3 ExoPlayer` + `MediaSessionService` (`FOREGROUND_SERVICE_MEDIA_PLAYBACK`), SAF `OPEN_DOCUMENT` audio picker (or `READ_MEDIA_AUDIO` ONLY if scanning local music library—prefer SAF + `READ_MEDIA_AUDIO` strictly with clear audio-player core justification!).
- **Play Policy Compliance:** Pure audio utility—no DRM bypassing, no YouTube ripping.

## 2. Phased Roadmap
1. **Phase 1 (DSP Quality Spike — 2 Weeks):** Compare `SonicAudioProcessor` vs. `Rubber Band` transient crispness at `0.5x` on guitar/piano + verify APK 16KB alignment.
2. **Phase 2 (Practice Studio MVP — 4 Weeks):** Zoomable waveform, `A-B` nudge looper, Room song/loop library, Speed Auto-Ramp Trainer, EQ & Tap BPM.
3. **Phase 3 (Pro & Pedal Polish — 2 Weeks):** Offline `.m4a`/`.wav` render export, BT pedal key mapping, Drive SAF backup, One-Time Pro Billing.
