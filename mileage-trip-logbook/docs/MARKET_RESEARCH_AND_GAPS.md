# Market Research, Feature Gaps & Ground Reality: Mileage & Trip Logbook

## 1. Why Drivers Pay `$10+/Month` in Tier-1
In the US, UK, Canada, and Australia, tax authorities (IRS, HMRC, CRA, ATO) require **contemporaneous mileage logs** with date, start/end address, business purpose, and total distance. Missing logs during an audit costs thousands of dollars—so drivers gladly subscribe to an automated app that turns daily drives into an audit-ready PDF/CSV.

## 2. Top Verified User Complaints Against Market Leaders
- **Missed Drives & Battery Drain (*MileIQ*, *Everlance*, *Driversnote*):** Android OEM battery savers silently kill background detection or fail to restart after a phone reboot.
- **Aggressive Free Trip Caps:** *Driversnote* stops at **15 trips/mo**, *Everlance* at **30 trips/mo**, and *MileIQ* at **40 drives/mo**—halfway through a busy month, drivers hit a paywall and lose tax logs.
- **Slow Sync & Clunky Expense Upsells:** Users wanting pure mileage tracking complain about bloated bank-feed integrations and forced cloud logins.

## 3. Exploitable Differentiation
1. **Car Bluetooth Auto-Start + Activity Recognition Hybrid:** Triggering an active Foreground Location session whenever the phone connects to the car's Bluetooth audio (`BLUETOOTH_CONNECT`) slashes battery drain and dramatically improves reliability on aggressive OEM phones.
2. **Offline-First Vault + Zero Bank-Login Privacy:** Freelancers prefer not linking personal bank credentials (*Everlance* model) if they only want clean IRS/HMRC mileage PDFs.
3. **Audit-Ready Multi-Rate Presets:** Pre-loaded IRS/HMRC/CRA/ATO annual mileage rates + dead-simple swipe-left (Personal) / swipe-right (Business) triage.
