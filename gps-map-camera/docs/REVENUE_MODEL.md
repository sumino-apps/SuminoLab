# Revenue Model and Unit Economics

Actual revenue, SKU prices, conversion, retention, and costs for `com.sumino.geotagphoto.mapgpscamera.gpsvideo` have not been supplied. Earnings and profitability are not established.

## Documented Existing Model

The public Play listing shows **Contains ads** and **In-app purchases**. [S1] Live ad placements, SKU tiers (subscriptions vs. one-time Pro/lifetime), and purchase restore behavior are unverified.

## Assessment of Monetization Options

| Model | Fit | Main risk | Recommendation |
| --- | --- | --- | --- |
| **Ads (Banner / Interstitial / Rewarded)** | Free casual & occasional users | Interstitials blocking quick field capture hurt retention and ratings | Keep ads at natural post-save transitions; never interrupt camera launch |
| **Pro / Ad-Removal IAP or Subscription** | Repeat field workers, property managers, delivery teams | Unclear Pro value or broken purchase restore | Strongest fit; offer clear Pro benefits (no ads, custom templates, project folders, watermark-free/PDF export) |
| **Paid app upfront** | Low-friction utility acquisition is lost | Users cannot test GPS accuracy on their device first | Not preferred |

## Customer Flow Principles

1. **Zero friction to first capture:** Let the user open the camera and take a stamped photo before showing any paywall or interstitial.
2. **Predictable ad transitions:** Never show an interstitial on app load/exit or right when a field worker is trying to snap consecutive photos.
3. **Clear Pro value:** Make it obvious what Pro unlocks (ad removal, custom branding/templates, batch/PDF tools) and ensure purchase restore works reliably.

## Data Needed for Assessment (Last 90 Days)

Before changing pricing, ad frequency, or investing in UI/marketing, collect aggregated 90-day data:
- DAU / MAU and D1 / D7 / D30 retention cohorts
- Top countries and acquisition sources
- Served ad impressions, eCPM by format/country, and total ad revenue
- IAP / subscription SKU prices, conversion, refunds, and active subscriptions
- Crash-free / ANR rate and weekly maintenance hours
