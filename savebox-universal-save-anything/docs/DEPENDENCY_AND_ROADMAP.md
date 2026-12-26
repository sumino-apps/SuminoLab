# Dependency and Roadmap: SaveBox – Universal Save Anything

## 1. Technical & Play Policy Dependencies
- **Core Stack:** Kotlin 2.x, Jetpack Compose (Material 3), Room FTS4, DataStore, Hilt, `ACTION_SEND` / `ACTION_SEND_MULTIPLE` Share intents, Photo Picker (`PickVisualMedia`), SAF, ML Kit Text Recognition (`com.google.mlkit:text-recognition`), `WorkManager`, `BiometricPrompt` + Keystore AES-GCM for Private Collections.
- **Play Policy Compliance:** Strictly avoid `READ_MEDIA_IMAGES` and background clipboard/screen monitoring—only process items the user explicitly shares or selects via Photo Picker. Verify ML Kit 16KB native alignment.

## 2. Phased Roadmap
1. **Phase 1 (MVP — 4 Weeks):** Share-menu receiver + Photo Picker batch import, Inbox/Collections/Tags, ML Kit OCR + Room FTS4 search, Action Card detector (URL/Date/Phone/Address), Reminders.
2. **Phase 2 (Smart Retention & Pro — 2–3 Weeks):** Resurface Forgotten Saves widget/queue, Duplicate detector, Private Biometric Collections, Drive SAF backup, Play Billing One-Time Pro.
