# Dependency & Roadmap: Migraine & Barometric Pressure Trigger Diary

## 1. Technical & Google Play Policy Dependencies
- **Google Play Health Apps Policy:** Submit accurate Health Apps Declaration, include clear *"Tracking tool only — not a medical device or diagnostic tool"* disclaimers, and publish matching privacy policy.
- **Sensor & Battery Reliability:** Check `PackageManager.FEATURE_SENSOR_BAROMETER` / `Sensor.TYPE_PRESSURE` gracefully; sample via low-frequency WorkManager (`every 1–3 hrs`, zero wake-lock abuse).
- **Permissions Footprint:** Zero dangerous runtime permissions needed in V1! Optional `POST_NOTIFICATIONS` only for pressure-drop or deferred-log reminders.
- **16KB Native Alignment:** Pure Kotlin/Compose + Room + `PdfDocument` — zero native `.so` alignment risks.

## 2. Phased Roadmap
1. **Phase 1 (Barometer & Data Engine — 1 Week):** Room schema, `TYPE_PRESSURE` sampling + graceful missing-sensor fallback, unit tests on delta calculations.
2. **Phase 2 (OLED MVP & Widget — 2–3 Weeks):** Pure-black/amber UI, 2-tap deferred logging, Glance widget, medication-overuse counter, transparent correlation views.
3. **Phase 3 (Clinic PDF & Play Billing — 1 Week):** 1-page neurologist `PdfDocument`, encrypted SAF backup, One-Time Pro Billing + Health declaration review.
