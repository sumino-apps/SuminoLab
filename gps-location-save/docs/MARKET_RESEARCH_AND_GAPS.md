# GPS Location Save: Market Research and Decision Brief

Product: Sumino Apps, `com.sumino.gpscoordinates.savecurrentlocation.gpssave`.

## Recommendation

Reposition **GPS Location Save** (`GPS Save: Find My Car & Map`) around its **4 clear everyday Jobs-to-be-Done**—**Save & Park**, **Find Again (Compass Radar)**, **Measure Distance & Area**, and **Record Offline Routes**—so first-time users immediately discover the full 5-in-1 workstation already built in `:app-compose`. Complete `UI-POLISH-TRACKER.md` P0 fixes and validate 90-day Lifetime Pro conversion before any paid acquisition.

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
| Drivers & commuters | 1-tap "Park Here", set meter timer (`30m–3h`), walk back via 360° Compass Radar | Ad-free rapid parking, Home widget, offline radar | Primary |
| Field workers, delivery & real estate | Pin vague/no-address spots, attach photos/notes, share DD/DMS/UTM/Plus Code, export CSV/KML | Multi-place batch export, unlimited routes, ad removal (`Lifetime Pro`) | Primary |
| Farmers, landowners & surveyors | Measure polygon plot area (ha/acres), multi-stop distances & bearings | Live GPS corner drop, regional units, ad-free measuring | Secondary |
| Hikers & off-grid travelers | Record screen-off GPS routes, drop waypoints, export/import GPX & `.gpsbak` backup | Unlimited route sessions (`>30`), KML/CSV route export | Secondary |

## Ground Reality: Real Value, Payer Behavior & Country Demand

### 1. Does the App Have Real Value & Do Users Actually Pay?
- **Real Value (Yes):** Finding a parked car in a crowded lot/garage, sharing an exact pin where street addresses don't exist, measuring land/distance, and recording offline GPX trails solve real everyday needs.
- **Who Actually Pays (Ground Reality):** Casual users rarely pay monthly subscriptions for a GPS utility (and aggressively 1-star apps that interrupt urgent parking/saving with full-screen ads). However, **field workers, drivers, surveyors, and regular hikers** willingly pay a fair **one-time Lifetime Pro unlock** (`lifetime_gps_save_sumino`) for ad removal, `30+` route sessions, and KML/CSV exports—especially once they discover all 5 tools inside the app.

### 2. Where Demand Is Highest (By Country Tier)
- **High-Volume Growth Markets (Tier-2 / Tier-3):** India, Brazil, Mexico, Indonesia, Southeast Asia, Middle East. Strong demand for coordinate sharing in areas with vague addresses, land/area measurement, and offline route saving.
- **High-ARPU Markets (Tier-1):** United States, UK, Canada, Australia, Germany/EU. Strongest demand for Find My Car + Parking Meter Timer, hiking GPX logging, and much higher AdMob eCPM + Lifetime Pro conversion.

### 3. What Happens If You Target Tier-3 Countries?
- **Pros:** High organic installs for "save GPS location", "GPS coordinates", and "land area measure".
- **Cons / Reality Check:** Low AdMob eCPM, strong resistance to monthly subscriptions (your single Lifetime Pro IAP is already the right fit here), and more indoor GPS-lag / `DEFAULT_COORDINATES` confusion on budget phones.
- **Practical Strategy:** Surface **Park Car + Measure + Widget** in 1 tap so Tier-1 users convert on Find My Car & Hiking workflows, keep core coordinate saving + GPX export + `.gpsbak` backup free globally, and never fire interstitial ads during urgent parking saves.

## Go / No-Go Scorecard

| Dimension | Assessment | Decision implication |
| --- | --- | --- |
| Demand | Proven across 4 distinct Play Store utility niches | Continue & surface tools |
| Platform risk | Zero third-party social/API dependency; uses Google Maps/Directions/Geocoding | Moderate (blank tiles off-grid without OSM) |
| Feasibility | Rich 5-in-1 Compose app already built (`v1.2.42.76`) | Fix discoverability & `W1/W2` polish |
| Policy exposure | `RouteRecordingService` (`foregroundServiceType="location"`), `ACCESS_FINE_LOCATION`, Data Safety, AdMob/Unity | Audit Play Console FGS & Data Safety |
| Monetization | AdMob + Unity + Lifetime Pro (`lifetime_gps_save_sumino`) | Verify 90-day conversion & eCPM |
| Standalone fit | Strong all-in-one offline GPS workstation | Strong Conditional GO |
