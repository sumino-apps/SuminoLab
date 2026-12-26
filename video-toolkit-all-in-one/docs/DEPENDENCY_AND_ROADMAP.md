# Dependency and Roadmap: Video Toolkit – All-in-One Video Tools

## 1. Technical, Licensing & Play Policy Dependencies
- **Core Stack:** Kotlin 2.x, Jetpack Compose (Material 3), `androidx.media3:media3-transformer` + `media3-effect` + `media3-exoplayer` (hardware `MediaCodec`), `WorkManager` + `FOREGROUND_SERVICE_MEDIA_PROCESSING` (for uninterrupted long video jobs), Android Photo Picker (`PickVisualMedia`), SAF.
- **Avoid Traps:**
  - **No `READ_MEDIA_VIDEO`:** Strictly use Photo Picker (`PickVisualMedia`) so Google Play does not reject for broad video gallery access.
  - **No Unaudited FFmpeg in V1:** Prevents LGPL/GPL compliance violations and multi-ABI 16KB alignment breakage (`libavcodec.so` etc.). If adding ML Kit/MediaPipe face tracking for privacy blur, verify 16KB page alignment in APK Analyzer.

## 2. Phased Roadmap
1. **Phase 1 (Hardware Compressor & Trimmer MVP — 4–5 Weeks):** `Media3 Transformer` target-MB compressor + 5-sec preview + before/after player, trim/crop/aspect-ratio/audio-extract, background-safe `WorkManager` queue, low-storage & thermal checks.
2. **Phase 2 (Privacy Blur, Recipes & Pro — 3 Weeks):** Face/manual region blur effect, One-Tap Reusable Recipes, unlimited batch queue, Play Billing Pro.
