# Dependency and Roadmap: Offline Pet Care & Vet Record Manager

## 1. Technical & Play Policy Dependencies
- **Core Stack:** Kotlin 2.x, Jetpack Compose (Material 3), Room (pets, vaccines, preventatives, vet visits, expenses), Photo Picker (`PickVisualMedia`) + CameraX + PDF attachment picker (`OpenDocument`), `PdfDocument` exporter, `AlarmManager` / `WorkManager` (`POST_NOTIFICATIONS` on Android 13+).
- **Play Policy Compliance:** Cleanest possible Play surface—veterinary pet records do not trigger human medical/Health Connect restrictions, and Photo Picker/SAF avoid broad storage permission flags.

## 2. Phased Roadmap
1. **Phase 1 (MVP — 3–4 Weeks):** Pet profiles, vaccine & preventative scheduler with auto-next-due dates, offline vet document/photo vault, weight/symptom log.
2. **Phase 2 (Passports, Expenses & Pro — 2–3 Weeks):** Vet Passport & Sitter Care Sheet PDF generator, vet expense tracker, Drive SAF backup, One-Time Pro Billing.
