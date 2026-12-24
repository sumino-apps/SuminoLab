# Dependency and Roadmap: Medication Reminder & Health Diary

## 1. Critical Play Policy & Android OS Dependencies
- **Google Play Health Apps Policy:**
  - Complete Play Console **Health Apps Declaration** accurately (classify strictly under Medication / Personal Health Record & Reminders; explicitly state the app does **not** provide medical advice, diagnosis, or clinical interaction screening).
  - Zero third-party ad SDKs touching sensitive health events; clean Privacy Policy and Data Safety alignment.
- **Android Exact Alarm & OEM Reliability:**
  - `POST_NOTIFICATIONS` (Android 13+), `SCHEDULE_EXACT_ALARM` (Android 12–14+ user-grant onboarding flow — explain clearly why exact timing matters for medicine), `RECEIVE_BOOT_COMPLETED` + `MY_PACKAGE_REPLACED` alarm rescheduling, and an in-app **Alarm Reliability Self-Test + OEM Battery Whitelist Guide** (Samsung/Xiaomi/OnePlus/Vivo).

## 2. Phased Roadmap
1. **Phase 1 (Core Reliability MVP — 4 Weeks):** Room medication/dose/stock/vitals schema, exact `AlarmManager` scheduler + boot recovery + Notification actions (`Taken`/`Snooze`/`Skip`), Refill Counter, OEM Alarm Test tool.
2. **Phase 2 (Health Diary, Family & Doctor Reports — 3 Weeks):** Vitals & Symptom Diary, multi-profile family switching, Doctor PDF Report generator, Google Drive SAF backup, Zero-Ad Lifetime Plus Billing.
3. **Phase 3 (Optional V2 Cloud Caregiver Mode):** Encrypted opt-in remote caregiver alert relay only after validating Play Health compliance & server unit economics.
