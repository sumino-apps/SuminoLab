# Dependency and Roadmap: Shift Work Calendar & Overtime Pay Calculator

## 1. Technical & Play Policy Dependencies
- **Core Stack:** Kotlin 2.x, Jetpack Compose (Material 3 custom calendar grid), Room (jobs, shift templates, logged shifts, pay periods), Jetpack Glance (`2×2` / `4×2` widgets), `AlarmManager` / `WorkManager` for pre-shift reminders (`POST_NOTIFICATIONS` on Android 13+), `PdfDocument` + CSV exporter.
- **Optional Calendar Overlay:** Android `CalendarContract` read/write (strictly opt-in with runtime `READ_CALENDAR`/`WRITE_CALENDAR` only if user toggles Google Calendar mirror).
- **Play Policy Compliance:** Extremely clean—zero location permissions, zero health claims, zero AI content risks, pure Kotlin/AndroidX 16KB-safe stack.

## 2. Phased Roadmap
1. **Phase 1 (MVP — 3–4 Weeks):** Shift templates, tap-to-paint calendar + rotation generator, basic hours/pay totals, pre-shift notifications, local JSON/Drive backup.
2. **Phase 2 (Payroll Engine & Widgets — 3 Weeks):** Tiered overtime + night/weekend/holiday differential calculator, break deduction engine, Glance Home widgets, Family PNG/PDF + Timesheet CSV export, One-Time Pro Billing.
3. **Phase 3 (Power Polish):** Optional local `CalendarContract` read-only overlay + multi-job comparison dashboard.
