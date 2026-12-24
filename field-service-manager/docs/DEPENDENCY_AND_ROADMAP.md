# Dependency and Roadmap: Field Service Manager

## 1. Technical & Play Policy Dependencies
- **Core Stack:** Kotlin 2.x, Jetpack Compose (Material 3 + signature pad Canvas), Room (clients, equipment, jobs, quotes/invoices, price book), `PdfDocument` multi-template engine, Android Photo Picker (`PickVisualMedia`) + `CameraX`, WorkManager/`AlarmManager` for recurring AMC/job notifications (`POST_NOTIFICATIONS` on Android 13+).
- **Play Policy Compliance:** Clean offline B2B utility—no sensitive background location, no health claims, no unverified financial brokerage features.

## 2. Phased Roadmap (Strict Solo-First Scope)
1. **Phase 1 (Solo CRM + Job Calendar — 4 Weeks):** Client & equipment profiles, Job Schedule agenda, Price Book, Work Order tracker, local + Drive SAF backup.
2. **Phase 2 (Quotes, Signatures & PDF Invoices — 3 Weeks):** Quote -> 1-tap Invoice conversion, Before/After job photo attachments, Customer Signature pad, branded PDF export, Play Billing Pro unlock.
3. **Phase 3 (AMC & Retention — 2 Weeks):** Recurring annual/quarterly maintenance reminders (e.g., HVAC/RO/pest-control follow-ups) + Unpaid Invoice aging dashboard + CSV tax export.
