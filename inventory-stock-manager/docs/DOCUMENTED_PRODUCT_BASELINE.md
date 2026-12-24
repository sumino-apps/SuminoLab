# Documented Product Baseline: Inventory & Stock Manager

## 1. V1 Scope (Offline-First Single Device, `$0` Server Cost)
1. **Visual Folder Hierarchy:** Organize stock by Warehouse -> Aisle/Shelf -> Bin or Van/Room with item thumbnails and total stock valuation.
2. **Continuous CameraX + ML Kit Barcode/QR Scanner:**
   - Supports EAN-13, UPC-A, Code 128, QR, DataMatrix offline.
   - **Quick Adjust Mode:** Continuous scan-to-add (`+1`/`+N`) or scan-to-deduct (`-1`/`-N`) with haptic/beep confirmation and instant stock movement history.
3. **Custom QR / Barcode Label Generator:** Generate printable PDF sticker sheets (A4 / Letter grid) for items that lack manufacturer barcodes.
4. **Low-Stock & Expiry Alerts:** Threshold rules per SKU with a dedicated "Reorder List" and optional batch expiry tracking (useful for groceries/clinics).
5. **Stock Audit Trail & Exports:** Full Stock-In / Stock-Out / Adjustment log; export item catalogs, valuations, and reorder lists to **CSV / Excel-compatible CSV** and **Visual PDF Catalogs** (shareable via email/WhatsApp).
6. **Bulletproof Backup & Restore:** Google Drive SAF / local encrypted `.zip` bundle preserving both SQLite/Room records and compressed product thumbnails.

## 2. V2 Expansion (Paid Cloud Sync Tier)
- Multi-user team roles (Admin vs. Warehouse Picker) synced via Firestore/Supabase only when validated by profitable V1 single-device traction.
