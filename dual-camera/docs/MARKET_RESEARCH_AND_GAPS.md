# Dual Camera: Split & Reaction — Market Research and Decision Brief

Product: Sumino Apps, `com.sumino.dualcamera.frontbackcamera.videorecorder`.

## Recommendation

Continue **Dual Camera: Split & Reaction** as a standalone, 100% free creator workstation (per owner decision `2026-12-16`, Ads/Billing deferred and zero Location/GPS features). Lead Play Store positioning with **Dual Live + 2-Step Fallback**, **Reaction Video Maker**, **Simultaneous 9:16 + 16:9 Dual-Format**, and **Built-in Teleprompter**—while keeping hardware capabilities crystal clear to avoid sequential-mode disappointment.

## Research Pack

- [Go / No-Go & Investment Decision](GO_NO_GO_DECISION.md)
- [Documented Product Baseline](DOCUMENTED_PRODUCT_BASELINE.md)
- [Competitors and Review Evidence](COMPETITORS_AND_REVIEW_EVIDENCE.md)
- [Revenue Model and Unit Economics](REVENUE_MODEL.md)
- [Dependency, Future Scope, and Roadmap](DEPENDENCY_AND_ROADMAP.md)
- [Sources and Research Limitations](SOURCES.md)

## Audience Priorities

| Segment | Job to be done | Key Adoption / Retention Driver | Priority |
| --- | --- | --- | --- |
| Reels, Shorts & TikTok reaction creators | React over gallery clips or shoot front+back commentary in one take | Reaction Mode (`-2000..+2000ms` sync), 9:16 + 16:9 Dual-Format, Teleprompter | Primary |
| Travel vloggers & everyday storytellers | Capture landmark + personal reaction without desktop editing | Circle/rounded GL video PIP, live swap, 6 GPU filters, zero watermarks | Primary |
| Unboxing, review & tutorial makers | Show product and face together with clean mic audio | BT/USB mic routing + live audio meter, Brand Kit, Before/After ghosting | Secondary |

## Ground Reality: Real Value, Payer Behavior & Country Demand

### 1. Does the App Have Real Value & Do Users Actually Pay?
- **Real Value (Yes):** Mobile creators genuinely value saving hours of desktop editing by shooting reaction clips, split vlogs, and simultaneous 9:16 + 16:9 formats directly on-device.
- **Who Actually Pays (Ground Reality):** Casual users expect basic dual photos/split-screen free and uninstall immediately if hit by watermarks or ads after a long take. Actual payers (when monetization is later enabled) are **consistent YouTube/Reels/TikTok creators** willing to pay for **4K/60fps HEVC, AI Selfie Cutout, separate front/back video tracks, Brand Kit, and ad-free exports**.

### 2. Where Demand Is Highest (By Country Tier)
- **High-Volume Growth Markets (Tier-2 / Tier-3):** India, Indonesia, Brazil, Mexico, Philippines. Huge Reels/Shorts creator volume, but high percentage of budget phones lacking hardware `concurrentCameraIds` support.
- **High-ARPU Markets (Tier-1):** United States, UK, Canada, Australia, EU, Japan/Korea. Much higher share of Pixel/Galaxy flagships capable of true live concurrent video + HEVC, and higher future willingness to pay.

### 3. What Happens If You Target Tier-3 Countries?
- **Pros:** Strong organic installs for reaction videos, dual vlogs, and Reels/Shorts creation.
- **Cons / Reality Check:** Many Tier-3 devices lack concurrent camera HAL support and fall back to 2-step sequential capture—triggering 1-star reviews if users feel misled—plus 2–4GB RAM devices are far more prone to 48MP+ `OutOfMemoryError` and codec encoder caps (both now hardened in `RUNTIME_CRASH_AUDIT.md`).
- **Practical Strategy:** Communicate **Dual Live (supported phones) + 2-Step Capture (all phones)** honestly in store screenshots (`store listing 1 Dec 2026.md`), highlight **Reaction Mode** and **2-Format (9:16 + 16:9)** which work on *every* phone regardless of concurrent hardware, and evaluate Tier-1 Pro features only after 90-day retention data.

## Go / No-Go Scorecard

| Dimension | Assessment | Decision implication |
| --- | --- | --- |
| Demand | Strong mobile creator niche (vlogs, reactions, unboxings) | Continue & measure |
| Platform risk | Zero third-party social/API dependency; pure CameraX + GL + Media3 | High independence |
| Feasibility | Phases A–F + P0–P2 crash audit fixes completed | Run real-device R8 verification |
| Policy exposure | `CAMERA`, `RECORD_AUDIO`, optional `POST_NOTIFICATIONS`, Data Safety | Verify Firebase consent & Play listing |
| Monetization | Intentionally 100% free (Ads/Billing deferred by owner `2026-12-16`) | Revisit after 90-day retention proof |
| Standalone fit | Distinct creator workstation (`Reaction` + `Dual-Format` + `Teleprompter`) | Strong Conditional GO |
