# GPS Timestamp - Geo Tagging: Market Research and Decision Brief

Product: Sumino Apps, `com.sumino.phototimestamp.gpsmapcamera.gpscameraphoto`.

## Recommendation

Continue **GPS Timestamp - Geo Tagging** as a standalone proof-of-work camera and field-survey utility. Its strongest differentiators in `:app-compose` (`v2.10.04.02+`) are **30+ customizable templates (free watermark removal)**, **Project/Site folders**, **Field Survey PDF Reports**, **Photos-on-Map clustering**, and the **More Tools / GNSS Sensor Suite** across 9 languages. Fix the Play listing's offline-claim mismatch against `privacy-copy-constraints.md` and validate 90-day retention/eCPM before scaling.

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
| Field workers, inspectors & site engineers | Capture proof-of-work photos organized by project/site folder and generate PDF survey reports | Ad-free rapid capture, smart camera (face blur/palm/smile), PDF reports, UTM/MGRS tools | Primary |
| Delivery, logistics & real estate teams | Prove drop-off time/location and review geo-tagged property photos on an interactive map | Fast GPS lock, Photos-on-Map view, custom logo watermarks | Primary |
| Surveyors & outdoor pros | Convert coordinates (`DD/DMS/UTM/MGRS/Geohash`), measure distance/area, check GNSS/barometer/compass | Sensor Hub, Measure Tool, Rangefinder, Altimeter (Lifetime Pro) | Secondary |
| Travelers & casual users | Save geo-tagged memories with clean map/date templates | Free watermark removal + 30+ free templates, low ad friction | Preserve utility |

## Ground Reality: Real Value, Payer Behavior & Country Demand

### 1. Does the App Have Real Value & Do Users Actually Pay?
- **Real Value (Yes):** Construction teams, delivery drivers, insurance adjusters, real estate agents, and surveyors rely daily on visible date/time/location stamps and PDF photo reports as indisputable proof of work.
- **Who Actually Pays (Ground Reality):** Casual travelers rarely pay—they stay free with ads. Actual payers are **field engineers, inspectors, contractors, and real-estate/survey professionals** who pay for a **one-time Lifetime Pro** unlock to remove App Open/interstitial ads during rapid site shoots and access Pro sensor/smart-camera tools.

### 2. Where Demand Is Highest (By Country Tier)
- **High-Volume Markets (Tier-2 / Tier-3):** India, Indonesia, Philippines, Brazil, Mexico, Vietnam, Middle East. Huge install volume driven by infrastructure, field sales, delivery, and inspections (well served by 9-language localization).
- **High-ARPU Markets (Tier-1):** United States, UK, Canada, Australia, Germany/EU. Lower organic install velocity, but significantly higher AdMob/Unity eCPM and Lifetime Pro willingness-to-pay.

### 3. What Happens If You Target Tier-3 Countries?
- **Pros:** Strong organic installs and daily repeat usage from field workers.
- **Cons / Reality Check:** Low AdMob/Unity eCPM per 1,000 impressions, high price sensitivity (Lifetime Pro / Rewarded unlocks outperform monthly subscriptions), and higher risk of sensor/App-Open ad lag on budget 2–4GB RAM Android phones.
- **Practical Strategy:** Execute `PERFORMANCE_OPTIMIZATION_ROADMAP.md` (`16ms` sensor throttling + Coil hardware bitmaps) so budget Tier-3 phones stay smooth, keep App Open/interstitial ads well-paced so field shots aren't blocked, and optimize **Tier-1** ASO for higher eCPM and Lifetime Pro revenue.

## Go / No-Go Scorecard

| Dimension | Assessment | Decision implication |
| --- | --- | --- |
| Demand | Strong, proven category (`10M+` incumbents) | Continue & measure |
| Platform risk | Zero third-party social-media scraping/API risk | High independence |
| Feasibility | Rich `:app-compose` v2.10+ suite built; performance roadmap documented | Verify sensor throttling & R8 |
| Policy exposure | `privacy-copy-constraints.md` flags offline-claim mismatch vs. `GeocoderApi`/Ads/Firebase/`AD_ID` | Fix listing copy & Data Safety |
| Monetization | AdMob + Unity + App Open + Rewarded + Lifetime Pro | Measure retention vs. ad pacing |
| Standalone fit | Broad proof-of-work + sensor utility in 9 languages | Strong Conditional GO |
