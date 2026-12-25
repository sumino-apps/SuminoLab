# Dependency and Roadmap: Pool, Spa & Aquarium Water Chemistry & Dosing Calculator

## 1. Technical & Play Policy Dependencies
- **Core Stack:** Kotlin 2.x, Jetpack Compose (Material 3 gauge & trend charts via Compose `Canvas`), Room (bodies of water, test logs, dosing events, maintenance schedules), `WorkManager` (`POST_NOTIFICATIONS` on Android 13+), `PdfDocument` + CSV exporter.
- **Accuracy QA Gate:** Unit-test every chemical dilution, LSI/CSI temperature-compensated equation, and Imperial/Metric conversion before shipping.
- **Play Policy Compliance:** Pure zero-risk offline calculator—no location, health, AI, or native `.so` pitfalls.

## 2. Phased Roadmap
1. **Phase 1 (Chemistry Engine & Calculator MVP — 3 Weeks):** Volume calculators, Pool/Spa/Aquarium presets, single-screen LSI/CSI + chemical strength dosing math, unit tests.
2. **Phase 2 (Logs, Trends & Pro — 2–3 Weeks):** Multi-profile Room history, parameter trend charts, maintenance reminders, PDF/CSV report + Drive SAF backup, Play Billing One-Time Pro.
