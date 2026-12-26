# Revenue Model and Unit Economics: HomeStock – Smart Household Manager

## 1. Cost Profile
- **V1 Offline Infrastructure Cost:** `$0/month` (Room DB, ML Kit Barcode Scanner, optional free OpenFoodFacts REST lookup cached locally, `WorkManager` expiry alerts, Drive SAF backup).
- **V2 Optional Family Sync Cost:** Keep Firebase Realtime/Firestore sync strictly behind a paid **Family Cloud Plan** (covering auth/storage/Play Account Deletion ops) so free single-device users cost `$0`!

## 2. Recommended Monetization
- **Free Tier (Light Non-Intrusive Ads):** Unlimited grocery lists, up to `150–250` inventory items, basic expiry reminders, ML Kit barcode entry, Duplicate Purchase Warning.
- **HomeStock Pro:**
  - **Solo Lifetime (`$9.99–$14.99` Tier-1 / `₹199–₹299` India):** Unlimited inventory items & locations, Purchase-to-Stock + Receipt OCR parser, Waste & Monthly Restock Cost Analytics, Meal-to-Missing-Ingredients matcher, CSV export & Drive SAF backup, zero ads.
  - **Optional Family Cloud Sync Pass (V2, `$1.99/mo` or `$12.99/yr`):** Shared real-time household grocery lists & pantry sync across partner/family phones.
