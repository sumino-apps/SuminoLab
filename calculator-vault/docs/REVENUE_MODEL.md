# Revenue Model and Unit Economics

Per `D:\Calculator-Vault\docs\APP_FUNCTIONAL_SCOPE.md`, **Ads SDKs, Firebase/Telemetry, and Cloud Sync are strictly out of scope** (`$0` direct revenue currently, `$0` server cost).

## Future Optional Monetization Assessment (If Play Billing Is Added Later)

| Model | Fit | Main risk | Recommendation |
| --- | --- | --- | --- |
| **One-Time Offline Pro IAP (`$2.99–$9.99`)** | Strongest fit: unlocks Decoy PIN vault, `<activity-alias>` icon disguises, Fake Crash, and Intruder Selfie while keeping basic vault/unhide/backup free | Paywalling unhide/export or `.cvault` backup ruins user trust | Never paywall unhide or basic recovery; gate only advanced stealth extras if Billing is added later |
| **Intrusive Ad-Supported Tier** | Poor fit for zero-internet privacy promise | Adding `INTERNET` + AdMob breaks the zero-network trust moat | Keep ads out unless an explicit ad-supported strategy replaces zero-internet |
