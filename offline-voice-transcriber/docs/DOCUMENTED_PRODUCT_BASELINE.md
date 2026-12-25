# Documented Product Baseline: Offline Voice Recorder & AI Transcriber

## 1. V1 Core Scope (100% On-Device, Zero Server Cost)
1. **High-Quality Foreground Audio Recorder:** `MediaRecorder` / `AudioRecord` (`FOREGROUND_SERVICE_MICROPHONE`) with live waveform, bookmarking ("Flag key moment"), noise-friendly gain, pause/resume, and quick Home-Screen Record Widget.
2. **On-Device Model Manager:** Downloads quantized `whisper.cpp` (`Tiny` / `Base` / multilingual `Q5`) into app-private storage on-demand—keeping base APK size tiny (`~2–5 MB` native C++ overhead).
3. **Offline Transcription Queue (`WorkManager`):** Transcribes recorded memos or imported audio files (`m4a`, `mp3`, `wav`) in the background with progress notification and thermal/battery throttling.
4. **Interactive Transcript Player:** Search across all transcripts (Room FTS4), tap any word/timestamp segment to seek audio playback, edit misheard proper nouns cleanly.
5. **Offline Organization & Export:** Folders/tags, timestamped notes, export as TXT, Markdown, SRT, PDF, or M4A + Google Drive SAF backup.

## 2. Deliberately Excluded from V1
- Zoom/Teams/Meet auto-joining bots and cloud calendar scraping.
- Cloud audio hosting or third-party LLM servers (protects the 100% offline privacy promise and `$0` server bill).
