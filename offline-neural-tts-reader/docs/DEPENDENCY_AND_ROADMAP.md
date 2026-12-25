# Dependency and Roadmap: Offline Neural TTS Book & Document Reader

## 1. Technical & Play Policy Dependencies
- **Native Engine:** `sherpa-onnx` (`15–30 MB` binary footprint; split ABIs via Android App Bundle `arm64-v8a` focus) compiled with **NDK r26b/r27+** (`-Wl,-z,max-page-size=16384`) for mandatory **16KB page alignment**.
- **Media & Background Audio:** `androidx.media3:media3-session` + `FOREGROUND_SERVICE_MEDIA_PLAYBACK` + `POST_NOTIFICATIONS` (Android 13+), plus `AudioManager` focus handling (pause on calls/navigation).
- **Document & OCR Parsing:** `PdfBox-Android` / `Readium` (EPUB) + ML Kit Text Recognition (on-device OCR). Use SAF (`OPEN_DOCUMENT`)—zero broad storage permissions required.

## 2. Phased Roadmap
1. **Phase 1 (Neural Audio Spike — 2 Weeks):** Integrate `sherpa-onnx` with *Piper*/*Kokoro* voice, verify `<0.4` real-time factor, smooth chunked streaming in `AudioTrack`, and APK Analyzer 16KB check.
2. **Phase 2 (Reader MVP — 5 Weeks):** Material 3 PDF/EPUB/Article importer, smart header/footnote cleaner, sentence/word highlight UI, `Media3` lock-screen/BT controls, sleep timer.
3. **Phase 3 (Pro & OCR — 2 Weeks):** On-demand multi-voice manager, CameraX/ML Kit scanned-page read-aloud, `.m4a` audiobook export, Play Billing One-Time Pro.
