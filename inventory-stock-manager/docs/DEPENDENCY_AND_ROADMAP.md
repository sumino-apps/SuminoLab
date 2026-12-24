# Dependency and Roadmap: Inventory & Stock Manager

## 1. Technical & Play Policy Dependencies
- **Core Stack:** Kotlin 2.x, Jetpack Compose (Material 3), Room (SKUs, folders, stock transactions, suppliers), CameraX + Google ML Kit Barcode Scanning (`com.google.mlkit:barcode-scanning` bundled offline model), Photo Picker (`PickVisualMedia` — zero `READ_MEDIA_IMAGES` Play permission needed!), `PdfDocument` for QR sticker grids & stock reports.
- **Play Policy & 16KB Compliance:**
  - Use Android Photo Picker instead of broad `READ_MEDIA_IMAGES` to pass Google Play Photo/Video permission scrutiny effortlessly.
  - Confirm ML Kit bundled native `.so` libraries use current Play-compliant 16KB page-aligned releases (`minSdk` / updated ML Kit artifact).

## 2. Phased Roadmap
1. **Phase 1 (MVP — 5 Weeks):** Room inventory/category/transaction schema, continuous CameraX + ML Kit scanner (`+1`/`-1`/lookup), visual list & detail cards, low-stock alerts, CSV export & zip/Drive backup.
2. **Phase 2 (Pro Monetization — 3 Weeks):** Custom QR/barcode PDF label-sheet printer, Visual PDF Catalog export, batch expiry tracking, CSV bulk import (for existing Excel spreadsheets), One-Time Pro Billing.
3. **Phase 3 (V2 Cloud Expansion):** Optional multi-user warehouse sync if solo retention & Pro conversion exceed benchmarks.
