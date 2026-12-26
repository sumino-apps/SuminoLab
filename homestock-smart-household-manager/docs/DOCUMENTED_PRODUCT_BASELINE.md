# Documented Product Baseline: HomeStock – Smart Household Manager

## 1. Owner Specification Summary (`HomeStock` 3-Page Brief)
- **Navigation:** `Home`, `Inventory`, `Shopping Lists`, `Scan`, `Insights`.
- **Modules:** Household Inventory (Pantry, Fridge, Freezer, Bathroom, Storage; multi-batch expiry dates), Smart Grocery Lists (`List-to-Inventory` checkout, shareable/synced lists), Expiry & Restock Tracker (use-first dashboard, low-stock triggers), Barcode & Receipt OCR Scan (ML Kit), Expense Tracker & Monthly Restock Estimate, Meal/Recipe Ingredient Matching & Recurring Supplies (filters/cleaning), Waste Tracking & Duplicate Purchase Warnings.

## 2. Recommended V1 MVP vs. V2 Phasing
- **Phase 1 MVP (Offline-First, `$0` Server Cost):** Smart Grocery Lists + WhatsApp/Text Share, **Purchase-to-Stock 1-Tap Checkout**, Duplicate Purchase Warning, Inventory Locations + Multi-Batch Expiry Countdown, ML Kit Barcode Scan + Local Product Memory (+ optional OpenFoodFacts lookup), Use-It-First Home Dashboard, Basic Spend & Waste Log, Drive SAF backup.
- **Phase 2 V2 (Paid Family/Advanced Tier):** Receipt OCR item parser, Meal Recipe-to-Missing-Ingredients matcher, Recurring Supply Cycles, and optional **Firebase Household Family Sync** (with strict household-scoped rules & Account Deletion compliance).
