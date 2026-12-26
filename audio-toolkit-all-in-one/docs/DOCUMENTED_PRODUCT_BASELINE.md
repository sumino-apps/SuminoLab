# Documented Product Baseline: Audio Toolkit – All-in-One Audio Tools

## 1. Owner Specification Summary (`Audio Toolkit` 3-Page Brief)
- **Navigation:** `Home`, `Recorder`, `Tools`, `Projects`, `History`.
- **Modules:** Recorder (pause/resume, waveform, timestamp markers, safe interruption handling), Waveform Editor (trim, cut, split, merge, crop silence, fade, normalize, speed/pitch, track mix, undo/redo), Converter & Compressor (MP3/AAC/M4A/WAV/FLAC/OGG, target size, video-to-audio), Voice Cleanup & Optional Offline STT, Ringtone Maker & ID3 Metadata Editor, Restoration & Optional Source Separation, Reusable Audio Recipes.

## 2. Recommended V1 MVP vs. V2 Phasing
- **Phase 1 MVP (Clean Engine & Fast Ship):**
  - Microphone Recorder (`AudioRecord` + `FOREGROUND_SERVICE_MICROPHONE` + timestamp markers).
  - Waveform Trim / Cut / Split / Merge / Crop Silence + Volume/Fade/Normalize.
  - Format Converter + Share-Size Compressor (`M4A/AAC/WAV/FLAC/OGG`, plus license-verified MP3 if LGPL/MIT clean) + Video-to-Audio Extraction.
  - Voice-Note Rescue 1-tap preset + Ringtone/Notification exporter + Export History.
- **Phase 2 V2 (Heavy Optional Modules):** On-demand downloadable offline STT transcription (`whisper.cpp`) and optional vocal/instrument separation (strictly device-RAM gated + 16KB `.so` verified).
