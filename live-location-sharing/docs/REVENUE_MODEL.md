# Revenue Model and Unit Economics

Actual revenue, server costs, conversion, and retention have not been supplied (pre-launch specification).

## Specified Model (`01_PRODUCT_REQUIREMENTS_DOCUMENT.md`)

- **Free Core Tier:** Live tracking (`<200ms`), 1 Active Circle, 3 Members, 1-hour cross-platform web links, 2 Safe Places, 3s SOS, basic Ghost Mode.
- **Pro / Safety Plus Tier (Subscription):** Unlimited Circles & Members, 60fps smoothing, indefinite/password-protected web links, unlimited Safe Places (`100m–2km`), speed-threshold warnings (`>80 mph`), scheduled Ghost Mode, automated SOS Circle broadcast.
- **Zero Ads:** Explicitly zero ad SDKs to protect the "No Data Shared with Third Parties" Data Safety badge.

## Unit Economics Reality Check

Unlike offline-only apps, Beacon Live has **variable monthly infrastructure costs per MAU** (WebSocket/Firebase Realtime DB + WebGL map tiles + FCM/SMS). Before scaling:
1. Model monthly cloud/map cost per free user vs. Pro subscriber.
2. Cap free web-link frequency/duration (1-hour links) so free-tier abuse doesn't spike map-tile bills.
3. Price Pro competitively below *Life360* (`$4.99–$9.99/mo` or family bundle) in Tier-1 markets.
