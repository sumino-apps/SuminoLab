# ScriptTake: Video Teleprompter — Market Research and Decision Brief

Product: Sumino Apps, `com.sumino.scripttake.video.camera.teleprompter`.

## Recommendation

Launch and grow **ScriptTake: Video Teleprompter** as a standalone, camera-first creator workstation. Lead positioning with **zero watermarks**, **no forced sign-up**, **live mic VU meter + Bluetooth audio verification**, **line-level retake**, and **silence trimming + captions**. Clear all P0 Play Policy blockers first, measure 90-day launch retention, and prioritize **on-device Voice-Follow Scroll** + **Localization** before introducing the V2 Pro paywall.

## Research Pack

- [Go / No-Go & Investment Decision](GO_NO_GO_DECISION.md)
- [Documented Product Baseline](DOCUMENTED_PRODUCT_BASELINE.md)
- [Competitors and Review Evidence](COMPETITORS_AND_REVIEW_EVIDENCE.md)
- [Revenue Model and Unit Economics](REVENUE_MODEL.md)
- [Dependency, Future Scope, and Roadmap](DEPENDENCY_AND_ROADMAP.md)
- [Sources and Research Limitations](SOURCES.md)

## Audience Priorities

| Segment | Job to be done | Likely payment driver (V2+) | Priority |
| --- | --- | --- | --- |
| YouTube, Reels & Shorts creators | Film talking-head videos fast with natural eye contact and clean mic audio | Unlimited scripts, Voice-Follow scroll, 4K/60fps, auto-captions/SRT, silence trim | Primary |
| Educators, coaches & course makers | Deliver long multi-section lectures using DOCX/PDF scripts & pacing cues | PDF/DOCX import, line-level retake, version history, remote/clicker | Primary |
| Remote pros & founders | Record product demos, pitches, and async video updates in few takes | Practice mode, fast camera-first launch, Bluetooth mic reliability | Secondary |

## Ground Reality: Real Value, Payer Behavior & Country Demand

### 1. Does the App Have Real Value & Do Users Actually Pay?
- **Real Value (Yes):** Reading smoothly while maintaining lens eye contact—plus verifying mic levels live and auto-trimming silent pauses—genuinely saves creators hours of retakes and editing.
- **Who Actually Pays (Ground Reality):** Casual hobbyists often settle for free CapCut or Instagram Reels prompters. Actual payers are **consistent YouTubers, educators, coaches, realtors, and solo founders** who hate BIGVU/Teleprompter.com's `$15–$20/mo` recurring lock-in and gladly pay **$29.99/yr or $59.99 Lifetime** (`pro.md`) for **Voice-Follow scroll, PDF/DOCX import, line-level retake, 4K/60fps, and captions**—with zero watermarks.

### 2. Where Demand Is Highest (By Country Tier)
- **High-ARPU Primary Target (Tier-1):** United States, UK, Canada, Australia, Western Europe. Strongest willingness to pay `$29.99/yr` or `$59.99` Lifetime for watermark-free creator tools.
- **High-Volume Growth Markets (Tier-2 / Tier-3):** India, Brazil, Mexico, Indonesia, Southeast Asia. Massive Reels/Shorts/YouTube educator boom, currently constrained by English-only UI.

### 3. What Happens If You Target Tier-3 Countries?
- **Pros:** Huge organic install volume from mobile-first educators, coaches, and short-form creators.
- **Cons / Reality Check:** `$6.99/mo` or `$59.99` Lifetime has very low conversion in Tier-3 unless localized with Google Play PPP pricing templates; English-only UI caps adoption; budget phones are sensitive to 10k+ word `Offscreen` layer crashes (`SCR-48`).
- **Practical Strategy:** Fix `SCR-48` performance for budget devices, ship **Tier-1 English** cleanly first to validate retention, and add **Hindi + top 8–10 languages** + PPP pricing before pushing Tier-2/Tier-3 growth.

## Go / No-Go Scorecard

| Dimension | Assessment | Decision implication |
| --- | --- | --- |
| Demand | Strong creator niche (`100K`–`1M+` category leaders) | Continue & measure |
| Platform risk | Zero third-party social/API dependency; pure CameraX + Media3 + Room | High independence |
| Feasibility | Rich v1 built (`D:\ScriptTake`), P0/P1 audit items clearly mapped | Clear audit checklist first |
| Policy exposure | P0 `READ_MEDIA_VIDEO` (`PhotoAndVideoPolicy`) & unused `POST_NOTIFICATIONS` must be verified removed | Fix Manifest before Play upload |
| Monetization | V1 free (owner decision); V2 `$29.99/yr` / `$59.99` Lifetime spec compliant (`pro.md`) | Validate retention before gating |
| Standalone fit | Strong creator workflow utility | Conditional GO |
