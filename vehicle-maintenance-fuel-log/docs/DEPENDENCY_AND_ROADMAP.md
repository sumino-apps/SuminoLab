# Dependency and Roadmap: Vehicle Maintenance & Fuel Log

## 1. Technical & Play Policy Dependencies
- **Core Stack:** Kotlin 2.x, Jetpack Compose (Material 3), Room (offline relational DB for vehicles, logs, reminders), WorkManager + exact/inexact notification scheduling (respecting `POST_NOTIFICATIONS` on Android 13+), PdfDocument/iText-free Android PDF export, CameraX / Photo Picker for Digital Glovebox receipts.
- **Google Play Policy Surface:** Very clean if built offline-first without `ACCESS_BACKGROUND_LOCATION`. No sensitive health/financial broker declarations required. Standard Data Safety accuracy required for Crashlytics/Drive backup.
- **16KB Page Alignment:** Pure Kotlin/AndroidX stack ensures seamless 16KB native page compliance.

## 2. Recommended Phased Roadmap
1. **Phase 1 (MVP — 4 Weeks):** Vehicle garage (ICE/EV/Hybrid/2-Wheeler), 10-second fuel/EV/service logging, mileage & cost analytics, Room + Google Drive SAF export/restore, CSV importer (*Fuelio*/*Drivvo*).
2. **Phase 2 (Retention & Pro Conversion):** Digital Glovebox (receipts, RC, insurance expiry alerts), predictive odometer maintenance reminders, resale-ready Vehicle History PDF export, One-Time Pro Billing integration.
3. **Phase 3 (Optional Expansion):** Rideshare net-income mode (Uber/Ola/DoorDash), ML Kit receipt text extraction (on-device, zero server cost).
