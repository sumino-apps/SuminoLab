# Documented Product Baseline: Mileage & Trip Logbook

## 1. Two Architecture Paths (Play Policy Risk Control)
- **Path A (Safer V1 Launch — Foreground Session + Car Bluetooth Reminder):** Uses 1-tap "Start Trip" or Bluetooth car-connect notification trigger (`FOREGROUND_SERVICE_LOCATION`). Avoids `ACCESS_BACKGROUND_LOCATION` Play review rejection while guaranteeing zero missed trips when explicitly active.
- **Path B (Full *MileIQ* Auto-Detect Parity):** Declares `ACCESS_BACKGROUND_LOCATION` + `ACTIVITY_RECOGNITION` + `RECEIVE_BOOT_COMPLETED` + `FOREGROUND_SERVICE_LOCATION`. Requires Play Console permission declaration video + strict OEM battery-optimization onboarding wizard.

## 2. Core Functional Baseline
1. **One-Swipe Trip Classification:** Business, Personal, Medical/Charity, Commute, with custom tax rates (IRS/HMRC/CRA/ATO or custom employer rate).
2. **Saved Named Places:** Label "Home", "Office", "Client A" once so future trips auto-tag business purposes and protect privacy.
3. **Start/End Address Resolution & Route Map:** Lightweight geocoding on trip start/end (using Android `Geocoder` first to minimize paid Maps API cost) + saved polyline summary.
4. **Odometer Snapshots & Vehicle Profiles:** Record start/end-of-year odometer readings required for tax audits.
5. **Audit-Ready IRS/HMRC PDF & CSV Exports:** Clean monthly/yearly tax logbook reports + client/employer reimbursement sheets.
