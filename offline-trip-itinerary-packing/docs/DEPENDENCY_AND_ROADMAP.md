# Dependency and Roadmap: Offline Trip Itinerary, Document Vault & Smart Packing List

## 1. Technical & Play Policy Dependencies
- **Core Stack:** Kotlin 2.x, Jetpack Compose (Material 3), Room (trips, itinerary blocks, vault docs, packing templates, budget entries), `androidx.biometric:biometric` (`BiometricPrompt`), `PdfRenderer` thumbnail preview + `PdfDocument` trip summary export, Photo Picker (`PickVisualMedia`) + SAF `OPEN_DOCUMENT`, `ACTION_SEND` share-intent receiver for incoming booking PDFs.
- **Play Policy Compliance:** Zero location/health/background-service risks; uses Photo Picker + SAF (avoiding broad media permissions); zero server account deletion friction.

## 2. Phased Roadmap
1. **Phase 1 (Offline Itinerary & Packing MVP — 3–4 Weeks):** Chronological day planner, timezone-safe time cards, smart N-day packing templates, share-sheet PDF importer.
2. **Phase 2 (Biometric Vault & Trip Billing — 3 Weeks):** Biometric-locked Passport/Visa/Boarding-Pass PDF viewer, multi-currency trip budget, shareable PDF Trip Summary, Drive SAF backup, Play Billing (`$2.99` Trip Pass + Lifetime).
