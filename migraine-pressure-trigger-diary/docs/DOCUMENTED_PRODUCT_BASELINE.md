# Documented Product Baseline: Migraine & Barometric Pressure Trigger Diary

## 1. V1 Core Scope (100% Offline-First, `$0` Server Cost)
1. **Photophobia-Safe OLED UI & 2-Tap Logger:** Pure black/amber theme with a Home-Screen Glance Widget (`Start / End Attack`) and deferred detail completion.
2. **Hardware Barometric Pressure Sampler:** Periodic WorkManager reading of `Sensor.TYPE_PRESSURE` (hPa/inHg) with `3h / 6h / 12h / 24h` pressure-drop delta detection + graceful fallback when sensor is absent.
3. **Triggers, Sleep & Medication Log:** Quick tags (caffeine, dehydration, skipped meal, screen glare, poor sleep, stress, cycle tag) + acute vs. preventive meds with relief timing.
4. **Medication-Overuse & Pattern Dashboard:** Monthly pill-day counters + transparent statistical co-occurrence charts (`no diagnosis claims`).
5. **Neurologist PDF & CSV Export + Encrypted SAF Backup:** Clean clinic summary `PdfDocument`, raw CSV export, and optional biometric app lock.

## 2. Deliberately Excluded from V1
- Mandatory user accounts, social community forums, or cloud health servers.
- Unvalidated medical diagnosis claims, AI symptom prescribing, or paid weather-forecast subscription APIs.
