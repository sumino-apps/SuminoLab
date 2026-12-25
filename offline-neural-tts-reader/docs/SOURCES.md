# Sources and Evidence Limits

- **S1 — Play Store Competitor Research (Web Search):** *Speechify* (`10M+`, `~4.3–4.5★`, `$10–$12+/mo` annual billing, aggressive trial/billing complaints), *NaturalReader* (`5M+`, `~4.3★`, strict free premium voice caps, multi-platform confusion, freeze/battery reports), and *@Voice Aloud Reader* (`10M+`, `~4.4–4.5★`, free w/ ads + one-time ad removal, dated UI, steep learning curve, reliance on system TTS).
- **S2 — On-Device Speech Runtime Research (Web Search):** `sherpa-onnx` (`15–30 MB` binary overhead, NDK r26b/r27+ 16KB page-alignment mandate via `-Wl,-z,max-page-size=16384`).
- **Limits:** Pre-build analysis; real-world synthesis latency (`RTF`) and battery consumption over 2-hour audiobook sessions must be benchmarked on mid-range Android devices in Phase 1.
