# Dependency and Roadmap: LifeDocs – Personal Document Manager

## 1. Technical & Play Policy Dependencies
- **Core Stack (Aligned with Owner Spec):** Kotlin 2.x, Jetpack Compose (Material 3 + MVVM/Clean Architecture), Room + FTS4, Hilt, `play-services-mlkit-document-scanner` + `mlkit:text-recognition`, SAF (`OPEN_DOCUMENT`/`CREATE_DOCUMENT`), `Android Keystore` + `AES-256-GCM` streaming encryption + `BiometricPrompt`, `FLAG_SECURE` inside Vault, `WorkManager` / `AlarmManager` (`POST_NOTIFICATIONS`), Play Billing.
- **Critical Engineering Warnings:**
  1. **True PDF Redaction:** Do NOT rely on drawing black shapes over PDF text via `PdfDocument` alone—convert redacted pages into flattened bitmaps or strip underlying text objects so redacted SSN/Aadhaar/account text cannot be copy-pasted.
  2. **Encrypted Backup Key Recovery:** If using Android Keystore keys tied to hardware, export backups wrapped with a **user-chosen passphrase (Argon2id/PBKDF2)** so restoring on a brand-new phone actually decrypts!
  3. **Play Policy:** Zero `READ_EXTERNAL_STORAGE`/`MANAGE_EXTERNAL_STORAGE` (use ML Kit Scanner + SAF + Photo Picker). Verify `mlkit` 16KB `.so` alignment.

## 2. Phased Roadmap
1. **Phase 1 (Core Vault & Scanner MVP — 5 Weeks):** ML Kit Document Scanner, encrypted AES-GCM local storage + passphrase-wrapped Drive SAF backup, Room FTS OCR search, Expiry Reminders dashboard, basic Image-to-PDF / Merge / Split.
2. **Phase 2 (Family, Warranties & Smart Pro — 4 Weeks):** Family Member profiles, Smart OCR Expiry/Receipt Field Confirm sheet, Smart Document Kits, Permanent Pixel Redaction Sharing, PDF Sign/Protect, Play Billing.
