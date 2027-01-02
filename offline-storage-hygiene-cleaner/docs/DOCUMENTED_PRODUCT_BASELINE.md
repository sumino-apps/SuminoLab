# Documented Product Baseline: Offline Storage Hygiene & Large-Media Shrink Lab

## 1. V1 Core Scope (Strict Policy-Safe `MediaStore` + `Media3`, `$0` Server)
1. **Space-Hog Gallery Visualizer:** Uses scoped `MediaStore` queries (`READ_MEDIA_VIDEO` / `READ_MEDIA_IMAGES` with clear justification, or SAF folder picker) to sort largest videos, screenshots, and downloaded clips by MB/GB footprint.
2. **Batch `Media3 Transformer` Video Shrinker:** Background `WorkManager` Foreground Service compressing selected clips (`1080p`/`720p`, H.264/HEVC) with EXIF/creation-date preservation and visual quality comparison.
3. **Near-Duplicate & Blurry Burst Picker:** Local Kotlin dHash/pHash + Laplacian sharpness scorer grouping burst photos side-by-side (`Best Shot` badge) for rapid swipe cleanup.
4. **OS-Safe Trash Confirmation:** Uses `MediaStore.createTrashRequest()` (Android 11+) so deleted duplicates rest safely in system Trash (`30 days`) before permanent purge.
5. **Reclaimed Space Ledger:** Honest local counter showing exact verified megabytes/gigabytes freed—zero fake RAM/junk numbers!

## 2. Deliberately Excluded from V1
- `MANAGE_EXTERNAL_STORAGE` (All Files Access), `AppCleaner` private-app-cache scraping, and `AccessibilityService` automation (prevents Play Console rejection).
- Fake "RAM boost", "CPU cooler", or "battery saver" claims.
