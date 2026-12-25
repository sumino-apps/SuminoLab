# Documented Product Baseline: Offline Video Auto-Captions & SRT Studio

## 1. V1 Core Scope (100% On-Device, Zero Login, `$0` Server Cost)
1. **Video Picker & Audio Demux:** Pick video via Android Photo Picker (`PickVisualMedia` — zero `READ_MEDIA_VIDEO` Play policy trouble!), extract 16kHz mono PCM audio locally via `MediaExtractor`/`MediaCodec`.
2. **On-Device Whisper Transcription (`whisper.cpp`):** On-demand Q5 `Tiny`/`Base` model download with token-level timestamps (`--max-len` / word-level splitting) into 2–4 word short-form caption chunks.
3. **Interactive Caption Timeline & Style Studio:** Edit words, merge/split timing chunks, drag caption position (`9:16` / `16:9` / `1:1` safe-zone overlay guides), choose font, outline, pill box, and word-highlight animations.
4. **Hardware Media3 Burn-In & `.srt` Export:** Render crisp burned-in MP4 via `Media3 Transformer` (`OverlayEffect` / `BitmapOverlay` synced to presentation timestamps) + instant `.srt` / `.vtt` file export for YouTube/Premiere.

## 2. Deliberately Excluded from V1
- AI avatars, cloud video dubbing, or automated server translation (*Blink* subscription bloat).
