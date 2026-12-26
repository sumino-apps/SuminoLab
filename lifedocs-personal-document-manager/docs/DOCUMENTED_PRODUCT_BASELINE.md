# Documented Product Baseline: LifeDocs – Personal Document Manager

## 1. Owner Specification Summary (`LifeDocs` 3-Page Brief)
- **Navigation:** 5 core destinations — `Home`, `Documents`, `Scan`, `Reminders`, `Vault`.
- **Module 1 (Document Scanner):** Camera + gallery import, auto edge/perspective crop, front-and-back ID card layout, enhancement filters, on-device ML Kit OCR & searchable PDF creation.
- **Module 2 (Document Organizer):** Custom/nested folders, tags, favorites, version history, rich life categories (Identity, Education, Medical, Insurance, Banking, Property, Employment, Receipts), Room FTS OCR search & duplicate detection.
- **Module 3 (PDF Tools):** Image <-> PDF, merge, split, compress, rotate, reorder, extract pages, signatures/watermarks, annotations, PDF password protection.
- **Module 4 (Expiry Reminders):** Passport, driving license, insurance, visa, vehicle RC, warranties, memberships with advance alerts & calendar integration.
- **Module 5–7 (Receipts, Vault & Family):** Receipt merchant/price OCR + return/warranty deadlines; AES-GCM biometric PIN vault with screenshot prevention (`FLAG_SECURE`) & auto-lock; separate Family Member profiles.
- **Module 8 (Unique Smart Features):** Smart OCR field detection, Document Health Dashboard, Smart Document Kits, Permanent Redaction Sharing, Document Lifecycle Tracker.

## 2. Recommended V1 MVP vs. V2 Phasing
- **Phase 1 MVP (Matches Spec Section 12 + Tight Focus):** Scanner (`ML Kit Document Scanner`), Organizer + Room FTS OCR search, Expiry Reminders (`WorkManager`), AES-GCM Biometric Vault (`FLAG_SECURE`), Receipt/Warranty Expiry, Basic PDF Merge/Split/Password, Encrypted Local/Drive SAF Backup.
- **Phase 2 V2 (High Effort / Polish):** Permanent Pixel Redaction Sharing, Family Profiles, Smart Document Kits, PDF Signatures/Form Filling, Optional Encrypted Cloud Sync.
