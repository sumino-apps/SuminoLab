# Documented Product Baseline: Offline Neural TTS Book & Document Reader

## 1. V1 Core Scope (100% On-Device, `$0` Cloud TTS Cost)
1. **Multi-Format Library & Importer:** PDF (`PdfBox-Android` / native text extraction), EPUB, TXT, DOCX, HTML/Share-Sheet web article extraction, and Camera/Gallery ML Kit OCR text import.
2. **On-Device Neural TTS Engine (`sherpa-onnx`):** Streams local quantized neural voices (*Kokoro* / *Piper*) with chunked pre-buffering + system Android TTS fallback for unsupported rare languages.
3. **Smart Document Cleaner:** Toggleable filters to skip headers/footers, page numbers, bracketed citations `[1, 2]`, and URLs while preserving sentence flow.
4. **Audiobook-Grade Playback (`Media3 MediaSession` + `FOREGROUND_SERVICE_MEDIA_PLAYBACK`):** Lock-screen & Bluetooth controls, variable speed (`0.5x–3.5x`) without pitch distortion, sleep timer, and word/sentence auto-scroll highlighting.
5. **Audio Export & Study Notes:** Export chapters as `.mp3`/`.m4a` for offline MP3 players (Pro), bookmark passages, and sync reading positions locally via Google Drive SAF.

## 2. Deliberately Excluded from V1
- Cloud neural voice API subscriptions or celebrity voice cloning (prevents recurring cloud bills and voice-rights legal risk).
