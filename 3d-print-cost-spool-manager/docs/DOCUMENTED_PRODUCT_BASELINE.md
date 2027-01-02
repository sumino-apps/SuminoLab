# Documented Product Baseline: 3D Print Cost & Spool Manager

## 1. V1 Core Scope (100% Offline, `$0` Server Cost)
1. **On-Device Slicer File Parser (`.3mf` / `.gcode`):** Streaming local parser reading Bambu Studio, OrcaSlicer, PrusaSlicer, and Cura metadata (print time, per-material grams, filament types) via Android SAF picker.
2. **True-Cost & Profit Engine:** Combines multi-spool filament cost, empty-plate/purge waste %, electricity `kWh × rate`, machine hourly wear/depreciation, failure-risk % buffer, prep/support-removal labor, and marketplace/tax fees.
3. **Filament Spool Inventory:** Visual color-swatch shelf tracking brand, material, nozzle temp notes, cost/kg, empty-spool tare weight, remaining grams bar, and low-stock threshold alerts.
4. **1-Tap Job Log & Auto-Deduct:** Log a print as Completed (or Failed) to deduct exact filament consumed from linked spools and track job history.
5. **Printer Profiles, Quote PDF & SAF Backup:** Save custom printer wattage/hourly rates, generate `PdfDocument` client quotes, and back up DB via Google Drive SAF.

## 2. Deliberately Excluded from V1
- Live printer cloud remote-control / OctoPrint / Bambu MQTT video streaming (keeps zero network fragility and zero firmware breakage).
