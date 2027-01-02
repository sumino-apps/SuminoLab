# Dependency & Roadmap: Natural-Language CalcPad

## 1. Technical & Google Play Policy Dependencies
- **Permissions Footprint:** Virtually zero sensitive permissions! Optional `INTERNET` only for manual FX rate refresh (`no ads SDK` if Pro-first, or clean AdMob Data Safety disclosure if using library banner). Zero storage, camera, location, mic, or accessibility permissions.
- **Parser Determinism & Unit Tests:** Write comprehensive pure-Kotlin unit tests covering decimal precision (`BigDecimal` for currency/financial accuracy!), operator precedence, percentage semantics (`100 + 20% = 120` vs `100 - 20% = 80`), and multi-currency formatting.
- **16KB Alignment:** 100% pure Kotlin/JVM + AndroidX (`Room`, `Glance`, `PdfDocument`)—naturally 16KB compliant without native C++ `.so` hurdles.

## 2. Phased Roadmap
1. **Phase 1 (Parser Core — 1–2 Weeks):** Pure Kotlin tokenizer/AST evaluator with `BigDecimal` math + syntax-highlighting span mapper + 100+ unit tests.
2. **Phase 2 (MVP Notebook — 2–3 Weeks):** Material 3 live split-gutter editor, quick math ribbon, offline unit/date/cached-FX engine, saved sheets.
3. **Phase 3 (Pro & Export — 1–2 Weeks):** Decision Templates, `PdfDocument` export, Glance widget, Drive SAF backup, Play Billing.
