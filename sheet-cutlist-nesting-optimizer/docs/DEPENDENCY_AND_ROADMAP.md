# Dependency & Roadmap: 2D Sheet-Goods Cut-List Optimizer

## 1. Technical & Google Play Policy Dependencies
- **Permissions Footprint:** Zero dangerous permissions! Use Android SAF (`OpenDocument` / `CreateDocument`) for CSV & PDF export and Google Drive backup.
- **Solver Determinism & Performance:** Multi-heuristic 2D guillotine solver (`Best Short Side Fit`, `Best Area Fit`, `Horizontal/Vertical Split`) running inside `Dispatchers.Default` with coroutine cancellation + `500ms–1.5s` time-budget cap for large `100+` part lists so UI never ANRs!
- **16KB Native Alignment:** 100% pure Kotlin/JVM + AndroidX (`Room`, `Compose Canvas`, `PdfDocument`)—zero native `.so` alignment concerns.

## 2. Phased Roadmap
1. **Phase 1 (Nesting Solver Spike — 2 Weeks):** Implement and benchmark multi-strategy Kotlin 2D Guillotine + 1D First-Fit-Decreasing solver with kerf, trim, grain lock, and remnant stock across 25+ cabinetry test fixtures.
2. **Phase 2 (MVP Workshop App — 3 Weeks):** Fast fraction/mm table input, Canvas interactive zoomable cut diagrams, Edge-banding & waste analytics, 1D linear mode.
3. **Phase 3 (Pro & Shop Output — 1–2 Weeks):** Manual diagram override editor, CSV import/export, Branded Cut-Sheet `PdfDocument`, Weekend Pass + Lifetime Billing.
