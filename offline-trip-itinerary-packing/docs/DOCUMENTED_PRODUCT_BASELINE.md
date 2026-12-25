# Documented Product Baseline: Offline Trip Itinerary, Document Vault & Smart Packing List

## 1. V1 Core Scope (100% Offline-First, `$0` Server Cost)
1. **Day-by-Day Offline Itinerary:** Flights/trains, hotels (check-in/out times, booking PNR, copyable address + 1-tap open in Maps), activities, and local notes—arranged chronologically by local timezone.
2. **Biometric-Locked Travel Document Vault:** Store boarding passes, e-visas, passport copies, QR codes, and insurance PDFs/images locally (`Android Keystore` / `BiometricPrompt` gate) for 1-second immigration counter access.
3. **Smart Packing Checklist Builder:** Pre-built trip-type templates (International, Business, Camping, Family) with auto-calculated clothing quantities by nights, custom categories, and "Last-Minute Before Leaving" alerts.
4. **Trip Budget & Multi-Currency Wallet:** Simple offline trip budget ledger (Home vs. Destination currency conversion via cached rates) + Shareable Itinerary Summary PDF for family/emergency contacts.
5. **Android Share-Sheet Quick Importer & Drive Backup:** Share any booking PDF/confirmation straight into the active trip + portable `.tripbak` Google Drive SAF backup.

## 2. Deliberately Excluded from V1
- Gmail OAuth automated inbox parsing (heavy Google CASA audit cost) and paid live-flight-radar APIs.
