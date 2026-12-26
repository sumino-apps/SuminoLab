# Dependency and Roadmap: Image Toolkit – All-in-One Image Tools

## 1. Technical & Play Policy Dependencies
- **Core Stack:** Kotlin 2.x, Jetpack Compose (Material 3), Room + Hilt, `ImageDecoder`/`BitmapFactory` with strict power-of-2 `inSampleSize` & bounded-heap bitmap pooling, `ExifInterface`, `PdfDocument` / `PdfRenderer`, `ML Kit Text Recognition` + optional `Subject Segmentation` (verify 16KB `.so` alignment!), Photo Picker (`PickMultipleVisualMedia`), `MediaStore` + SAF.
- **Play Policy Compliance:** Using **Android Photo Picker** completely eliminates `READ_MEDIA_IMAGES` Play Store policy audit trouble—provided broad gallery duplicate-scanning is excluded. Handle HEIC alpha/transparency background fill cleanly when converting PNG/WebP -> JPEG.

## 2. Phased Roadmap
1. **Phase 1 (Utility & Privacy MVP — 4–5 Weeks):** Bounded-memory KB Binary Search Compressor + Form-Ready presets, Converter (JPG/PNG/WebP/HEIF/PDF), EXIF Stripper, Manual Face/Region Redaction, Watermark, ML Kit OCR Action Scanner via Photo Picker.
2. **Phase 2 (Batch Recipes & ML Cutout — 3 Weeks):** `WorkManager` cancellable Batch Queue, Reusable Recipes + batch rename, Passport Crop guides, ML Kit Subject Segmentation + manual brush refine, Play Billing Pro.
