# Shift Work Calendar & Overtime Pay Calculator: Go / No-Go & Investment Decision

> **Context:** Pre-build concept for an Android rotating Shift Work Calendar, Hour Tracker & Overtime Payroll Calculator. No code or UI has been built yet.

## 1. Go / No-Go Decision
**Verdict: Strong Conditional GO — High-Retention, `$0` Server Cost Utility with Zero Native/AI/Policy Traps.**

- **Why GO:**
  1. **Clear Incumbent Frustration:** *NurseGrid* forces mandatory account creation, suffers Android sync/notification lag, and pivoted heavily toward corporate *NurseGrid Manager* (`~$5/user/mo`); generic *Work Log* apps spam obnoxious full-screen ads, look dated, and force recurring monthly subscriptions on simple hour math; *SuperShift* gates deep earnings tracking and exports behind Pro.
  2. **Pure Kotlin / Compose Speed & `$0` Server Cost:** Zero C++/AI `.so` headaches, zero background GPS tracking, zero Health Policy risk—just clean Material 3 calendars, custom rotation patterns, Glance Home Widgets, exact pay/overtime formulas, and PDF/CSV payslip verification exports.
  3. **High Real-World Value (Payslip Errors):** Shift workers routinely get underpaid on night differentials, weekend penalties, unpaid break deductions, and overtime thresholds—catching even 1 missing overtime hour pays for the app 5x over!
- **Why Conditional:**
  1. **Flexible Pay & Rotation Logic:** Must handle rotating patterns (`4-on/4-off`, `Panama 2-2-3`, split shifts), multiple jobs/hourly rates, automatic break deductions, and tiered overtime (`1.5x > 8h/day` or `> 40h/week`, holiday `2x`) cleanly without overwhelming new users.

## 2. Pros & Cons
- **Pros:** `$0` backend cost; zero Play Policy minefields; high multi-year retention (workers check their roster weekly/daily via Home Widget); works globally across Tier-1 & Tier-2/3 hourly workers; strong conversion to fair One-Time Pro.
- **Cons:** Crowded search keywords (*work hours tracker*, *shift calendar*); Google Calendar two-way overlay sync requires careful local `CalendarProvider` permission handling; no hospital-wide social shift-swapping without servers (keep V1 personal/offline).

## 3. Ground Reality (Willingness to Pay & Country Demand)
- **Top Demand Countries:**
  - **Tier-1:** USA, UK, Canada, Australia, Germany (high nurse/warehouse/police/security hourly workforce with complex overtime, night/weekend penalty rates, and frequent payroll discrepancies). Strong willingness to pay `$9.99–$19.99` One-Time Pro.
  - **Tier-2 / Tier-3:** India, Philippines, Brazil, Middle East (BPO/call center night shifts, factory/hospital staff, security personnel needing shift rosters & attendance/overtime proof).
- **Tier-3 Reality:** Tier-3 users expect free core shift rosters and hate intrusive interstitial ads, **but** factory/BPO/nursing staff appreciate localized **One-Time Pro (`₹149–₹299`)** for PDF attendance & overtime claim sheets.

## 4. Investment Decision
**Fast, Safe Greenlight.** Build as a clean **Material 3 Rotating Shift Calendar + Overtime & Differential Pay Verifier** with a **"Today & Upcoming Shifts" Glance Widget** and **One-Time Pro Unlock** (avoiding subscription creep).
