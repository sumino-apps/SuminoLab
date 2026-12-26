# Documented Product Baseline: Video Toolkit – All-in-One Video Tools

## 1. Owner Specification Summary (`Video Toolkit` 3-Page Brief)
- **Navigation:** `Home`, `Tools`, `Projects`, `Queue`, `History`.
- **Full Spec Modules:** Compressor (presets, target MB, batch), Converter (MP4/MOV/MKV/WebM/GIF/audio extract), Quick Editor (trim/split/crop/speed/audio mix), Creator Tools (aspect ratios/thumbnails/subtitles burn), Privacy & Cleanup (face/region blur, duplicate/large video finder, safe sharing), Processing Workspace (reusable workflows, sample preview, low-storage guard).

## 2. Recommended License-Clean & Policy-Safe V1 Scope (`Media3`-Only)
- **Keep in V1 (Pure Android `Media3 Transformer` + `PickVisualMedia`):**
  - Target-Size Video Compressor (H.264/HEVC presets + 5-sec preview + side-by-side quality comparison).
  - MP4 Trim / Cut / Split / Mute / Audio Extract (`M4A/AAC/WAV`) + Aspect-Ratio Resize/Blur Background.
  - Background-Safe `WorkManager` / `FOREGROUND_SERVICE_MEDIA_PROCESSING` Batch Queue + Reusable Export Recipes.
  - On-Device Face/Manual Region Privacy Blur (`OverlayEffect`/MediaPipe/ML Kit) + Safe Share Preview.
- **Cut from V1:** Broad gallery duplicate/large-video scanning (`READ_MEDIA_VIDEO` Play rejection risk), Stickers/Full *InShot* timeline bloat, and arbitrary MKV/AVI FFmpeg codecs unless strictly LGPL-verified & 16KB-aligned later.
