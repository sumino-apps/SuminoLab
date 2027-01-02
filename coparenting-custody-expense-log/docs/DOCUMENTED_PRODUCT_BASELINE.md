# Documented Product Baseline: Co-Parenting Custody, Expense & Neutral Log

## 1. V1 Core Scope (100% Offline, `$0` Server Cost)
1. **Custody Calendar & Actual-vs-Planned Tracker:** Presets (`2-2-3`, `2-2-5-5`, alternating weeks, custom) + log swaps, cancellations, late pickups/dropoffs, and annual overnight percentages.
2. **Custom-Ratio Expense & Receipt Ledger:** Category splits (`50/50`, custom `%`), downsampled receipt photos, reimbursement status (`Pending / Reimbursed / Disputed`), and running balance.
3. **Neutral Chronological Logbook:** Tag factual events (handoff, medical visit, school event, schedule change) with locked local timestamps and optional edit-history trail.
4. **Indexed PDF Packet & CSV Export:** Generates clean date-range summaries with receipt thumbnails via `PdfDocument` + raw CSV export.
5. **Biometric Lock & Encrypted Backup:** `BiometricPrompt` gate + AES-256-GCM SAF backup/restore.

## 2. Deliberately Excluded from V1
- Real-time two-way parent messaging, voice/video calling, or cloud servers (avoids subpoena/moderation burden & keeps V1 `$0` cost).
- Bank-account Plaid linking (frequently breaks in competitor reviews) or GPS partner tracking.
