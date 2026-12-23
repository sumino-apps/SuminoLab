# Live Location Sharing (Beacon Live): Market Research and Decision Brief

Product: Sumino Apps (`D:\Live-Location-Sharing`).

## Recommendation

Position **Beacon Live** strictly as a **Tier-1 privacy-first family, commuter, and outdoor safety platform** (US, CA, UK, AU, Western & Northern Europe). Lead with **Zero Location Selling** + **Cross-Platform WebGL Viewer Links** (solving Android-to-iPhone mixed circles) + **Hardware Geofencing**. Validate Play Console background-location policy and server unit economics before full-scale investment.

## Research Pack

- [Go / No-Go & Investment Decision](GO_NO_GO_DECISION.md)
- [Documented Product Baseline](DOCUMENTED_PRODUCT_BASELINE.md)
- [Competitors and Review Evidence](COMPETITORS_AND_REVIEW_EVIDENCE.md)
- [Revenue Model and Unit Economics](REVENUE_MODEL.md)
- [Dependency, Future Scope, and Roadmap](DEPENDENCY_AND_ROADMAP.md)
- [Sources and Research Limitations](SOURCES.md)

## Audience Priorities (Tier-1 Focus)

| Persona | Job to be done | Likely payment driver | Priority |
| --- | --- | --- | --- |
| Suburban parents (US/EU) | Monitor teen drivers, receive arrival/departure alerts at school/home | Unlimited Safe Places, driving speed alerts, mixed Android/iPhone family web links | Primary |
| Solo commuters & students | Share temporary live rideshare/late-night transit links + 1-tap SOS | Persistent links, automated Circle SOS broadcast, Ghost Mode | Primary |
| Outdoor adventurers & road-trip convoys | Track group members across trails/highways with offline GPS buffering | Offline breadcrumb sync, bearing/elevation, multi-member Circles | Secondary |

## Ground Reality: Real Value, Payer Behavior & Country Demand

### 1. Does the App Have Real Value & Do Users Actually Pay?
- **Real Value (Yes):** Family peace of mind, late-night rideshare safety, and road-trip coordination solve genuine high-stress safety needs.
- **Who Actually Pays (Ground Reality):** *Life360*'s massive revenue proves **parents and families in Tier-1 countries** pay **$5–$15+/month** for reliable Place arrival alerts, teen driving safety telemetry, and multi-member family Circles—especially when offered an honest privacy alternative without data selling.

### 2. Where Demand Is Highest (By Country Tier)
- **Primary Target (Tier-1):** United States (`en_US` miles/mph/12h), Canada, UK, Australia, Western/Northern Europe (`de_DE`, `fr_FR`, `es_ES`, `nl_NL`, `sv_SE` with GDPR compliance).
- **Secondary / Low-Fit (Tier-2 / Tier-3):** High awareness of safety, but very low subscription willingness-to-pay.

### 3. What Happens If You Target Tier-3 Countries?
- **Pros:** Large user volume for safety/commute tracking.
- **Cons / Reality Check:** **Negative unit economics risk.** Live location sharing requires ongoing server/WebSocket, map tile, and push infrastructure costs per active user; Tier-3 ad eCPM and subscription conversion cannot profitably sustain 24/7 real-time tracking backends.
- **Practical Strategy:** Keep acquisition, localization, and pricing focused on **Tier-1** (`US, CA, UK, AU, EU`), where subscription ARPU comfortably covers cloud/map costs.

## Go / No-Go Scorecard

| Dimension | Assessment | Decision implication |
| --- | --- | --- |
| Demand | Proven multi-billion-dollar Tier-1 category (`Life360` `200M+`) | Strong Tier-1 demand |
| Platform risk | High backend + cloud WebGL hosting + OS battery-killer risk | Requires solid infrastructure |
| Policy exposure | Strict `ACCESS_BACKGROUND_LOCATION`, `FOREGROUND_SERVICE_LOCATION`, GDPR/CCPA, public deletion URL | Audit Play Policy before build/release |
| Monetization | Recurring Tier-1 subscriptions (`Pro / Safety Plus`) | Must cover ongoing server costs |
| Standalone fit | Sharp moat against *Life360* privacy issues & *Apple Find My* lock-in | Conditional GO (Tier-1 only) |
