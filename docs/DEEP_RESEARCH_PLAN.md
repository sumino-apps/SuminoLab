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

### Pre-Build New Project Ideas (Evaluated Before UI/Code)
| # | Idea | Scope | Status |
| --- | --- | --- | --- |
| 17 | `ai-photo-editor` | Hair, outfit, background & portrait transformation | Pre-build 7-file pack complete (Conditional NO-GO broad / Niche-only GO) |
| 18 | `ai-image-enhancer` | Upscaling, restoration, deblur & sharpen | Pre-build 7-file pack complete (Conditional GO — Hybrid on-device + paid cloud) |
| 19 | `route-planner-distance-tools` | Google API-based multi-stop route planner & distance tools | Pre-build 7-file pack complete (Conditional NO-GO free Google API / GO w/ `$0` distance + paid route gate) |
| 20 | `ai-expense-manager` | AI expense & budget tracker | Pre-build 7-file pack complete (Conditional GO — on-device OCR + Notification Listener, skip `READ_SMS`) |
| 21 | `document-scanner` | Mobile PDF & document scanner | Pre-build 7-file pack complete (Conditional NO-GO standalone — too commoditized by Drive/Adobe Scan) |
| 22 | `period-cycle-tracker` | Offline period & cycle tracker | Pre-build 7-file pack complete (Conditional GO — zero-account/zero-ad-tracker privacy wedge) |
| 23 | `pregnancy-due-date-tracker` | Pregnancy week-by-week & due date tracker | Pre-build 7-file pack complete (Conditional NO-GO full suite / Lean utility-only) |
| 24 | `habit-goal-planner` | Offline habit & daily goal planner | Pre-build 7-file pack complete (Conditional GO — HabitNow-style clean M3 + widgets + one-time Pro) |
| 25 | `calorie-nutrition-calculator` | Calorie, macro & nutrition diary/calculator | Pre-build 7-file pack complete (Conditional NO-GO full diary w/o food DB / GO if USDA+OpenFoodFacts+free barcode) |
| 26 | `screen-time-digital-wellbeing` | Screen time tracker, focus & Shorts/Reels blocker | Pre-build 7-file pack complete (Conditional GO — strict Play Accessibility policy gate) |
| 27 | `smart-reminder-routine-planner` | Visual time-block routine & smart reminder planner | Pre-build 7-file pack complete (Conditional GO — Android-first Structured/Tiimo w/ free reminders) |
| 28 | `photo-collage-maker-editor` | Photo grid/collage maker & editor | Pre-build 7-file pack complete (NO-GO standalone — commoditized by Canva & InCollage) |
| 29 | `couples-relationship-app` | Couples widgets, memories & connection (`Couple360`/`Love8`) | Pre-build 7-file pack complete (Conditional GO — widgets/memories without buggy 24/7 GPS) |
| 30 | `vehicle-maintenance-fuel-log` | Vehicle service, fuel, EV charging & digital glovebox log | Pre-build 7-file pack complete (Strong Conditional GO — offline-first + one-time Pro vs. Fuelio/Drivvo subs) |
| 31 | `ar-ruler-floor-plan-maker` | ARCore room measurement & 2D/3D floor plan maker | Pre-build 7-file pack complete (Conditional GO pro/laser floor plan only — NO-GO generic AR ruler) |
| 32 | `obd2-car-scanner-diagnostics` | Bluetooth/Wi-Fi OBD2 fault scanner & live ECU telemetry | Pre-build 7-file pack complete (Conditional GO — high buyer intent, needs clone tester & real hardware QA) |
| 33 | `mileage-trip-logbook` | Automatic GPS business mileage & IRS/HMRC tax logbook | Pre-build 7-file pack complete (Conditional GO Tier-1 tax market only — high Play Background Location & OEM risk) |
| 34 | `inventory-stock-manager` | Offline barcode/QR stock & warehouse manager | Pre-build 7-file pack complete (Strong Conditional GO — huge pricing gap under Sortly's `$49/mo` wall) |
| 35 | `construction-calculator-estimator` | Construction material calculators + offline PDF quotes | Pre-build 7-file pack complete (STRONG GO — beats Joist's basement/rural cloud-failure gap with `$0` server cost) |
| 36 | `medication-reminder-health-diary` | Pill reminders, refill schedules & vitals doctor PDF diary | Pre-build 7-file pack complete (Conditional GO — strict Play Health Apps Policy & OEM exact-alarm bar) |
| 37 | `property-inspection-report-maker` | Room checklists, damage photos, Move-In/Out compare PDF | Pre-build 7-file pack complete (STRONG GO — highest B2B ARPU gap below `$22–$70/mo` SaaS) |
| 38 | `wifi-network-analyzer` | Wi-Fi signal/channel & LAN device analyzer | Pre-build 7-file pack complete (NO-GO — Android scan/ARP/MAC blocks + 100% free zero-ad WiFiman) |
| 39 | `field-service-manager` | Field service job scheduling, quotes & invoices | Pre-build 7-file pack complete (NO-GO full Jobber SaaS / Conditional GO solo offline work-order + invoice app) |
| 40 | `offline-voice-transcriber` | On-device Whisper voice recorder & searchable transcripts | Pre-build 7-file pack complete (Strong Conditional GO — privacy & `$0` cloud cost vs. Otter/Notta subs; verify 16KB `.so`) |
| 41 | `shift-work-overtime-calculator` | Rotating shift calendar, Glance widget & overtime pay calculator | Pre-build 7-file pack complete (Strong Conditional GO — `$0` server, zero policy traps, NurseGrid/WorkLog gap) |
| 42 | `group-bill-trip-splitter` | Unlimited daily group bills, trip splits & debt simplifier | Pre-build 7-file pack complete (Conditional GO — anti-Splitwise 4/day cap; decide offline ledger vs. cloud sync) |
| 43 | `sheet-music-pdf-reader` | Tablet sheet music PDF stand, `androidx.ink` & BT pedal turner | Pre-build 7-file pack complete (Conditional GO — beats MobileSheets dated UI & fills Android forScore gap) |
| 44 | `home-warranty-appliance-vault` | Home appliance OCR serials, receipts & warranty claim PDFs | Pre-build 7-file pack complete (Conditional GO — beats Centriq free caps & HomeZada auto-renewal clutter) |
| 45 | `pet-care-vet-record-manager` | Offline pet vaccine schedule, clinic vault & Vet Passport PDF | Pre-build 7-file pack complete (Conditional GO — solves 11pets offline vet-clinic lockout at `$0` server cost) |
| 46 | `offline-neural-tts-reader` | On-device Sherpa-ONNX neural TTS PDF/EPUB audio reader | Pre-build 7-file pack complete (Strong GO — beats Speechify `$12+/mo` & `@Voice` dated UI; verify 16KB ONNX `.so`) |
| 47 | `offline-video-auto-captions` | Local Whisper + Media3 short-form video captions & `.srt` | Pre-build 7-file pack complete (Conditional GO — solves Blink bait-and-switch export paywall & forced login) |
| 48 | `ecommerce-seller-profit-calculator` | Multi-marketplace profit, fees, RTO & reverse-price solver | Pre-build 7-file pack complete (Strong GO — fastest zero-risk B2B tool with editable fee presets) |
| 49 | `musician-audio-speed-pitch-looper` | Offline pitch-preserved audio slowdowner & A-B loop trainer | Pre-build 7-file pack complete (Conditional GO — zero practice-interrupting ads & `$10–$15` One-Time Pro) |
| 50 | `offline-trip-itinerary-packing` | Offline trip timeline, biometric boarding-pass vault & packing | Pre-build 7-file pack complete (Conditional GO — `$2.99` Trip Pass beats Wanderlog/TripIt `$40–$50/yr` locks) |
| 51 | `pool-aquarium-water-chemistry` | Pool/spa LSI/CSI & aquarium chemistry dosing calculator | Pre-build 7-file pack complete (Conditional GO Tier-1 niche — single-screen Orenda fix + non-sub Pool Math) |
| 52 | `garden-planner-plant-care` | Raised-bed grid planner, companion rules & unlimited plant care | Pre-build 7-file pack complete (Conditional GO — beats Greg's 5-plant cap & Seed to Spoon custom-crop rigidity) |
| 53 | `lifedocs-personal-document-manager` | Document scanner, expiry alerts, warranties, biometric vault & kits | Pre-build 7-file pack complete (Conditional GO — position around Life-Admin Expiry Vault & Kits; keep ads out of Vault) |
| 54 | `savebox-universal-save-anything` | Share-menu inbox, collections, screenshot OCR & resurface queue | Pre-build 7-file pack complete (Conditional NO-GO general bookmarking vs. Raindrop / Conditional GO screenshot OCR inbox) |
| 55 | `audio-toolkit-all-in-one` | Recorder, waveform editor, converter, voice rescue & recipes | Pre-build 7-file pack complete (Conditional GO ONLY if trimmed to Media3/MediaCodec core; avoid V1 FFmpeg/stem bloat) |
| 56 | `image-toolkit-all-in-one` | Exact-KB compressor, converter, passport, OCR & privacy redaction | Pre-build 7-file pack complete (Strong Conditional GO utility/privacy core — cut collage bloat & duplicate gallery scan) |
| 57 | `dayflow-adaptive-daily-planner` | Tasks, time blocking, habits, Pomodoro & local adaptive rescheduling | Pre-build 7-file pack complete (Strong Conditional GO — beats Motion `$29–$49/mo` & adds rescheduling TickTick lacks) |
| 58 | `video-toolkit-all-in-one` | Target-MB video compressor, converter, trimmer, blur & recipes | Pre-build 7-file pack complete (Conditional NO-GO bloated bundle / Conditional GO pure Media3 compressor + trimmer + blur) |
| 59 | `homestock-smart-household-manager` | Household inventory, grocery-to-pantry, expiry & waste insights | Pre-build 7-file pack complete (Conditional GO if grocery-list-first; local staple memory + free OpenFoodFacts fallback) |
