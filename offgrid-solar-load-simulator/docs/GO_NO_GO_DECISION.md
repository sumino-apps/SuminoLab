# Off-Grid Solar, Inverter & Battery Load Simulator: Go / No-Go & Investment Decision

> **Context:** Pre-build concept for a `$0`-server offline solar, inverter, battery chemistry (`LiFePO4` / `AGM` / `Tubular`), and DC wiring simulator.

## 1. Go / No-Go Decision
**Verdict: Strong GO — High-Intent Hardware-Buyer Niche with Real Costly-Mistake Stakes, True Offline Field Need & Zero Play Policy Traps.**

- **Why GO:**
  1. **Expensive Hardware Stakes Drive High Conversion:** People spending `$1,500–$15,000` on LiFePO4 batteries, MPPT controllers, inverters, and solar panels willingly pay `$14.99–$24.99` once to avoid frying an MPPT controller from cold-weather open-circuit voltage (`Voc`) or buying an undersized cable/battery bank.
  2. **Pure Offline Engineering (`$0` Server, Zero Risky Permissions):** Competitors (*Off-Grid Solar Calculator*, *Solar Sizer*, *Gridfree*) explicitly advertise *"Works offline, zero account, zero location tracking"* because van builders and cabin installers work in remote mountains/garages. All electrical formulas run in deterministic Kotlin.
  3. **Global Tier-1 + Massive India/Emerging Tailwind:** Booming RV/van-life/home-backup culture in USA/Australia/EU **plus** massive rooftop solar & home inverter demand across India (`Tubular` vs `Lithium` backup math!).
- **Why Conditional (Quality Requirement):**
  1. **Engineering Accuracy Must Be Bulletproof:** Wrong DC cable ampacity, cold-weather `Voc` derating, or inverter surge math destroys trust and causes 1★ reviews—every formula must pass strict physics/NEC/IEC unit tests with conservative safety margins and clear disclaimers.

## 2. Pros & Cons
- **Pros:** Near-zero Play Policy risk; `$0` backend; high One-Time Pro price tolerance (`$14.99–$24.99`); zero subscription pressure; works identically for van-life, boats, cabins, and home inverter backups.
- **Cons:** Smaller install volume than mainstream lifestyle apps (though vastly higher revenue per install); requires deep electrical domain validation (`AWG`/`mm²`, DoD, inverter efficiency, temperature `Voc` coefficient).

## 3. Ground Reality (Willingness to Pay & Country Demand)
- **Top Demand Countries:** USA, Australia, Canada, UK, Germany (van-life, RV, off-grid homesteads, marine buyers paying `$14.99–$24.99` Lifetime); India, South Africa, Brazil (rooftop solar installers + home inverter sizing paying `₹299–₹499` Lifetime).
- **Tier-3 Reality:** Solar installers and home-backup buyers in India frequently search for inverter/battery sizing & rooftop calculators; supporting both **`AWG`** and **`mm²`** plus **`Tubular Lead-Acid / LiFePO4`** presets captures both Tier-1 and India cleanly!

## 4. Investment Decision
**Strong GO (Top-Tier Niche B2C/Installer Pick).** Validate all electrical equations (`Load → Battery → Inverter → MPPT Voc → DC Cable/Fuse`) with unit tests first before UI build.
