# Dependency and Roadmap: Wi-Fi & Network Analyzer

## 1. Platform Blockers (Why Development Is Not Recommended)
- **Android 9+ Throttling:** `WifiManager.startScan()` limited to 4 times per 2 minutes in foreground; practically unusable for rapid heatmap walk-testing.
- **Android 10+ ARP/MAC Blocks:** Non-root SDK 29+ apps cannot read `/proc/net/arp`; randomized MAC addresses break device-history tracking.
- **Permission Friction:** `ACCESS_FINE_LOCATION` and Android 13+ `NEARBY_WIFI_DEVICES` prompt heavy user suspicion and Play Data Safety review questions.

## 2. Recommendation
**Do not initiate a roadmap.** Reallocate engineering capacity to higher-margin offline B2B apps.
