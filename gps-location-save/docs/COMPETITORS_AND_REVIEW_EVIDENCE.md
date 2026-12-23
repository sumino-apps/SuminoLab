# Competitors and Review Evidence

Sources are linked in [SOURCES.md](SOURCES.md).

## Competitor Map (`DEEP_MARKET_AND_PROJECT_RESEARCH.md` §2)

| Niche / Product | Strengths | Common 1★–3★ Complaints / Gaps |
| --- | --- | --- |
| **My GPS Coordinates / Save Location GPS / Pinny** [S1, S2] | `DD/DDM/DMS/UTM/MGRS`, photo+GPS, SOS SMS, CSV export, up to 5 photos + multi-stop routing (*Pinny*) | Dated XML/Holo UIs, steep technical learning curves, or permanent data loss on phone switch |
| **ParKing / Where is my car?** [S1] | 1-tap "Park Here" widget, floor/zone notes, offline radar, meter alerts, Bluetooth auto-park | Single-purpose (parking only); intrusive ad interruptions |
| **GPS Fields Area Measure** [S1] | Prominent Undo, GPS Walk perimeter mode, Satellite/Hybrid layer toggle | Intrusive interstitials mid-pinning, expensive recurring subscriptions |
| **BasicAirData / Organic Maps / Tracklia** [S1] | Low-battery GPX/KML logging, elevation charts, downloadable OSM offline base maps | Technical UI; lacks parking meter, coordinate formats, or land area measurement |
| **Google Maps** [S1] | Pre-installed, easy pin drop & lists | No UTM/DMS/Plus Code management, no CSV/GPX/KML export, no polygon area calculator, no compass radar, heavy account tracking |

## Top 1★–3★ Category Review Failure Themes

1. **Cold-Start GPS Lag & `0,0` Jumps:** Apps trusting stale `getLastKnownLocation` without drift filtering.
2. **Data Loss on Reinstall / Offline Saves:** Local apps losing saved spots when users switch phones without discovering backup/export (`.gpsbak` solves this once surfaced).
3. **Interstitials at High-Stress Moments:** Full-screen ads firing when rushing away from a parked car or saving an urgent location.
4. **Subscription Fatigue:** Resentment toward monthly paywalls on utility tools (directly countered by `lifetime_gps_save_sumino`).
