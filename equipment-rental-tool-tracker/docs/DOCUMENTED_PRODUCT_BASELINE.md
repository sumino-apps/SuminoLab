# Documented Product Baseline: Equipment Rental & Tool Return Tracker

## 1. V1 Core Scope (100% Offline, `$0` Server Cost)
1. **Owned Tools & Rented Gear Registry:** Separate tabs for **Owned Tools** (serial, purchase value, truck/site custody, service due) and **Active Rentals** (yard contact, daily/weekly rate, return deadline, accrued cost).
2. **Fast ML Kit QR / Barcode Check-In & Check-Out:** Assign item to a Person, Truck/Van, or Jobsite in 2 taps; works fully offline.
3. **Printable QR Sticker Sheet PDF:** Auto-generate durable A4/Letter grid sheets of numbered QR labels using `PdfDocument`.
4. **Rental Return Countdown & Alerts:** Configurable `48h / 24h / Morning-Of` local reminders highlighting overdue rentals and estimated extra daily fee.
5. **Checkout Condition Photos & Custody PDF:** Downsampled before/after condition snapshots, exportable handoff/audit PDF & CSV, and SAF Drive backup.

## 2. Deliberately Excluded from V1
- Paid cloud real-time multi-device team sync (explore Google Drive shared folder or lightweight paid sync tier in V2).
- RFID/Bluetooth hardware beacon integrations or full warehouse SKU/POS inventory.
