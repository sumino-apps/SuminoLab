# Dependency and Roadmap: Home Appliance, Warranty & Receipt Vault

## 1. Technical & Play Policy Dependencies
- **Core Stack:** Kotlin 2.x, Jetpack Compose (Material 3), Room (rooms, items, warranties, service logs, attachments), CameraX + Photo Picker (`PickVisualMedia`), ML Kit Text Recognition & Barcode Scanning (offline bundled), `PdfDocument` + `ZipOutputStream`, `WorkManager` for expiry alerts (`POST_NOTIFICATIONS` on Android 13+).
- **Play Policy Compliance:** Clean offline utility—avoid `READ_MEDIA_IMAGES` by using Android Photo Picker + Scoped Storage. Verify ML Kit native `.so` 16KB page alignment.

## 2. Phased Roadmap
1. **Phase 1 (MVP — 4 Weeks):** Item/Room DB, fast photo/PDF receipt capture, ML Kit serial/date OCR helper, warranty countdown cards & notifications.
2. **Phase 2 (Pro & Claim Exports — 2–3 Weeks):** 1-tap Warranty Claim PDF bundler, Home Insurance Inventory PDF/CSV, appliance maintenance log, Drive SAF backup, Play Billing One-Time Pro.
