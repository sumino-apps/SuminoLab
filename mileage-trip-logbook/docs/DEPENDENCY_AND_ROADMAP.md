# Dependency and Roadmap: Mileage & Trip Logbook

## 1. Critical Android & Google Play Policy Risks
- **Play Background Location Policy:** `ACCESS_BACKGROUND_LOCATION` requires proving the core feature cannot work in foreground, adding a prominent in-app disclosure modal before the runtime prompt, and submitting a Play Console screencast demonstrating the exact user flow.
- **OEM Reliability Checklist:** Must detect battery optimization (`IGNORE_BATTERY_OPTIMIZATIONS` educational guide—use Play-compliant guidance, avoid abusive exemptions), recover pending trips across `BOOT_COMPLETED`, and fuse `ActivityRecognitionClient` + GPS speed + Car Bluetooth state to avoid logging slow walks or public transit as business car drives.
- **Data Safety & Account Deletion:** If user accounts/cloud backup exist, Play requires in-app + web deletion links; local-first + Drive SAF avoids server compliance burden.

## 2. Phased Roadmap
1. **Phase 1 (Core Tracking & Tax Engine — 5 Weeks):** Room trip/vehicle/place DB, FusedLocationProvider + `FOREGROUND_SERVICE_LOCATION`, swipe-classify UI, IRS/HMRC/CRA/ATO rate tables, PDF/CSV audit report export, platform `Geocoder` + cached addresses.
2. **Phase 2 (Auto-Detection & OEM Hardening — 4 Weeks):** Car Bluetooth pairing trigger + `ActivityRecognition` + `ACCESS_BACKGROUND_LOCATION` Play-compliant disclosure/onboarding flow + multi-OEM battery setup guide.
3. **Phase 3 (Growth):** Expense receipt attachments (`CameraX`), gig-worker net-earnings summary, Pro subscription & Tax-Season Export Pass billing.
