# Revenue Model and Unit Economics: LifeDocs – Personal Document Manager

## 1. Cost Profile
- **V1 Infrastructure Cost:** `$0/month` (`ML Kit Document Scanner` & `Text Recognition` run on-device, Room FTS DB, Keystore AES-GCM local vault, Drive SAF encrypted export).

## 2. Recommended Monetization Adjustment (From Spec Table)
- **Trust Guardrail:** Spec proposes *"Ad-supported Free vs. Ad-free Premium"* while explicitly warning *"Keep sensitive content away from advertising SDKs and do not show ads inside the vault."* Because almost every screen touches sensitive life docs, **keep ads strictly optional/minimal (or zero-ad free cap) and rely on clear Pro conversion**:
  - **Free Tier:** Single personal profile, unlimited manual/scanned docs up to `25–30` vaulted/tracked items, basic PDF merge/image-to-PDF, up to `5` active expiry reminders.
  - **LifeDocs Family Pro (`$14.99–$24.99` One-Time Lifetime or `$2.99/mo` / `$14.99/yr` Tier-1; `₹249–₹399` Lifetime India):**
    - Unlimited documents, Family Member profiles & Smart Document Kits.
    - Full OCR Smart Detection + Full-Text Search across all scanned PDFs.
    - Permanent Pixel-Verified Redaction Sharing + PDF Signatures & Password Protection.
    - Batch scanning, unlimited expiry/warranty schedules & automated encrypted Drive SAF backup.
