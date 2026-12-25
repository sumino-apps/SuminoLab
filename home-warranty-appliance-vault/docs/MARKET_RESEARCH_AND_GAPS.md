# Market Research, Feature Gaps & Ground Reality: Home Appliance, Warranty & Receipt Vault

## 1. Where Existing Apps Lose Users
1. **Aggressive Free Item Caps (*Centriq*):** Slashing free item slots forces users with 10+ home items into annual subscriptions for what feels like a simple organized folder.
2. **Over-Engineered "Everything Home" Suites (*HomeZada*):** Mixing remodeling budgets, home equity trackers, and full room valuations overwhelms people who just want *"Where is my refrigerator invoice and when does the compressor warranty expire?"*.
3. **Auto-Renewal & Portability Friction:** Users fear locking 5 years of warranty receipts inside a proprietary cloud subscription where exporting data out is painful.

## 2. Winning Feature Strategy
- **30-Second Appliance Capture:** Snap serial sticker (ML Kit OCR fills Model/Serial) + snap store invoice/warranty card -> pick warranty duration (`1 yr / 2 yr / 5 yr`) -> done!
- **"30 Days Before Warranty Expires" Alert:** Smart local notification before manufacturer/extended warranty ends so users fix lingering defects before coverage lapses!
- **1-Tap Claim & Insurance PDF Bundle:** Generates a single PDF combining the appliance photo, serial sticker crop, purchase invoice, and purchase date ready to email/WhatsApp to support or insurers.
- **Home Maintenance Mini-Log:** Track simple recurring tasks per appliance (AC filter clean, RO candle replacement, smoke detector batteries).

## 3. Ground Reality Check
- Keep data 100% portable (CSV + PDF + photo `.zip` export via Google Drive SAF) so users never fear vendor lock-in (*Centriq*'s complaint).
