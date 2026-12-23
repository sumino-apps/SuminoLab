# Revenue Model and Unit Economics

Actual live revenue, impressions, eCPM, and conversion for `com.sumino.gpscoordinates.savecurrentlocation.gpssave` have not been supplied.

## Documented Current Model (`README.md` & `DEEP_MARKET_AND_PROJECT_RESEARCH.md`)

- **Ads:** AdMob Next-Gen + Unity Ads interstitial fallback with Google UMP consent.
- **Lifetime Pro IAP (`lifetime_gps_save_sumino`):** Gates ad removal, `30+` route sessions (`MAX_FREE_ROUTE_SESSIONS`), and route KML/CSV export—while keeping basic saving, 1-tap copy/share, GPX export, widget, parking meter, and straight-line/polygon measure free.

## Monetization & Ad-Pacing Rules (`DEEP_MARKET_AND_PROJECT_RESEARCH.md` §5.2)

| Model | Fit | Main risk | Recommendation |
| --- | --- | --- | --- |
| **Lifetime Pro IAP (Primary)** | High alignment with utility buyers who reject monthly subscriptions | Low visibility if Pro CTA contrast (`W2`) or hidden tools aren't fixed | Fix Pro CTA contrast; surface Measure, Park Car & KML/CSV exports clearly |
| **Non-Intrusive Ads (Banner / Post-Action Interstitial)** | Monetizes casual Tier-2/3 free users | Firing interstitials during urgent `SaveLocation` (parking) or `Measure` pin-tapping causes 1-star uninstalls | Strictly keep interstitials out of urgent parking/save/measure actions |

## Data Needed for Assessment (Last 90 Days)

Collect: DAU/MAU, D1/D7/D30 retention, feature split (Save/Coords vs Parking vs Measure vs Route vs Widget), AdMob/Unity eCPM by country, `lifetime_gps_save_sumino` conversion & refunds, and crash-free/ANR rate.
