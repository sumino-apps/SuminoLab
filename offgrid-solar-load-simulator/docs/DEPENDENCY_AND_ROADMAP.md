# Dependency & Roadmap: Off-Grid Solar & Battery Load Simulator

## 1. Technical & Google Play Policy Dependencies
- **Minimal Permissions:** Zero location, camera, mic, or storage permissions needed! Bundle lightweight static latitude/peak-sun-hour table locally so users simply tap a city/region or adjust slider offline.
- **Physics & Electrical Unit Testing:** Pure Kotlin domain calculator (`Wh/day`, Peukert/DoD, inverter surge, temperature-compensated `Voc = Voc_stc * (1 + coeff * (Tmin - 25))`, `Vdrop = 2 * L * I * R`) covered by exhaustive unit tests + NEC/IEC reference checks.
- **Liability Disclaimer:** Prominent non-licensed-engineer planning estimate notice in About/PDF footer.

## 2. Phased Roadmap
1. **Phase 1 (Physics Domain Core — 1–2 Weeks):** Build pure Kotlin solar/battery/wire/fuse calculation engine + 100% unit test coverage against reference engineering charts.
2. **Phase 2 (MVP App — 3 Weeks):** Interactive Appliance Load Switchboard, Battery & Solar Array Canvas cards, `Voc` safety alerts, multi-unit (`AWG`/`mm²`) support.
3. **Phase 3 (Pro & Export — 1–2 Weeks):** 4-season tilt angle helper, `PdfDocument` Parts BOM + Schematic export, Drive SAF backup, Play Billing.
