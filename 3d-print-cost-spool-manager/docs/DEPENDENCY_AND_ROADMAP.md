# Dependency & Roadmap: 3D Print Cost & Spool Manager

## 1. Technical & Google Play Policy Dependencies
- **Storage Access Hygiene:** Use Android SAF (`ActivityResultContracts.OpenDocument`) exclusively to read user-selected `.3mf` / `.gcode` files—zero `MANAGE_EXTERNAL_STORAGE` or `READ_MEDIA_*` needed!
- **Large `.gcode` Memory Safety:** Multi-hour `.gcode` files can exceed `100–300 MB`; stream only the header (`first 200 lines`) and footer (`last 200 lines`) via `BufferedInputStream` rather than loading entire files into RAM (prevents OOM crashes!).
- **16KB Alignment:** Pure Kotlin + AndroidX (`Room`, `PdfDocument`, `java.util.zip.ZipInputStream`)—100% 16KB page-aligned natively.

## 2. Phased Roadmap
1. **Phase 1 (Streaming Slicer Parser Spike — 1–2 Weeks):** Build memory-safe `.3mf` (ZIP XML) and `.gcode` (head+tail streaming) parser tested on Bambu, Orca, Prusa, and Cura exports.
2. **Phase 2 (MVP App — 3 Weeks):** Material 3 True-Cost Calculator, Color-Swatch Spool Shelf, Printer & Electricity profiles, 1-Tap Auto-Deduct Print Log.
3. **Phase 3 (Maker Pro — 1–2 Weeks):** Client Quote `PdfDocument` builder, Marketplace Fee presets, Drive SAF backup, Play Billing.
