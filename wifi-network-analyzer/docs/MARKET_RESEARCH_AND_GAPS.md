# Market Research, Feature Gaps & Ground Reality: Wi-Fi & Network Analyzer

## 1. Why Android Killed Indie LAN & Wi-Fi Scanner Economics
Between Android 9 and Android 14+, Google systematically tightened network/location privacy controls:
1. **Wi-Fi Scan Throttling (Android 9+):** Caps foreground apps at **4 Wi-Fi scans per 2 minutes** (once every 30s on average)—ruining live room-to-room AP walk-testing unless users manually toggle Developer Options.
2. **ARP & MAC Restrictions (Android 10+):** Apps targeting SDK 29+ lose direct `/proc/net/arp` read access; devices use randomized private MACs, making "Intruder Detection" and persistent device naming unreliable without a router/agent or dedicated hardware box (like *Fingbox*).
3. **Location Permission Friction:** Users get suspicious when a "Wi-Fi tool" asks for Precise Location (`ACCESS_FINE_LOCATION`).

## 2. The Free-Zero-Ad Ceiling
- **Ubiquiti *WiFiman*** (`10M+`, `4.7★`) subsidizes development via Ubiquiti enterprise networking hardware sales—giving end users speed tests, channel graphs, and BLE/Wi-Fi diagnostics **completely free with zero ads**.
- **VREM *WiFi Analyzer*** gives enthusiasts 2.4/5/6 GHz channel graphs **completely free, open-source, and ad-free**.
- Trying to monetize an inferior Android-throttled scanner with ads or subscriptions leads directly to 2–3★ reviews compared against *WiFiman*.
