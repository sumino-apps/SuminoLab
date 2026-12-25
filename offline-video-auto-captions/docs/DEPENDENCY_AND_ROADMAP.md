# Dependency and Roadmap: Offline Video Auto-Captions & SRT Studio

## 1. Technical & Play Policy Dependencies
- **Native & Video Stack:** `whisper.cpp` (`2–5 MB` `.so`, compiled with NDK r26b/r27+ `-Wl,-z,max-page-size=16384` for mandatory **16KB alignment**), `androidx.media3:media3-transformer` + `media3-effect` (`OverlayEffect` / timed text bitmaps), `MediaExtractor` -> 16kHz PCM resampling, Android Photo Picker (`PickVisualMedia`).
- **Play Policy Advantage:** Using `PickVisualMedia` avoids `READ_MEDIA_VIDEO` Play Store declaration rejection risk completely! Verify 16KB native alignment and foreground notification (`FOREGROUND_SERVICE_MEDIA_PROCESSING` / `WorkManager`) for long exports.

## 2. Phased Roadmap
1. **Phase 1 (Audio-to-Whisper & Media3 Burn-In Spike — 2–3 Weeks):** Extract 16kHz PCM from MP4, run `whisper.cpp` Q5 Tiny/Base with word/phrase timing, render synchronized subtitle overlay through `Media3 Transformer` cleanly on a 60s 1080p video.
2. **Phase 2 (Creator Editor MVP — 4 Weeks):** Tap-to-edit word timeline, safe-zone `9:16` guides, free standard + `.srt` export, on-demand model downloader.
3. **Phase 3 (Kinetic Pro Templates — 3 Weeks):** Word-highlight animation engine, custom fonts/brand kits, 4K export, Play Billing.
