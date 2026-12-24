# Dependency and Roadmap: Construction Calculator & Estimator

## 1. Technical & Play Policy Dependencies
- **Core Stack:** Kotlin 2.x, Jetpack Compose (Material 3 + custom Compose `Canvas` for visual slab/wall/stair diagrams and client signature pad), Room (projects, estimates, line items, rate book, client records), `PdfDocument` / crisp tabular PDF layout engine, Android Photo Picker (`PickVisualMedia`) for site inspection/quote photos.
- **Accuracy QA Requirement:** Unit-test every trade calculator formula across Metric and Imperial edge cases (fractional inches, wastage %, mix ratios, stair rise/run) before release.
- **Play Policy Compliance:** Cleanest possible Play surface—no background location, no sensitive health claims, zero mandatory account server.

## 2. Phased Roadmap
1. **Phase 1 (Core Calculators + Rate Book — 4 Weeks):** 12–15 essential calculators (concrete, brick/block, tile, paint, drywall, rebar, framing, roofing, ft-in calculator) with Metric/Imperial switch and visual diagrams.
2. **Phase 2 (Offline Estimator & Branded PDFs — 4 Weeks):** "Send to Estimate" bridge, custom Rate Book, Customer Profiles, Digital Signature Pad, Branded PDF Quote/Invoice export, Google Drive SAF backup.
3. **Phase 3 (Monetization & Localization — 2 Weeks):** Pro Billing (Monthly/Annual/Lifetime), regional presets (US Imperial, UK/EU Metric, India Metric + Brass/CFT).
