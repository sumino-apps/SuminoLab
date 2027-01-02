# Documented Product Baseline: Natural-Language CalcPad

## 1. V1 Core Scope (100% Offline Engine, `$0` Custom Server)
1. **Pure Kotlin Expression & Prose Parser:** Evaluates mixed words + numbers line-by-line, supporting brackets, `%` (`+ 18%`, `25% off`), `split N`, `total` / `subtotal` / `avg`, and live inline answer gutter (`Roboto Mono` tabular alignment).
2. **Variables & Line References:** Assign `rate = 45`, `hrs = 8`, `net = rate * hrs - 15%` and tap any previous result to insert a live reference link.
3. **Offline Units & Date Math:** Length, weight, area, volume, temperature (`km to mi`, `sq ft to sq m`) + calendar deltas (`today + 45 days`).
4. **Offline-Cached Multi-Currency Converter:** Bundled FX rates updated optionally on user tap from free public ECB/open FX feeds (`0` API key cost).
5. **Sheet Organizer, Templates & Export:** Folders/tags, starter decision templates, Home-Screen summary widget (`Glance`), and clean Text/Markdown/`PdfDocument` export.

## 2. Deliberately Excluded from V1
- Heavy Excel-style multi-sheet grid UI (stay pure text/notepad-first!).
- Mandatory accounts or cloud-sync servers.
