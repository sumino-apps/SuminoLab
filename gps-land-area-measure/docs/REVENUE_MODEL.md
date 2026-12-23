# Revenue Model and Unit Economics

Actual revenue, impressions, eCPM, and retention for `com.sumino.gpslandareameasure.fieldarea` have not been supplied.

## Documented Current State (`MARKET_RESEARCH_AND_GAPS.md` §4.2)

- **Active Ads:** `:core:ads` (AdMob Next-Gen `1.5.0` + UMP consent + Firebase Remote Config dynamic toggles).
- **Declared-but-Unwired Billing:** `com.android.vending.BILLING` is in `AndroidManifest.xml` and `billing:9.1.0` is in `libs.versions.toml`, **but no `BillingClient` or Ad-Free purchase flow is wired yet**.

## Recommended Monetization Blueprint

| Model | Fit | Main risk | Recommendation |
| --- | --- | --- | --- |
| **Non-Intrusive Ads (Post-Action)** | Monetizes high-volume Tier-2/3 farmers | Mid-pinning interstitials cause 1-star reviews | Show interstitials **only** after completed PDF/export/save—never while tapping pins |
| **One-Time "Ad-Free / Supporter" Lifetime IAP (`$2.99–$4.99` / `₹199–₹299`)** | High appeal to brokers, valuers & emerging-market pros who reject subscriptions | Unwired `BILLING` permission risks Play review questions | Wire `BillingClient` into `AdPreferences` (`isPremium`) before release—or remove unused `BILLING` permission |
| **Predatory `$30–$100/yr` Paywall on Core Tools** | Poor fit | Direct backlash (users switch to free/competitors) | Keep measurement, Bigha, subdivision, and basic exports free |

## Data Needed for Assessment (Last 90 Days)

Collect: DAU/MAU, D1/D7/D30 retention, top countries, served AdMob impressions & eCPM by country/format, crash-free/ANR rate, and weekly maintenance hours.
