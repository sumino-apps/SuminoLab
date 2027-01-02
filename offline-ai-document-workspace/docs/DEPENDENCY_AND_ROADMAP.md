# Dependency & Roadmap: Offline AI Document & Note Utility

## 1. Technical & Google Play Policy Dependencies
- **Hardware & Memory Guardrails:** Check `ActivityManager.MemoryInfo` before download and inference; enforce graceful GPU-to-CPU fallback on single-thread dispatcher off the main thread.
- **16KB Native Alignment:** Verify `com.google.ai.edge.litertlm:litertlm-android` native `.so` libraries pass Play's mandatory **16KB page alignment** check inside the release AAB.
- **Model Licensing & Play AI Policy:** Confirm Apache-2.0 / commercial-friendly open model licenses (`Gemma`, `Qwen`, `Phi` terms), include AI-generated content disclaimer & `"Report issue"` feedback link, and declare network downloads transparently in Data Safety.
- **Permissions Footprint:** Zero dangerous runtime permissions (`SAF` + `Share Intent` + foreground resumable download notification).

## 2. Phased Roadmap
1. **Phase 1 (On-Device Spike — 1 Week):** Integrate `LiteRT-LM` Kotlin API on CPU/GPU, test `1B–3B` `.litertlm` model load/stream latency, peak RAM, thermal behavior, and 16KB alignment on mid-range hardware.
2. **Phase 2 (MVP Utility App — 3 Weeks):** Hardware probe, Wi-Fi resumable downloader, 1-tap recipes, SAF PDF/TXT import, chunked processing, and Share-Intent hook.
3. **Phase 3 (Diff, Export & Billing — 1–2 Weeks):** Side-by-side rewrite diff, custom recipe builder, Markdown/PDF export, One-Time Pro Billing.
