# Documented Product Baseline (Pre-Build Concept)

No codebase, manifest, or UI exists yet. Recommended V1 architecture:
- **Local Ledger (Room + Encrypted Backup):** Multi-account/wallet tracking, categories, recurring bills, monthly budgets, CSV/PDF/Excel export, local encrypted backup.
- **Zero-Cost On-Device Smart Capture:**
  - **Receipt Scanner:** ML Kit Document Scanner + On-Device Text Recognition (`$0` API cost).
  - **Opt-In Notification Parser:** `NotificationListenerService` matching local UPI/bank notification templates strictly on-device (ignoring OTPs/promos, **no `READ_SMS`**).
  - **Quick Voice / Natural-Language Parser:** Local parser / on-device Gemini Nano where available (no cloud bill per entry).
