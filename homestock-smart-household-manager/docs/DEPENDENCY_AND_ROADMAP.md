# Dependency and Roadmap: HomeStock – Smart Household Manager

## 1. Technical & Play Policy Dependencies
- **Core Stack:** Kotlin 2.x, Jetpack Compose (Material 3), Room, DataStore, Hilt, `ML Kit Barcode Scanning` + `Text Recognition` (receipt OCR in Phase 2), optional `OpenFoodFacts` public API cached locally in Room + manual offline fallback, `WorkManager` (`POST_NOTIFICATIONS` on Android 13+), SAF.
- **Play Policy Compliance:** Pure offline V1 needs no broad storage permissions (`PickVisualMedia` for receipt/item photos) and no account-deletion flow. If Firebase Family Sync is enabled in V2, implement mandatory **in-app + web Account Deletion** and strict Firestore household rules! Verify ML Kit 16KB `.so` alignment.

## 2. Phased Roadmap
1. **Phase 1 (Grocery-First + Expiry MVP — 4–5 Weeks):** Smart Grocery Lists + WhatsApp/text export, 1-tap Purchase-to-Stock checkout, Duplicate Purchase Warning, Inventory Locations + Multi-Batch Expiry Tracker, ML Kit Barcode + Local Catalog, Use-It-First Dashboard, Waste Log.
2. **Phase 2 (OCR, Meals & Optional Cloud Sync — 3–4 Weeks):** Receipt OCR importer, Recipe Ingredient Checker, Recurring Supply reminders, Drive SAF backup, Play Billing Pro, and optional paid Firebase Family Sync.
