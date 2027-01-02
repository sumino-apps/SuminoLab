# Concept & Feature Possibilities: Active Recall & Micro-Memory Engine

## 1. Core Real-Life Problem & Concept
People aged `13–45` highlight book pages, screenshot slides, and write study or work notes—only to forget most of it within two days. Traditional flashcard systems feel outdated and slow to build cards manually on a phone, while cloud study tools force accounts, ads, and recurring paywalls.

**Core Concept:** Capture knowledge at the speed of a camera snap or paste, then retain it in `3-minute` daily micro-sessions powered by an on-device **FSRS (Free Spaced Repetition Scheduler)** engine in pure Kotlin (`$0` server cost).

## 2. What Can Be Included in the App (Feature Scope)

### Core Offline V1 Modules
1. **Snap-to-Card On-Device OCR:** Capture textbook lines, handwritten definitions, or PDF screenshots via Photo Picker / CameraX; extract clean text offline with ML Kit Text Recognition and highlight words to turn into Q&A or Cloze blank cards.
2. **Fast Manual & Cloze Card Studio:** One-tap `{{blank}}` masking, image-occlusion (cover labels on diagrams/anatomy/maps with finger boxes), and tag organization.
3. **3-Minute Daily Recall Modes:**
   - **Classic Flip & Confidence Swipe** (`Again / Hard / Good / Easy` backed by FSRS intervals).
   - **Fill-in-the-Blank / Multiple Choice** (auto-distractors pulled locally from same deck).
   - **Commute Audio Recall:** On-device Android TTS reads prompt -> pause -> reads answer hands-free.
4. **Exam Countdown & Cram Planner:** User enters an exam or interview target (`2 weeks away`), and local FSRS prioritizes high-yield overdue/weak cards automatically.
5. **Forgetting Curve & Retention Heatmap:** Local Room statistics showing daily streak, cards mastered, and upcoming review load.

### Unlimited Expansion Roadmap (Still Offline-First)
- **Interoperable Deck Import/Export:** Local CSV, Markdown, and portable flashcard archive support via SAF.
- **Spoken Pronunciation & Shadowing Mode:** Record voice answer beside native offline TTS playback for language learners.
- **Home-Screen Lock-In Study Widget:** Show `1 due card per glance` right on the Android launcher (`Glance`) with flip-in-widget interaction.
- **LaTeX / Math Formula & Code Syntax Cards:** Native offline rendering for STEM, coding interviews, and medical formulas.

## 3. Technical & Server Discipline
- **Server / Cloud Dependency:** None (`$0` backend). All decks, OCR, media clips, and FSRS states reside in local Room + app storage with optional SAF backup.
- **Key Kotlin & Android Stack:** Compose Material 3, CameraX / Photo Picker, ML Kit Text Recognition, Kotlin FSRS mathematical scheduler, Android `TextToSpeech`, Glance widgets.
