# Dependency & Roadmap: Active Recall & Micro-Memory

## 1. Technical & Google Play Policy Dependencies
- **Photo Picker & Camera Hygiene:** Use Android Photo Picker (`ACTION_PICK_IMAGES`) for existing textbook screenshots/PDF images—eliminating broad `READ_MEDIA_IMAGES` storage policy friction. Request `CAMERA` only when tapping live camera scan.
- **ML Kit On-Device Text Recognition:** Bundle `com.google.mlkit:text-recognition` (`~2–4 MB` per script or Latin/Devanagari/CJK bundled modules) and accurately disclose whether Google Play Services `datatransport` telemetry is present in Data Safety.
- **16KB Page Alignment:** Verify ML Kit / Image decoder native `.so` libraries via Android Studio APK Analyzer for strict 16KB memory page alignment.
- **FSRS Accuracy & Safety:** Keep local Room backups exportable so users never lose months of FSRS study history.

## 2. Phased Roadmap
1. **Phase 1 (Engine Spike — 1–2 Weeks):** Implement pure Kotlin FSRS-5 scheduler + unit tests + benchmark ML Kit OCR highlight-to-Cloze flow.
2. **Phase 2 (MVP App — 4 Weeks):** Deck organizer, Swipe/Multiple-Choice study engine, Snap-to-Card OCR, Image Occlusion editor, Streak heatmap.
3. **Phase 3 (Pro Accelerators — 2 Weeks):** Commute TTS audio loop, Exam Countdown balancer, Glance study widget, SAF backup/export, Play Billing.
