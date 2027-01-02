# Concept & Feature Possibilities: Natural-Language CalcPad & Decision Notebook

## 1. Core Real-Life Problem & Concept
Standard phone calculators give a number like `4,380` with zero context—two minutes later the user forgets what each line meant, cannot edit step 2 without starting over, and cannot mix notes with taxes, currency, or dates. Spreadsheets, meanwhile, are overkill for quick mobile decisions.

**Core Concept:** A fast, tactile **Plain-Text Math & Decision Pad** written around a pure Kotlin tokenizer and expression evaluator (`$0` server dependency). Users write natural lines like `"Hotel 3 * $95 + 12% tax split 2"` or `"Rent 18000 + Wifi 999 - 2500 advance"`, watch answers evaluate live in a right-hand margin with tabular `Roboto Mono` alignment, edit any earlier line, and watch totals ripple instantly.

## 2. What Can Be Included in the App (Feature Scope)

### Core Offline V1 Modules
1. **Live Line-by-Line Natural Math Engine:** Ignores descriptive prose words while parsing numbers, brackets, percentages (`+ 18%`, `25% off`), `split N`, `sum` / `subtotal` totals, and line references.
2. **Named Variables & Live Ripple Updates:** Define `rate = 45/hr`, `hours = 12.5`, `gross = rate * hours`, `after tax = gross - 20%` and tweak one variable to update an entire sheet immediately.
3. **Built-In Offline Unit & Date Math:** Convert `km to miles`, `kg to lb`, `sq ft to sq m`, `C to F`, plus human date math (`today + 45 days`, `next Friday - today`) completely locally.
4. **Offline-Resilient Currency Pad:** Ships with cached currency rates and an optional lightweight user-triggered refresh of public rates so travel math keeps working mid-flight without signal.
5. **Custom Quick-Math Accessory Toolbar:** Thumb row above the keyboard for `%`, `split`, `to`, `=`, `sum`, `$`, `₹`, and `()` so mobile input feels effortless.

### Unlimited Expansion Roadmap (Still Offline-First)
- **One-Tap Decision Templates:** Ready-to-tweak notebooks for *Trip Budget Split*, *Shopping Discount + Tax Check*, *Freelance Project Quote*, *Monthly Paycheck Breakdown*, and *EMI vs Prepayment Comparison*.
- **Clean Receipt / Note Export:** Export any CalcPad sheet as formatted Markdown, plain text, or crisp `PdfDocument` summary to share in chats.
- **Home-Screen Quick Scratchpad Widget:** Pin an active calculation sheet or total directly to the phone home screen.

## 3. Technical & Server Discipline
- **Server / Cloud Dependency:** Zero custom server (`$0` backend). Pure Kotlin lexer/parser/evaluator + Room saved sheets + optional tiny public FX JSON cache.
- **Performance Target:** Sub-millisecond sheet recalculation while typing, zero ads interrupting typing flow.
