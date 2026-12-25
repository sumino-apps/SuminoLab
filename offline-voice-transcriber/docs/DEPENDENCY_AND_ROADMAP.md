# Dependency and Roadmap: Offline Voice Recorder & AI Transcriber

## 1. Technical & Play Policy Dependencies
- **Native Engine:** `whisper.cpp` (`2–5 MB` `libwhisper.so` + JNI) or `sherpa-onnx` (`15–30 MB` across ABIs); build with **NDK r26b/r27+** using `-Wl,-z,max-page-size=16384` and verify via APK Analyzer for mandatory **16KB memory page alignment**.
- **Memory & Thermal Safety:** Quantized `Tiny` (`~75 MB` raw / `~40 MB` Q5) and `Base` (`~145 MB` raw / `~75 MB` Q5) keep active inference RAM at `150–300 MB`; guard `Small` (`500–800 MB` RAM) behind a device-RAM check (`>=6 GB RAM`).
- **Permissions & Play Policy:** `RECORD_AUDIO`, `FOREGROUND_SERVICE_MICROPHONE` (with clear in-app disclosure & active notification during recording), `POST_NOTIFICATIONS` (Android 13+). Clean Data Safety declaration (audio processed strictly locally).

## 2. Phased Roadmap
1. **Phase 1 (Native Benchmark Spike — 1–2 Weeks):** Compile `whisper.cpp` for `arm64-v8a` with 16KB page flags, benchmark transcription RTF (real-time factor) & peak RAM on a `4 GB` RAM device.
2. **Phase 2 (MVP App — 4 Weeks):** Compose audio recorder + waveform + FGS, on-demand Q5 model downloader, `WorkManager` offline transcriber, Room FTS4 timestamped transcript reader.
3. **Phase 3 (Pro Polish — 2 Weeks):** Batch audio import, SRT/PDF/DOCX export, custom prompt vocabulary hints, Home-Screen quick record widget, Play Billing.
