# Documented Product Baseline: Image Toolkit – All-in-One Image Tools

## 1. Owner Specification Summary (`Image Toolkit` 3-Page Brief)
- **Navigation:** `Home`, `Tools`, `Projects`, `Batch Queue`, `History`.
- **Modules:** Compressor & Resizer (exact KB/MB target, batch, before/after preview), Converter (JPEG/PNG/WebP/HEIF/PDF + transparency background fill), Photo Editor (crop/adjust/filters/text/watermark/collage), Background/ID/Enhance (ML segmentation + manual refine, passport crop, sharpen/upscale), OCR & Screenshot Tools (ML Kit OCR text + URL/contact/calendar action pills), Privacy & Management (face/area redaction, EXIF viewer/stripper, duplicate cleanup, batch rename).

## 2. Recommended Tight MVP vs. Cut List
- **Phase 1 MVP (Matches Spec Section 12 + Zero-Policy-Risk):** Exact-KB Binary Search Compressor + Resizer + Form-Ready presets, JPEG/PNG/WebP/HEIF/PDF Converter, Batch Queue + Reusable Recipes, Crop/Rotate/Watermark, EXIF Inspector/Stripper, Face/Region Redaction, Passport Crop & ML Kit OCR Action Scanner—using **Photo Picker (`PickMultipleVisualMedia`) & SAF only**.
- **Phase 2 V2 (Optional):** On-device ML Subject Segmentation + manual refine eraser, optional lightweight sharpen/denoise.
- **Cut / Avoid in V1:** Stickers/Frames/Collage bloat (*Canva* territory) and automatic whole-gallery duplicate scanning (broad `READ_MEDIA_IMAGES` Play Policy rejection risk).
