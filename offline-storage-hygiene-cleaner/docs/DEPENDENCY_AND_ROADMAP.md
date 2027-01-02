# Dependency & Roadmap: Offline Storage Hygiene & Large-Media Shrink Lab

## 1. Technical & Google Play Policy Dependencies
- **Play Photo & Video Permissions Policy (`READ_MEDIA_IMAGES` / `READ_MEDIA_VIDEO`):** Google Play strictly audits these permissions! Because this app's *core* feature is gallery-wide media size analysis and burst cleanup, it requires thorough Play Console Permissions Declaration—OR an even safer **SAF Folder Picker + Photo Picker batch workflow** for zero rejection risk!
- **STRICT BAN ON `MANAGE_EXTERNAL_STORAGE`:** Never declare `All Files Access` for a consumer gallery shrink tool.
- **Zero Misleading Cleaner Claims:** Strictly forbid `"RAM Boost"`, `"Speed Up Phone"`, or `"Junk Cleaned"` illusions in store listing and UI; report exact file bytes freed only.
- **`Media3 Transformer` & Hardware Codecs:** Benchmark thermal safety, portrait/rotation metadata (`90°`/`270°`), HDR-to-SDR tone mapping, and audio-video sync across Snapdragon/MediaTek/Exynos devices; verify 16KB native alignment if bundling custom codecs.

## 2. Phased Roadmap
1. **Phase 1 (Media3 & Permission Spike — 2 Weeks):** Test `Media3 Transformer` HDR/4K compression speed + thermal throttling + `MediaStore.createTrashRequest()` flow on real mid-range Android devices.
2. **Phase 2 (MVP App — 3 Weeks):** Space-Hog Video List, Side-by-Side Shrink Preview, Local dHash Burst Photo Grouper, Safe Trash ledger.
3. **Phase 3 (Pro Queue — 1–2 Weeks):** `WorkManager` Foreground batch compression queue, Play Billing Lifetime IAP, Data Safety verification.
