# Market Research, Feature Gaps & Ground Reality: Vehicle Maintenance & Fuel Log

## 1. Demand & User Segments
1. **Everyday Car & Bike Owners:** Want quick mileage (km/L or MPG) calculation, monthly fuel spend, and never forgetting oil changes, tire rotations, insurance, or emission renewals.
2. **EV & Plug-in Hybrid Owners:** Need kWh tracking alongside occasional fuel, charging cost comparison (home tariff vs. DC fast charger), and efficiency (`km/kWh` or `Wh/km`).
3. **Rideshare & Delivery Drivers (Uber, Ola, DoorDash):** Track net profit by logging fuel/charging + maintenance against daily earnings and distance.

## 2. What Competitors Miss (Exploitable Gaps)
- **Subscription Fatigue on Static Local Data:** Users resent paying monthly fees just to record their own odometer and fuel receipts locally.
- **No-Account Frictionless Onboarding + Import:** Requiring forced sign-in before logging the first fill-up causes instant abandonment. Supporting CSV import from *Fuelio* and *Drivvo* removes switching friction.
- **Digital Glovebox & Renewal Alerts:** Storing photos/PDFs of insurance policies, registration (RC), service invoices, and warranty cards with expiry notifications creates sticky multi-year retention.
- **Clean Bi-Fuel / Hybrid / EV Math:** Many legacy apps bolt EV charging awkwardly onto liters/gallons formulas instead of treating kWh, CNG, petrol, and diesel as first-class energy units.

## 3. Ground Reality Check
- **Usage Frequency Is Moderate (2–6 Opens/Month):** Unlike daily social or habit apps, users open a fuel log mostly at the fuel pump or after a workshop visit. Therefore:
  - **Ad-only monetization struggles** because monthly ad impressions per user are small.
  - **Paid utility unlocks (Lifetime Pro, Multi-Vehicle, PDF Expense Report, Receipt OCR/Glovebox)** generate dramatically higher LTV than banner ads.
- **Backup Trust Is Existential:** Losing 3 years of vehicle service history when switching phones destroys trust permanently. Automated Google Drive SAF / local JSON+CSV export is mandatory before launch.
