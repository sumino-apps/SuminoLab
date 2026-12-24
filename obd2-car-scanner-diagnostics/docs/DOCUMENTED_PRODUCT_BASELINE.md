# Documented Product Baseline: OBD2 Car Scanner & Diagnostics

## 1. V1 Core Scope
1. **Multi-Transport Connection Manager:** Bluetooth Classic (SPP/RFCOMM), Bluetooth Low Energy (BLE GATT), and Wi-Fi TCP socket adapters with auto-reconnect and Android 12+ (`BLUETOOTH_SCAN`, `BLUETOOTH_CONNECT`) clean UX.
2. **Built-In ELM327 Adapter & Clone Tester:** Runs AT command compatibility (`ATZ`, `ATI`, `ATSP0`, `ATDP`, latency, dropped frames) and clearly tells the user whether their dongle is genuine/high-quality or a broken clone.
3. **DTC Fault Code Scanner + Plain-English Guide:** Read & clear confirmed/pending/permanent DTCs (`P/C/B/U`), freeze-frame snapshot, and offline local SQLite database of common root causes & urgency levels.
4. **Used-Car Pre-Inspection & Emissions Readiness Check:** One-screen pass/fail check of I/M Readiness Monitors + `km/hours since codes last cleared`.
5. **Live Sensor Telemetry & Modern Compose Dashboard:** Real-time gauges + charts (RPM, coolant temp, battery voltage, fuel trims, intake air, O2 sensors, speed) with CSV trip/telemetry export.
6. **Battery-Safe Foreground Connection Service:** Keeps Bluetooth/Wi-Fi telemetry alive cleanly if screen turns off during a drive (`foregroundServiceType="connectedDevice"` with clear persistent notification).

## 2. V2 Expansion
- Vehicle-specific extended PID profiles (Toyota/Lexus Hybrid battery, Ford, VAG, Hyundai/Kia, Tata/Mahindra/Maruti/Suzuki regional profiles).
- Custom PID CSV importer + Android Auto dashboard screen (subject to strict Play Car App Library safety guidelines).
