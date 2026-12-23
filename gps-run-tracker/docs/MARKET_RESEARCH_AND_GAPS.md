# GPS Run Tracker: Market Research and Decision Brief

Product: Sumino Apps (`D:\GPS-Run-Tracker`).

## Recommendation

Build **GPS Run Tracker** in staged slices—starting with **P3–P8** (accurate Kalman tracking engine, resilient foreground service, live run telemetry, summary, and history/trim/export)—to own the **"full-featured, zero-account, zero-paywall"** gap on Android. Avoid upfront over-building of secondary tabs until core GPS accuracy and battery-survival retention are proven.

## Research Pack

- [Go / No-Go & Investment Decision](GO_NO_GO_DECISION.md)
- [Documented Product Baseline](DOCUMENTED_PRODUCT_BASELINE.md)
- [Competitors and Review Evidence](COMPETITORS_AND_REVIEW_EVIDENCE.md)
- [Revenue Model and Unit Economics](REVENUE_MODEL.md)
- [Dependency, Future Scope, and Roadmap](DEPENDENCY_AND_ROADMAP.md)
- [Sources and Research Limitations](SOURCES.md)

## Audience Priorities

| Segment | Job to be done | Key Trust / Retention Driver | Priority |
| --- | --- | --- | --- |
| Privacy-conscious runners | Track runs, splits, pace, and shoes without creating an account or uploading home routes | Zero login, local Room storage, Privacy Zones on shares | Primary |
| Disillusioned *Strava* / *Map My Run* users | Access route planning, intervals, run compare, and GPX export without `$30–$80/yr` paywalls | Free route/interval/compare tools, zero mid-run ads | Primary |
| *Nike Run Club* switchers | Finish a 10km/half-marathon run knowing it will **never** vanish on save | 10-second Room checkpoints + crash recovery | Primary |

## Ground Reality: Real Value, Payer Behavior & Country Demand

### 1. Does the App Have Real Value & Do Users Actually Pay?
- **Real Value (Yes):** Accurate distance/pace, reliable audio cues over music, shoe mileage, and GPX export are genuine recurring weekly needs for runners.
- **Who Actually Pays (Ground Reality):** Casual runners expect free tracking (*Nike Run Club* is 100% free). Dedicated runners only pay `$30–$80/yr` on *Strava*/*Runkeeper* for **social leaderboards, coach plans, or wearable ecosystem sync**—and fiercely resent paywalls on their own historical data (`22%` of low reviews). Because this app has no social network and pledges zero Pro locks, its real ROI is **high ratings, trust, and zero server cost**, not subscription revenue.

### 2. Where Demand Is Highest (By Country Tier)
- **Primary Demand (Tier-1):** United States, UK, Canada, Australia, Germany/EU, Japan. Large running/cycling populations, high privacy sensitivity, and frequent use of BLE HR straps and Health Connect.
- **Secondary Growth (Tier-2 / Tier-3):** India, Brazil, Mexico, Indonesia. Growing urban 5K/10K running clubs and fitness adoption, mostly using phone GPS without paid subscriptions.

### 3. What Happens If You Target Tier-3 Countries?
- **Pros:** Good organic installs for free, ad-free fitness tracking on budget phones.
- **Cons / Reality Check:** Budget Android phones in Tier-3 have aggressive OEM battery killers (Xiaomi, Vivo, Oppo, Realme) that terminate background/foreground services mid-run if battery-optimization guidance is unclear, leading to "tracking stopped" 1-star reviews.
- **Practical Strategy:** Ship rock-solid OEM battery-optimization prompts (`01_11 Battery sheet`) and Room checkpoint recovery so runs never get lost on any device tier.

## Go / No-Go Scorecard

| Dimension | Assessment | Decision implication |
| --- | --- | --- |
| Demand | Strong evergreen fitness utility, clear frustration with paywalled/buggy giants | Good organic niche |
| Platform risk | Zero cloud/social backend; foreground-only location (`Maps` tiles only network call) | Low operational cost |
| Feasibility | Only `:core:designsystem` & nav skeletons built so far; P2–P15 is large scope | Ship core P2–P8 slice first |
| Policy exposure | Play Health Apps Policy, `FOREGROUND_SERVICE_LOCATION` + demo video, Health Connect, BLE, Maps Data Safety | Complete declarations carefully |
| Monetization | `$0` direct revenue (no Pro badge, no ads per `RESEARCH.md`) | Portfolio/trust asset |
| Standalone fit | Clear contrast vs. paywalled/cloud-locked trackers | Conditional GO (scoped MVP) |
