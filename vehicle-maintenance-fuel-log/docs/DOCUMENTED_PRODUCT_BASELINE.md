# Documented Product Baseline: Vehicle Maintenance & Fuel Log

## 1. MVP Scope (V1 — Offline-First, Zero Login Wall)
1. **Multi-Vehicle Garage:** Cars, motorcycles/scooters, EVs, hybrids, and bi-fuel (Petrol + CNG/LPG) profiles with custom unit preferences (km/mi, L/gal/kWh/kg, currency).
2. **10-Second Log Flow:** Fast entry for Full/Partial fill-ups, EV charging sessions (`kWh`, tariff, charger type), service/repair entries, and fixed expenses (insurance, tax, tolls, EMI).
3. **Smart Maintenance Reminders:** Dual-trigger alerts based on **Date interval** (e.g., every 6 months) OR **Estimated/Logged Odometer** (e.g., every 10,000 km using average daily km pacing).
4. **Digital Glovebox:** Local Scoped-Storage photo/PDF vault for insurance, registration, warranty slips, and workshop bills—with expiry reminders.
5. **Analytics & Ownership Reports:** Fuel efficiency trend (`km/L`, `L/100km`, `MPG`, `km/kWh`), cost per km/mile, category breakdown, CSV/PDF export.
6. **Competitor Importer & Backup:** One-tap Google Drive SAF backup + CSV import templates compatible with *Fuelio* and *Drivvo*.

## 2. Deliberately Excluded from V1
- Crowdsourced live gas-station price maps (high staleness complaints in *Fuelio*).
- Always-on background GPS auto-trip detection (triggers strict `ACCESS_BACKGROUND_LOCATION` Play review; keep V1 manual/odometer-based or optional OBD/Bluetooth later).
- Custom multi-tenant cloud backend (unnecessary server cost).
