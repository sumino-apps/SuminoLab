# Dependency & Roadmap: On-Site Micro-Invoice & Instant QR Receipt

## 1. Technical & Google Play Policy Dependencies
- **Permissions Footprint:** Zero dangerous permissions! Use Android Photo Picker (`PickVisualMedia`) for company logo/payment QR image and SAF (`CreateDocument`) for PDF/CSV/backup.
- **Direct Payment QR Compliance:** App merely displays user-supplied UPI/bank/payment QR codes; it does **not** process, hold, or transmit funds—keep Play Store copy clear on this boundary.
- **Tax Disclaimer:** Clarify that GST/VAT/Sales Tax fields are configurable arithmetic helpers, not certified tax-filing software.
- **16KB Native Alignment:** Pure Kotlin/Compose + Room + ZXing-core (pure Java/Kotlin QR generator) + `PdfDocument` — zero native `.so` alignment concerns.

## 2. Phased Roadmap
1. **Phase 1 (Catalog, Bill & QR Engine — 1–2 Weeks):** Room schema (Business Profile, Catalog, Clients, Receipts, Line Items), tax math unit tests, pure Kotlin QR generator (`upi://pay` + custom URLs).
2. **Phase 2 (20-Second Field UX — 2 Weeks):** Quick-tap receipt builder, full-screen QR modal, `PAID` stamp toggle, unpaid list + WhatsApp/SMS reminder templates.
3. **Phase 3 (PDF Polish & Billing — 1 Week):** Branded `PdfDocument` receipt + monthly ledger CSV/PDF, SAF backup, One-Time Pro Billing.
