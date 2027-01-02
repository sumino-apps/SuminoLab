# Documented Product Baseline: Off-Grid Solar & Battery Load Simulator

## 1. V1 Core Scope (100% Offline, `$0` Server Cost)
1. **Interactive Appliance Load Inventory:** Pre-built catalog (fridge, laptop, Starlink, pump, fans, microwave, CPAP, tools) with surge + duty-cycle hours and custom watt/amp inputs (`Wh/day` & `Ah/day`).
2. **Battery Bank & Autonomy Sizer:** Supports `12V / 24V / 48V` systems and `LiFePO4 (80–90% DoD)` vs. `AGM/Gel/Tubular Lead-Acid (50% DoD)`, accounting for inverter efficiency loss and days of autonomy.
3. **Solar Array & MPPT `Voc` Safety Check:** Calculates panel wattage from editable Peak Sun Hours (with bundled offline regional sun-hour presets), plus series/parallel string `Vmp/Voc` cold-temp safety warnings.
4. **Inverter, Cable (`AWG`/`mm²`) & Fuse Calculator:** Computes continuous/surge VA inverter sizing, round-trip voltage-drop DC cable sizing, and recommended ANL/MIDI/breaker ratings.
5. **Multi-Build Profiles & Spec-Sheet PDF Export:** Compare `"Van Build"` vs `"Cabin Backup"`, export clean `PdfDocument` parts BOM + diagram summary, backup via SAF.

## 2. Deliberately Excluded from V1
- Live IoT Bluetooth BMS/Victron hardware telemetry pairing (keep V1 focused on universal planning & estimation).
- Grid-tie utility net-metering permit filings.
