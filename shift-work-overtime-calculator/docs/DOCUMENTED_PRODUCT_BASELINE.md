# Documented Product Baseline: Shift Work Calendar & Overtime Pay Calculator

## 1. V1 Core Scope (Offline-First, `$0` Server Cost)
1. **Visual Color-Coded Shift Calendar:** Fast tap-to-paint shifts (Day, Night, Evening, Off, PTO/Vacation, Sick) plus repeatable **Rotation Pattern Generator** (`4-on/4-off`, `3-on/3-off`, `Panama`, custom `N`-day cycles).
2. **Flexible Pay & Overtime Engine:**
   - Multiple job profiles with distinct base hourly rates.
   - Automatic break deduction rules (`30 min` unpaid after `6h`), daily & weekly overtime thresholds (`1.5x` / `2x`), night-shift & weekend differentials (`+$3/hr` or `+25%`), and fixed shift bonuses.
3. **Quick Clock-In / Clock-Out Timer + Manual Adjustment:** Live work session timer (notification-backed, zero background GPS!) alongside manual retrospective entry.
4. **Glance Home-Screen Widgets:** Upcoming shifts strip + current pay-period estimated hours & gross earnings.
5. **Payslip Verification & Family Share Exports:** Clean Monthly Shift Calendar PNG/PDF for family + Pay-Period Timesheet CSV/PDF for employer payroll disputes + Google Drive SAF backup.

## 2. Deliberately Excluded from V1
- Hospital/enterprise team scheduling portals (*NurseGrid Manager*) or biometric GPS geofence clock-in (keeps server cost `$0` and avoids Play Background Location hurdles).
