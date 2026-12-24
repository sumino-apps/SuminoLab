# Documented Product Baseline (Pre-Build Concept)

No codebase, manifest, or UI exists yet. This baseline maps proposed features directly against Google Maps Platform APIs and on-device capabilities.

## Proposed Feature & API Cost Mapping

| Feature | Recommended Engine | Google API SKU Triggered | Cost Impact |
| --- | --- | --- | --- |
| **Straight-Line / Multi-Pin Distance & Radius** | On-device Spherical / WGS84 Geodesy (`$0` API) | Maps SDK for Android (tile display) | **`$0` calculation cost** |
| **Address Search & Stop Entry** | Google Places Autocomplete (New) w/ Session Tokens + debounce (≥400ms, min 3 chars) | `Places Autocomplete` (Essentials) | `10,000` free/mo, then **`$2.83 / 1k`** |
| **Basic A-to-B / Fixed-Order Road Route** | Google Routes API `computeRoutes` (≤10 stops, no traffic, no optimization) | `Compute Routes` (Essentials) | `10,000` free/mo, then **`$5.00 / 1k`** |
| **Auto-Optimize Stop Order (`TSP`)** | Google Routes API `computeRoutes` (`optimizeWaypointOrder=true`, up to **25** intermediate waypoints) | `Compute Routes` (**Pro**) | `5,000` free/mo, then **`$10.00 / 1k`** |
| **Many-to-Many Distance Table** | Google Routes API `computeRouteMatrix` | `Compute Route Matrix` (billed **per element** $O \times D$) | Avoid on free tier (`30×30` = `900` elements = **`$9.00`** per call at Pro!) |
| **Turn-by-Turn Driving Guidance** | Deep-link Intent to Google Maps / Waze | None (External Intent) | **`$0` cost** & compliant with Google Maps ToS |
