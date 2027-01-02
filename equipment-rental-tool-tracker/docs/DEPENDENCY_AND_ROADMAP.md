# Dependency & Roadmap: Equipment Rental & Tool Return Tracker

## 1. Technical & Google Play Policy Dependencies
- **Permissions Footprint:** `CAMERA` (only when scanning QR or capturing condition photos) and `POST_NOTIFICATIONS` (for `48h/24h` rental return reminders). No location or broad storage permissions required (use Photo Picker / SAF).
- **16KB Native Alignment:** Verify bundled ML Kit barcode scanning library `.so` alignment in release AAB analyzer before Play submission.
- **Photo Storage Safety:** Downsample condition photos to compressed JPEGs inside app-private storage so PDFs never OOM and storage stays lean.

## 2. Phased Roadmap
1. **Phase 1 (Data Model & QR Engine — 1–2 Weeks):** Room schema for Tools, Rentals, Locations/Trucks, People, and Checkouts + ML Kit offline QR scanner + `PdfDocument` A4/Avery QR label generator.
2. **Phase 2 (MVP Custody & Alerts — 2–3 Weeks):** 2-tap check-in/out UX, Active Rental countdown dashboard, WorkManager `48h/24h/Overdue` reminders, and condition photo capture.
3. **Phase 3 (Exports & Billing — 1 Week):** Custody PDF/CSV handoff reports, SAF Drive backup, One-Time Pro Billing.
