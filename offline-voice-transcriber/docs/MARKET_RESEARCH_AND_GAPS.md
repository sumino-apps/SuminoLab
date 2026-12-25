# Market Research, Feature Gaps & Ground Reality: Offline Voice Recorder & AI Transcriber

## 1. Why Users Leave Cloud Transcribers (*Otter.ai*, *Notta*)
1. **Privacy & AI-Training Anxiety:** Sensitive doctor-patient notes, legal consultations, therapy sessions, and startup IP cannot be uploaded to AWS servers or used for third-party AI model training.
2. **Punishing Minute Caps & Recurring Bills:** *Otter*'s `300 min/mo` and `30 min/recording` caps cut off full university lectures and client interviews mid-session unless users pay `~$100/year`.
3. **Unwanted Meeting Bots & Calendar Spam:** Users wanting a clean personal recorder resent apps hijacking their Google Calendar and auto-joining Zoom calls.

## 2. Exploitable Feature Gaps
- **True Airplane-Mode Transcription:** Record crisp PCM/M4A audio and transcribe silently via background Foreground Service even with Wi-Fi and mobile data turned off.
- **Timestamped Audio-Text Sync:** Tap any sentence in the transcript to jump straight to that exact second in the audio waveform (crucial for students and journalists).
- **Zero-Login Instant Record Widget:** 1-tap Home-Screen widget starts recording immediately with zero login walls.
- **Multi-Format Pro Export:** Export clean TXT, Markdown, SRT subtitles, DOCX, or shareable PDF notes directly to local storage or Google Drive SAF.

## 3. Ground Reality Check
- **Do not promise real-time Zoom-bot features:** Position explicitly as a **Private Personal Voice Recorder & Lecture/Interview Transcriber**—not a cloud team call bot.
- **Use Quantized `Q5_0` / `Q4_0` Whisper Models:** Cuts download size nearly in half (`~40–80 MB`) with minimal accuracy trade-off on mobile hardware.
