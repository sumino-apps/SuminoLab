# Market Research, Feature Gaps & Ground Reality: 3D Print Cost & Spool Manager

## 1. Real-Life Market Pain Points
1. **Hidden Costs Kill Side-Hustle Margins:** Hobbyists only count filament price (`$20/kg`) and forget `15–25%` AMS purge waste, `5–10%` failed-print buffer, post-processing labor, printer depreciation, electricity, and `10–15%` Etsy/payment fees.
2. **Mid-Print Runouts & Forgotten Spools:** Without deducting grams from each color spool after printing, makers start a 12-hour print on a nearly empty spool.
3. **Manual Data Entry Fatigue:** Typing print times and per-color filament weights manually for multi-plate projects gets tedious fast.

## 2. Exploitable Feature Gaps
- **1-Tap Offline `.3mf` & `.gcode` Importer:** Pick a sliced file via Android SAF—instantly fills total print time, per-slot filament grams, and material type locally without typing.
- **Smart Spool Ledger with Tare Presets:** Tracks color swatches, material (`PLA`/`PETG`/`ABS`/`TPU`/`ASA`), brand, empty-spool tare weight (`e.g. Bambu 250g`), and **auto-deducts grams** when a print completes.
- **Reverse Quote & Marketplace Pricing Solver:** Shows exact breakdown (`True Cost` vs `Suggested Retail Price` at `2.5×` or target margin after Etsy/Amazon/Stripe fees) and exports a clean Client Quote PDF.

## 3. Ground Reality Check
- Keep V1 purely offline via `.3mf`/`.gcode` import and manual/batch deduction—do not rely on proprietary printer cloud APIs that break on firmware updates.
