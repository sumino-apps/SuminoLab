# Dependency and Roadmap: Audio Toolkit – All-in-One Audio Tools

## 1. Technical, Licensing & Play Policy Dependencies
- **Media & Licensing Caution:** Prefer Android native `MediaCodec` + `Media3 Transformer` + `SonicAudioProcessor` + clean MIT/BSD/Apache PCM libraries (`minimp3`/decode, `Oboe`, etc.) wherever possible before touching FFmpeg! If bundling **FFmpeg**, perform a strict **LGPL vs. GPL license audit** (avoid GPL-only modules like `x264` unless open-sourcing, follow LGPL dynamic `.so` rules) and compile with **NDK r26b/r27+** (`-Wl,-z,max-page-size=16384`) for mandatory **16KB alignment**.
- **Permissions & Storage:** `RECORD_AUDIO`, `FOREGROUND_SERVICE_MICROPHONE`, `POST_NOTIFICATIONS` (Android 13+); use **SAF (`OPEN_DOCUMENT`) / Photo Picker** (for video-to-audio!) instead of requesting `READ_MEDIA_VIDEO` or `MANAGE_EXTERNAL_STORAGE`.

## 2. Phased Roadmap
1. **Phase 1 (License-Clean Audio Core MVP — 5 Weeks):** Recorder + FGS + waveform markers, `AudioRecord`/`MediaCodec` trim/split/silence-crop/normalize, video-to-audio (`PickVisualMedia` + `MediaExtractor`), format converter, ringtone exporter.
2. **Phase 2 (Recipes, Denoise & Pro — 3 Weeks):** Voice-Note Rescue (`Before/After` preview), Share-Size Optimizer, Reusable Audio Recipes, Batch Queue, Play Billing Pro.
3. **Phase 3 (Optional V2 On-Demand ML):** Downloadable offline STT or RAM-gated vocal separation after V1 stability and 16KB checks pass.
