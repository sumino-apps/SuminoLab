# Documented Product Baseline: Active Recall & Micro-Memory Engine

## 1. V1 Core Scope (100% On-Device, `$0` Server Cost)
1. **Local FSRS Spaced-Repetition Engine:** Pure Kotlin implementation of FSRS scheduling stored in Room DB with daily queue pacing and retention streak analytics.
2. **Fast Card Creation Suite:**
   - Standard Q&A + one-tap `{{Cloze}}` blank masking.
   - **Snap-to-Card (ML Kit On-Device OCR):** Extract text from textbook photos/PDF screenshots via Photo Picker or CameraX.
   - **Image Occlusion Canvas:** Hide-and-reveal labels directly over imported diagrams.
3. **Multi-Mode 3-Minute Recall Session:** Swipe flip cards, multiple-choice auto-distractors (sampled locally from the same deck), typed recall, and hands-free **TTS Audio Commute Mode**.
4. **Exam Target Mode:** Set exam/interview date to schedule dynamic daily review caps and target weak/lapsed cards first.
5. **Glance Home Widget + Portable Backup:** One-card daily widget on launcher + CSV/JSON/ZIP deck backup via Google Drive SAF.

## 2. Deliberately Excluded from V1
- Paid cloud LLM card-generation servers (protects `$0` backend and zero user API-key friction).
- Heavy multi-user real-time web collaboration or forced social feeds.
