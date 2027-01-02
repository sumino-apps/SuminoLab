# Documented Product Baseline: Offline AI Document & Note Utility

## 1. V1 Core Scope (100% On-Device, `$0` Cloud Inference Cost)
1. **Smart Device Probe & Resumable Model Manager:** Detects available RAM/storage, recommends 1 tested `1B–3B` `.litertlm` model, and supports Wi-Fi-only resumable download + 1-tap delete.
2. **1-Tap Action Recipes:** Pre-configured prompt templates (*Summarize*, *Key Bullets*, *Rewrite Tone*, *Grammar Check*, *Action Items*, *Simplify*) plus custom recipe builder.
3. **Document Import & Chunked Processing:** Imports `.pdf`, `.txt`, `.md` via Android SAF (`OpenDocument`) + Share-Intent receiver (`"Summarize with..."` from any app!).
4. **Streamed Results + Side-by-Side Diff:** Token-streamed output off the main thread with instant Stop/Cancel button, thermal/memory safety guard, and copy/export to Markdown or PDF.
5. **History Vault (Local Room):** Save processed summaries and Q&A sessions locally with zero cloud telemetry.

## 2. Deliberately Excluded from V1
- Image generation, voice cloning, or NSFW/roleplay character marketplaces.
- Manual Hugging Face raw GGUF browsing or developer API server mode.
- Cloud fallback accounts (keep the privacy promise 100% clean and air-gapped during inference).
