# Documented Product Baseline: Medication Reminder & Health Diary

## 1. V1 Core Scope (Offline-First, Zero Ads, High Reliability)
1. **Flexible Medication Scheduling:** Daily, multiple times/day, specific days of week, every `N` days/hours, cycle schedules (e.g., 21 on / 7 off), and PRN ("As Needed") meds with dosage & food instructions ("Before/After meal").
2. **Rock-Solid Alarm & Snooze Engine:** `AlarmManager` exact-alarm handling (with clear user permission onboarding for `SCHEDULE_EXACT_ALARM` + `POST_NOTIFICATIONS` + OEM battery-check card), full-screen/high-priority notification actions (`Taken`, `Snooze 15m`, `Skip`).
3. **Refill & Stock Inventory Counter:** Tracks remaining pills/ml and notifies at customizable low-stock thresholds.
4. **Health & Vitals Diary:** Log Blood Pressure, Blood Glucose, Weight, Heart Rate, Temperature, and custom symptom/side-effect notes.
5. **Doctor-Ready PDF Adherence & Vitals Report:** Clean 7/30/90-day adherence % + vitals chart table exportable offline via `PdfDocument`.
6. **Private Local & Google Drive SAF Backup:** No forced cloud account; user controls encrypted/local or personal Google Drive backup.

## 2. Deliberately Excluded from V1
- Unverified clinical drug-to-drug interaction checkers (regulatory/Play Health risk).
- Cloud-based remote caregiver push sync (*Medfriend* equivalent) — defer to V2 behind explicit privacy consent, cloud security, and Play Account Deletion compliance.
