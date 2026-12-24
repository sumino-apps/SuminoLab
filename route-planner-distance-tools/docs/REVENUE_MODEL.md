# Revenue Model and Unit Economics

This is a **Google Maps Platform API unit-economics model** based on verified 2025–2026 per-SKU pricing [S3].

## Google Maps Platform Cost Reality (Per-SKU Free Caps)

| Google SKU | Monthly Free Cap | Paid Rate (10k–100k bracket) | Unit-Economics Rule |
| --- | --- | --- | --- |
| **Places Autocomplete** | `10,000` reqs | **`$2.83 / 1k`** (`$0.00283`) | Debounce search (`≥400ms`, `≥3` chars), use Session Tokens, allow map-tap pinning (`$0`) |
| **Compute Routes (Essentials)** | `10,000` reqs | **`$5.00 / 1k`** (`$0.005`) | Max 10 waypoints, no optimization—safe for limited free road routing |
| **Compute Routes (Pro — Waypoint Optimization)** | `5,000` reqs | **`$10.00 / 1k`** (`$0.01`) | **Gate behind Pro or strict daily cap**; never allow spam re-optimizing |
| **Compute Route Matrix** | `10k` Ess / `5k` Pro *elements* | **`$5–$10 / 1k elements`** | **Do NOT use in free tier** ($N^2$ elements explode cost per route) |

## Viable vs. Fatal Monetization Models

| Model | Verdict | Why |
| --- | --- | --- |
| **Unlimited Free Route Optimization + Tier-3 Banner/Interstitial Ads** | **FATAL (Cloud Bill Burn)** | Crossing `5,000` monthly Pro calls costs `$10/1k` in USD while Tier-3 ads earn a tiny fraction of a cent per session |
| **Hybrid: Free On-Device Geodesic Distance + Paid Courier/Pro Subscriptions (`$7.99–$14.99/mo`)** | **VIABLE** | Geodesic distance costs `$0` API; `100` Pro optimizations/mo per paying courier costs `~$1.00` in Google APIs against `$7.99–$14.99` gross (`~$6–$12` net after Play fee) |
| **Capped Free Route Tier (≤5–8 stops, max 2–3 optimizations/day)** | **VIABLE FUNNEL** | Protects monthly `5,000` Pro quota while letting drivers test value before upgrading |
