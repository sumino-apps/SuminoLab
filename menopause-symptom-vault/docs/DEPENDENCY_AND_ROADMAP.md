# Dependency & Roadmap: Perimenopause & Menopause Symptom Vault

## 1. Technical & Google Play Policy Dependencies
- **Google Play Health Apps & Data Safety:** Complete Health Apps Declaration accurately, disclose zero third-party data sharing, omit ad/analytics SDKs completely, and add clear *"Personal tracking log — not medical advice"* disclaimers.
- **Security & Encryption:** Encrypt local backups with `AES-256-GCM` + Android Keystore; gate app opening behind optional `BiometricPrompt`.
- **Permissions Footprint:** Zero dangerous permissions! Optional `POST_NOTIFICATIONS` strictly for discreet check-in and patch-rotation reminders.
- **16KB Native Alignment:** Pure Kotlin/Compose + Room + `PdfDocument` (verify `.so` alignment if using `SQLCipher`).

## 2. Phased Roadmap
1. **Phase 1 (Vault Schema & Privacy Core — 1–2 Weeks):** Room schema (Symptoms, Irregular Cycles, HRT/Supplements, Tags), `BiometricPrompt`, AES-GCM SAF backup.
2. **Phase 2 (Calm Logger & Trends — 2–3 Weeks):** Large-font Material 3 symptom grid, hot-flash 1-tap widget, patch-rotation reminders, neutral cycle calendar, regimen overlay charts.
3. **Phase 3 (OB/GYN PDF & Billing — 1 Week):** Clean 90-day clinic `PdfDocument`/CSV export, One-Time Pro Billing, Health Apps Policy audit.
