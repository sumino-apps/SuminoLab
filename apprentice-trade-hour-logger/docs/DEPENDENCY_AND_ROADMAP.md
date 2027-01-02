# Dependency & Roadmap: Apprentice & Trade License Hour Logger

## 1. Technical & Google Play Policy Dependencies
- **Permissions Footprint:** Zero dangerous permissions! Standard Android SAF (`CreateDocument` / `OpenDocument`) for PDF/CSV export and backups.
- **Data Integrity:** Protecting `3–5` years of career logs requires atomic SQLite/Room exports, automatic JSON backup reminders, and zero silent schema wipes on app updates.
- **16KB Native Alignment:** Pure Kotlin/Compose + Room + `PdfDocument` — zero native `.so` alignment risks.
- **Legal Disclaimer:** Clearly note in UI and PDF footers that formats are customizable record logs and users should confirm official state/provincial board submission rules.

## 2. Phased Roadmap
1. **Phase 1 (Data Schema & Template Pack — 1 Week):** Design Room entities (Employers, Supervisors, Categories, Shifts, Signatures, Classroom logs) + 5 editable trade starter packs.
2. **Phase 2 (MVP Offline Logger — 2–3 Weeks):** Glove-friendly quick-log screen, progress rings, category cap warnings, dual OJT/classroom dashboard.
3. **Phase 3 (Attestation, PDF & Billing — 1–2 Weeks):** Batch supervisor signature lock, crisp multi-page `PdfDocument`/CSV export, SAF backup flow, One-Time Pro Billing.
