# Dependency & Roadmap: Subcontractor Lien Waiver & Milestone Vault

## 1. Technical & Google Play Policy Dependencies
- **Permissions Footprint:** Zero dangerous permissions! Use Android SAF (`OpenDocument` / `CreateDocument`) for importing/exporting PDFs and `PickVisualMedia` for check photos.
- **Legal Liability Guardrails:** Never hard-code claims of statutory validity across all 50 US states. Support user-supplied PDF forms and display crisp *"Record-keeping tool only — verify statutory waiver wording with legal counsel"* notices.
- **PDF Rendering Safety:** Handle multi-page imported PDFs cleanly with `PdfRenderer` + compressed Canvas export (check API 26–29 edge cases) to avoid OOM crashes.
- **16KB Native Alignment:** Pure Kotlin/Compose + Room + AndroidX PDF APIs — zero native `.so` risks.

## 2. Phased Roadmap
1. **Phase 1 (Vault Schema & Exposure Engine — 1–2 Weeks):** Room schema (Projects, Counterparties, Milestones, Waivers, Check Proofs), `Protected vs. Exposed` math & unit tests.
2. **Phase 2 (PDF Overlay & Signing — 2–3 Weeks):** Import custom waiver PDF via SAF, drag/tap amount/date/signature stamps, export flattened signed PDF.
3. **Phase 3 (Audit Binder & Billing — 1–2 Weeks):** Multi-page lender/audit binder `PdfDocument`, unconditional-payment safety warnings, encrypted SAF backup, Pro Billing.
