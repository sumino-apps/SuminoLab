# Deep Research Master Plan (All SuminoLab Projects)

> **Purpose:** A repeatable, aspect-by-aspect deep research framework to evaluate every project in `D:\SuminoLab` (standalone—no cross-project comparisons) before committing new UI, feature, or marketing spend.

---

## Standard 7-File Research Pack (Per Project)

Every project under `D:\SuminoLab/<project>/` should maintain these 7 standalone files:

1. `docs/GO_NO_GO_DECISION.md` — Go/No-Go verdict, Pros & Cons, Competitor summary, Investment decision.
2. `docs/MARKET_RESEARCH_AND_GAPS.md` — Recommendation, Audience priorities, **Ground Reality (real value & payers)**, **Country Demand (Tier-1 vs Tier-2/3)**, **Tier-3 Impact**, and Go/No-Go Scorecard.
3. `docs/DOCUMENTED_PRODUCT_BASELINE.md` — Verified capabilities from the `D:\` repo Markdowns + open verification items.
4. `docs/COMPETITORS_AND_REVIEW_EVIDENCE.md` — Direct competitors, scale, monetization, and 1★–3★ user complaint themes.
5. `docs/REVENUE_MODEL.md` — Monetization fit (Ads, Rewarded, Subscriptions, Lifetime), customer flow rules, and required 90-day data.
6. `docs/DEPENDENCY_AND_ROADMAP.md` — Platform/technical/policy dependencies, 30/60/90-day validation plan, and investment gates.
7. `docs/SOURCES.md` — Primary repo/Play Store sources and evidence boundaries.

---

## Deep Research Execution Phases (Per Project)

### Phase 1: Product & Codebase Baseline (Markdown-Only)
- Read `README.md`, `AGENTS.md`, `PROJECT_SCOPE.md`, `CHANGELOG.md`, and `docs/` in the `D:\` repo.
- Separate **already built** features from **unbuilt/deferred** items so we never propose rebuilding existing work.

### Phase 2: Market, Competitor & Ground Reality Audit
- Identify top 3–5 Play Store competitors, their scale, pricing, and 1★–3★ complaint patterns.
- Answer honestly: **Does it have real value? Who actually pays? Which countries have demand? What happens in Tier-3?**

### Phase 3: Risk, Dependency & Play Policy Check
- Check external platform dependencies (social APIs, backend servers) vs. on-device independence.
- Audit Play Policy triggers: `ACCESS_FINE_LOCATION`, `ACCESS_BACKGROUND_LOCATION`, `FOREGROUND_SERVICE_LOCATION`, Camera/Mic, Data Safety, AdMob interstitial pacing, Target API, and 16KB page alignment.

### Phase 4: Unit Economics & 90-Day Data Gate
- Pull 90-day Play Console + AdMob data: DAU/MAU, D1/D7/D30 retention, crash-free/ANR rate, country eCPM, IAP/subscription conversion, refunds, and weekly maintenance hours.

### Phase 5: Final Go / No-Go & Investment Decision
- **Scale** only if retention, crash-free rate, and net contribution (after maintenance hours) are positive.
- **Cap & Maintain** if margins are thin or upstream dependencies are fragile.
- **Zero paid UA** until LTV > CAC is proven.

---

## Current Project Status & Heavy Deep-Research Queue

Ordered from **least detailed** (top priority for heavy deep research) to **most detailed**, based on current Markdown line/byte count across each project's 8 files (`MEMORY.md` + 7 `docs/` files):

### Wave 1 Complete — Heavy Deep Research Done (All 8 Former-Sparse Projects Upgraded)
| Order | Project | Source Repo | Status |
| --- | --- | --- | --- |
| 1 | `inkpad-notes` | `D:\InkPad-Notes` | Deep 7-file pack complete |
| 2 | `next-pdf` | `D:\Next PDF` | Deep 7-file pack complete |
| 3 | `live-location-sharing` | `D:\Live-Location-Sharing` | Deep 7-file pack complete |
| 4 | `gps-run-tracker` | `D:\GPS-Run-Tracker` | Deep 7-file pack complete |
| 5 | `devkit` | `D:\DevKit` | Deep 7-file pack complete |
| 6 | `gps-land-area-measure` | `D:\GPSLandAreaMeasure` | Deep 7-file pack complete |
| 7 | `calculator-vault` | `D:\Calculator-Vault` | Deep 7-file pack complete |
| 8 | `blur-camera` | `D:\Blur-Camera` | Deep 7-file pack complete |

### Wave 2 Complete — All 6 Medium-Detail Projects Upgraded to Ultra-Deep Baseline
| Order | Project | Source Repo | Status |
| --- | --- | --- | --- |
| 9 | `image-tools` | `D:\Image-Tools` | Ultra-deep 7-file pack complete |
| 10 | `scripttake` | `D:\ScriptTake` | Ultra-deep 7-file pack complete |
| 11 | `dual-camera` | `D:\Dual-Camera` | Ultra-deep 7-file pack complete |
| 12 | `aqua-water-reminder` | `D:\Aqua-Water-Reminder` | Ultra-deep 7-file pack complete |
| 13 | `gps-timestamp` | `D:\Gps-Photo-Timestamp-Sumino` | Ultra-deep 7-file pack complete |
| 14 | `gps-location-save` | `D:\Coordinate-Saver` | Ultra-deep 7-file pack complete |

### Reference Benchmark — Wave 3 (Deep Detail: 234–398 lines)
| Order | Project | Source Repo | Current Depth | Status |
| --- | --- | --- | --- | --- |
| 15 | `gps-map-camera` | `D:\Gps-Camera-Sumino` | 234 lines (27.0 KB) | Deep complete |
| 16 | `insaver` | `D:\IsSave-Sumino` | 398 lines (51.9 KB) | Deep complete |
