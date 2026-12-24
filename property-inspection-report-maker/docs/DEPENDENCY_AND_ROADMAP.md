# Dependency and Roadmap: Property Inspection & Report Maker

## 1. Technical & Play Policy Dependencies
- **Core Stack:** Kotlin 2.x, Jetpack Compose (Material 3 + interactive Canvas for photo markup & dual signature capture), Room (properties, templates, rooms, inspection items, photo metadata), CameraX + Photo Picker (`PickVisualMedia` — avoids broad `READ_MEDIA_IMAGES`), memory-safe downsampled PDF generation (`PdfDocument` streaming page-by-page without holding 80 full Bitmaps in heap).
- **Play Policy Compliance:** Clean surface—no `ACCESS_BACKGROUND_LOCATION`, no health claims, zero mandatory login server. Explicitly verify EXIF/timestamp reliability and safe storage of tenant signature snapshots.

## 2. Phased Roadmap
1. **Phase 1 (Core Inspection & Safe PDF Engine — 5 Weeks):** Property/Room checklist builder, CameraX fast multi-photo capture, Compose damage-markup tool (circle/arrow/caption), Dual Digital Signature pad, memory-safe streaming PDF generator.
2. **Phase 2 (Side-by-Side Diff & Monetization — 3 Weeks):** Move-In -> Move-Out baseline cloning + side-by-side comparison PDF layout, custom company branding, Drive SAF backup, Play Billing (Pro Sub + Pay-Per-Report Consumable).
3. **Phase 3 (Trade Niche Packs):** Pre-built Airbnb/STR Turnover Pack, Builder Snagging Pack, Meter Reading & Key Handover log sheets.
