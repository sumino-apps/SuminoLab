# GPS Land Area Measure: Market Research and Decision Brief

Product: Sumino Apps, `com.sumino.gpslandareameasure.fieldarea`.

## Recommendation

Continue **GPS Land Area Measure** as a **pro-grade, offline-capable cadastral and field surveying workstation** without predatory subscriptions. Lead with **regional cadastral depth (Bigha presets, Parcel Subdivision, Guniya, Valuation, 11 locales)** for high-volume emerging markets and **clean Material 3 UX + KML/GeoJSON/PDF exports** for global contractors and smallholders.

## Research Pack

- [Go / No-Go & Investment Decision](GO_NO_GO_DECISION.md)
- [Documented Product Baseline](DOCUMENTED_PRODUCT_BASELINE.md)
- [Competitors and Review Evidence](COMPETITORS_AND_REVIEW_EVIDENCE.md)
- [Revenue Model and Unit Economics](REVENUE_MODEL.md)
- [Dependency, Future Scope, and Roadmap](DEPENDENCY_AND_ROADMAP.md)
- [Sources and Research Limitations](SOURCES.md)

## Audience Priorities

| Segment | Job to be done | Likely payment driver | Priority |
| --- | --- | --- | --- |
| South Asian & emerging-market farmers, Patwaris & land brokers | Measure *khet*/plots in Bigha/Guntha/Marla, split parcels (*batwara*), check stamp duty, share PDF/WhatsApp | Low-cost one-time Ad-Free unlock, compound unit readouts, branded PDFs | Primary |
| Global smallholders, contractors & landscapers | Pin boundaries on satellite maps, walk perimeter, measure pivot circles & fencing | Ad-free rapid plotting, KML/GeoJSON/CSV exports | Primary |
| Real estate & PropTech professionals | Verify plot dimensions, prepare client boundary certificates | Branded PDF reports, DXF/CAD export, clean presentation | Secondary |
| Civil & GIS field technicians | Collect coordinates, check GNSS DOP/skyplot, export to QGIS/CAD | CSV/DXF/SHP export, offline MBTiles, external Bluetooth GNSS | Future Pro |

## Ground Reality: Real Value, Payer Behavior & Country Demand

### 1. Does the App Have Real Value & Do Users Actually Pay?
- **Real Value (Yes):** Solves tangible financial and legal land workflows—farmers checking acreage, brokers calculating plot value/stamp duty, and contractors estimating fencing/materials.
- **Who Actually Pays (Ground Reality):** Farmers and casual users rely on free + ads and fiercely reject `$5–$10/mo` subscriptions (a major complaint against *Farmis* and *Measure Map*). However, **land brokers, real estate agents, valuers, and regular contractors** happily pay a **one-time $2.99–$4.99 (₹199–₹299) Ad-Free Lifetime** purchase—especially when interstitials don't interrupt pin-tapping and exports stay clean.

### 2. Where Demand Is Highest (By Country Tier)
- **High-Volume Core (Tier-2 / Tier-3):** India, Pakistan, Bangladesh, Nepal, Indonesia, Brazil, Mexico, Vietnam, Middle East, Africa. Massive install demand driven by agricultural land division, real estate brokerage, and localized units.
- **High-ARPU Markets (Tier-1):** United States, UK, Canada, Australia, Germany/EU. Strong demand from smallholders, landscaping/fencing contractors, and rural property owners with much higher AdMob eCPM and IAP conversion.

### 3. What Happens If You Target Tier-3 Countries?
- **Pros:** Huge organic install volume, strong word-of-mouth among brokers/farmers, and lower competition for localized regional units (9 Bigha presets, 11 languages).
- **Cons / Reality Check:** Low AdMob eCPM per 1,000 impressions, near-zero conversion on `$5+/mo` recurring subscriptions, and frequent rural cellular dead zones (making cache-only Google Maps tiles a real friction point).
- **Practical Strategy:** Dominate Tier-2/Tier-3 organic volume with localized units + WhatsApp/PDF sharing + a low-ticket **One-Time Ad-Free Lifetime** IAP, while improving offline map guidance and CSV/DXF exports to capture Tier-1 contractors and high eCPM.

## Go / No-Go Scorecard

| Dimension | Assessment | Decision implication |
| --- | --- | --- |
| Demand | Global GIS/field mapping growing (`10M+` category leader) | Strong evergreen demand |
| Platform risk | Zero social-platform risk; relies on Google Maps & Geocoding APIs | Moderate (offline tile gap) |
| Feasibility | Deep v1.4.75.28 codebase already built & audited | Focus on P0 Billing/Console & P1 polish |
| Policy exposure | `WalkTrackingService` code hardened (`6/6`); `3/3` Play Console declarations pending | Complete Console forms + video |
| Monetization | `:core:ads` active, but `BILLING` permission declared without active IAP | Wire Ad-Free Lifetime IAP or clean manifest |
| Standalone fit | Distinct cadastral + Material 3 depth | Strong Conditional GO |
