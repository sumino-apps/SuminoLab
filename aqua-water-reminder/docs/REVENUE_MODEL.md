# Revenue Model and Unit Economics

Actual revenue, conversion, retention, and costs for `com.sumino.aqua.water.reminder` have not been supplied.

## Documented Current Posture (`PROJECT_OVERVIEW.md` A1 & `store-listing/` listing Markdown)

- **Currently 100% Free & Ad-Free:** Ads and billing SDKs are declared in the project for future use, **but are inactive** (`AD_ID` removed via `tools:node="remove"`), and `store-listing/` listing Markdown explicitly markets *"without ads, sign-ups, or cluttered screens"*.
- **Important Pre-Release Action:** Align the Play Store Console ("Contains ads" / IAP flags) with the actual release binary—remove inactive ad/billing SDK declarations if shipping ad-free so no misleading metadata or Play Policy mismatch occurs.

## Assessment of Future Monetization Options (If Enabled Later)

| Model | Fit | Main risk | Recommendation |
| --- | --- | --- | --- |
| **100% Free & Ad-Free (Current Launch)** | Maximizes `4.7★+` ratings, organic ASO, and word-of-mouth | `$0` direct revenue | Best launch strategy to prove D14/D30 habit retention first |
| **Optional One-Time Pro / Supporter IAP (`$4.99–$9.99`)** | Best fit for privacy/minimalist users (*Water Goose* model) | Paywalling water, coffee/tea, widgets, or backup breaks trust | Keep all V2 core features free; gate only future optional extras (themes, icons, Health Connect) |
| **Interstitial Ads on Every Log** | Poor fit | Destroys the 1-tap habit loop (`r/HydroHomies` #1 complaint) | Avoid permanently |

## Data Needed for Assessment (First 90 Days Post-Launch)

Collect (consent-gated Firebase): DAU/MAU, D1/D7/D14/D30 retention, widget/QS-tile vs. in-app log share, reminder-to-log conversion, top countries, and crash-free/ANR rate.
