# Dependency & Roadmap: Co-Parenting Custody, Expense & Neutral Log

## 1. Technical & Google Play Policy Dependencies
- **Permissions Footprint:** Zero dangerous permissions! Use Android Photo Picker (`PickVisualMedia`) for receipt photos and SAF (`CreateDocument`) for PDF/CSV/backups.
- **Legal Disclaimer & Truthful Positioning:** Never claim *"court-approved"* or *"legally guaranteed admissible"*. State clearly: *"Personal organization & documentation tool — not legal advice or a court-ordered messaging service."*
- **PDF Memory Safety:** Downsample receipt photos cleanly before rendering inside multi-page `PdfDocument` binders so 50+ receipt exports never OOM.
- **16KB Native Alignment:** Pure Kotlin/Compose + Room + `PdfDocument` — zero native `.so` alignment concerns.

## 2. Phased Roadmap
1. **Phase 1 (Schedule & Expense Engine — 1–2 Weeks):** Room schema, repeating custody rule engine (`2-2-3`, alternating weeks, holiday overrides), overnight `%` calculator, custom-ratio expense math.
2. **Phase 2 (MVP Calm UI & Logbook — 2–3 Weeks):** Calendar view, quick handoff/event logger, receipt attachment flow, `BiometricPrompt` lock.
3. **Phase 3 (Mediator PDF & Billing — 1–2 Weeks):** Indexed multi-page `PdfDocument` packet + SHA-256 export checksum, encrypted SAF backup, One-Time Pro Billing.
