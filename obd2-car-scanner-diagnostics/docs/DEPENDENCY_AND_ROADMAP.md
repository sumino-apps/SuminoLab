# Dependency and Roadmap: OBD2 Car Scanner & Diagnostics

## 1. Technical & Play Policy Dependencies
- **Protocols & Permissions:**
  - Bluetooth Classic (`BluetoothSocket` RFCOMM SPP UUID `00001101-0000-1000-8000-00805F9B34FB`), BLE GATT (Vgate/OBDLink), and Wi-Fi TCP (`192.168.0.10:35000`).
  - Android 12+ (`API 31+`): `BLUETOOTH_SCAN` (`neverForLocation` flag when only pairing OBD2 adapters!), `BLUETOOTH_CONNECT`. Pre-Android 12 requires runtime `ACCESS_FINE_LOCATION` for BT discovery—explain clearly in-app so users don't panic.
  - Foreground Service (optional during active logging): `FOREGROUND_SERVICE_CONNECTED_DEVICE` on Android 14+.
- **Safety & Play Policy:** Strictly warn users never to interact with live gauges while driving; keep all protocol parsing offline and accurate to Data Safety declarations.

## 2. Phased Roadmap
1. **Phase 1 (Protocol Lab & Core MVP — 6 Weeks):** Testable ELM327 AT-command & ISO-15765/ISO-9141/KWP2000 engine, Adapter Clone Tester, BT/BLE/Wi-Fi transport, DTC read/clear + offline English DTC DB, Emissions Readiness screen.
2. **Phase 2 (UX & Pro Polish — 4 Weeks):** Compose real-time gauge dashboard, Used Car Inspection PDF report, Freeze Frame, CSV data logger, Pro Billing.
3. **Phase 3 (OEM Profile Expansion):** Curated extended PID packs (Hybrid battery, transmission temp, regional makes like Maruti/Tata/Mahindra/Toyota/Ford/VW).
