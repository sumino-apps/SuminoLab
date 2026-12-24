# Route Planner & Distance Tools: Market Research and Decision Brief

Product: Pre-build concept (Google Maps Platform API-based Android app).

## Recommendation

**Separate the `$0` on-device tools from the paid Google API tools before designing a single screen.** Build the core **Map Distance, Multi-Point Path, Radius & Unit Calculator** to run **100% on-device (`$0` API cost)**, and strictly meter/Pro-gate **Google Routes API (`Compute Routes Pro` / Waypoint Optimization)** and **Places Autocomplete** so you never exceed the `5,000`–`10,000` free monthly SKU caps on unpaid users.

## Research Pack

- [Go / No-Go & Investment Decision](GO_NO_GO_DECISION.md)
- [Documented Product Baseline](DOCUMENTED_PRODUCT_BASELINE.md)
- [Competitors and Review Evidence](COMPETITORS_AND_REVIEW_EVIDENCE.md)
- [Revenue Model and Unit Economics](REVENUE_MODEL.md)
- [Dependency, Future Scope, and Roadmap](DEPENDENCY_AND_ROADMAP.md)
- [Sources and Research Limitations](SOURCES.md)

## Audience Priorities

| Segment | Job to be done | Willingness to pay | API Cost Risk |
| --- | --- | --- | --- |
| Delivery drivers, couriers & field reps | Add 15–25+ stops fast (voice/scan), auto-order shortest route, jump to Google Maps/Waze | **High (`$9.99–$19.99/mo`)** | **High** if un-capped (`$10/1k` Pro routes + Autocomplete) |
| Travelers, road-trippers & commuters | Plan multi-stop road trips, compare driving vs straight-line distance & fuel/ETA | **Low–Medium** (one-time `$2.99–$5.99` or light ads) | **Medium** (must cap route re-optimizations) |
| Real estate, runners, cyclists & everyday users | Measure straight-line/path distance on map in km/miles/feet/acres | **Low** (expect free + light ads) | **Zero** if done on-device via geodesic math |

## Ground Reality: Real Value, Payer Behavior & Country Demand

### 1. Does the Idea Have Real Value & Do Users Actually Pay?
- **Real Value (Yes):** Auto-reordering 15–25 stops saves couriers/field workers hours of backtracking, and Google Maps itself does **not** optimize waypoint order automatically! Distance tools also see huge everyday use (`500K–50M+`).
- **Who Actually Pays (Ground Reality):**
  - **Everyday travelers & distance checkers** rarely pay subscriptions—they expect Google Maps or free ad-supported tools.
  - **Actual payers** are **delivery drivers, medical couriers, field technicians, and mobile sales reps** who happily pay **`$9.99–$19.99/mo`** (*Spoke/Circuit*, *RoadWarrior*) because route optimization pays for itself in saved fuel and time.

### 2. Where Demand Is Highest (By Country Tier)
- **High-ARPU Courier/Field Markets (Tier-1):** United States, UK, Canada, Australia, Germany/EU. High gig-economy courier density (Amazon Flex, independent parcel drivers, field service) paying `$10–$20/mo`.
- **High-Volume Distance & Travel Markets (Tier-2 / Tier-3):** India, Brazil, Indonesia, Mexico, Philippines. Huge search volume for "map distance calculator" and "route planner", **but** very low subscription conversion.

### 3. What Happens If You Target Tier-3 Countries?
- **Pros:** Fast organic installs on "distance calculator" and "route planner" keywords.
- **Cons / Reality Check:** **Severe Google Cloud API bill risk.** Google Maps Platform charges the **exact same global USD rates** (`$10/1k` Pro Routes, `$2.83/1k` Places Autocomplete) whether a user is in the US or India—while Tier-3 AdMob eCPM is tiny (`~$0.50–$2.00` per 1,000 ad impressions). Letting Tier-3 free users fire unlimited `Places Autocomplete` + `Compute Routes Pro` calls will create a **negative-margin Google Cloud bill**.
- **Practical Strategy:**
  - In Tier-2/Tier-3, keep **On-Device Geodesic Distance / Radius / Pin-to-Pin Tools (`$0` API cost)** free + ad-supported, and require **strict daily limits or Pro/Rewarded caps** before firing Google `Compute Routes` or `Places Autocomplete`.
  - Focus **Multi-Stop Route Optimization subscriptions (`$9.99–$14.99/mo`)** on **Tier-1** couriers and field teams.

## Go / No-Go Scorecard

| Dimension | Assessment | Decision implication |
| --- | --- | --- |
| Demand | Proven (`Spoke/Circuit` `10M+`, `Distance Measure` `50M+`) | Strong demand in both sub-niches |
| API unit economics | `5,000` Pro Routes free/mo, then `$10/1k`; Autocomplete `$2.83/1k` | **Must cap/gate API calls strictly** |
| Technical ceiling | Google `Compute Routes` caps at **25 waypoints** | Need chunking/OSRM for 50+ stops |
| Policy & ToS | Google Maps ToS prohibits permanent route caching & competing turn-by-turn nav | Use Maps/Waze intents for navigation |
| Standalone fit | Profitable ONLY with strict API gating & Tier-1 courier or `$0`-cost distance focus | Conditional GO (With API Guardrails) |
