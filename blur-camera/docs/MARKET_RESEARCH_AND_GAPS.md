# Privacy Camera (Face Blur): Market Research and Decision Brief

Product: Sumino Apps, `com.sumino.face.blur.camera`.

## Recommendation

Launch **Privacy Camera — Face Blur Camera** as a standalone, honest, on-device privacy camera and editor. Lead positioning with **"blur faces live while you shoot—nothing uploaded, EXIF/GPS stripped, no watermarks"**, targeting parents, creators/vloggers, schools/small businesses, and journalists/activists. Complete 16KB native alignment, R8 device validation, and ML Kit Data Safety disclosure before release.

## Research Pack

- [Go / No-Go & Investment Decision](GO_NO_GO_DECISION.md)
- [Documented Product Baseline](DOCUMENTED_PRODUCT_BASELINE.md)
- [Competitors and Review Evidence](COMPETITORS_AND_REVIEW_EVIDENCE.md)
- [Revenue Model and Unit Economics](REVENUE_MODEL.md)
- [Dependency, Future Scope, and Roadmap](DEPENDENCY_AND_ROADMAP.md)
- [Sources and Research Limitations](SOURCES.md)

## Audience Priorities (`MARKET_RESEARCH.md` §2 & §5)

| Segment | Job to be done | Key Hook / Value Driver | Priority |
| --- | --- | --- | --- |
| Parents ("sharenting" privacy) | Share photos of own kids at school/events without exposing other children's faces | "Keep my child visible" (`1.5×` front lens / tap face) + no GPS in file | Primary |
| Creators & street/travel vloggers | Film public scenes without YouTube privacy complaints from bystanders | Live blur while recording, up to 4K export, zero watermarks | Primary |
| Schools, coaching centres & small businesses (India DPDP / UK ICO / EU GDPR) | Post classroom/event/customer photos responsibly | Fast face + text/screen masking, Solid cover, no cloud upload | Secondary |
| Journalists, activists & field workers | Protect sources, protesters, or client screens/documents in photos | Unmasked originals stay in private cache (no gallery auto-backup leak) | Secondary |

## Ground Reality: Real Value, Payer Behavior & Country Demand

### 1. Does the App Have Real Value & Do Users Actually Pay?
- **Real Value (Yes):** Android lacks a built-in "blur all faces" camera, and competitors force `540p/720p` caps, watermarks, or save unmasked originals into cloud-synced camera rolls.
- **Who Actually Pays (Ground Reality):** Casual users want quick free photo blurring and won't pay `$4–$6/week` for a single photo. Actual payers (proven on iOS equivalents at `$3.99/mo` or `$19.99–$23/yr`) are **vloggers/creators, schools, small businesses, and frequent posters** who need **HD/4K video blur, batch multi-photo processing, license-plate detection, and keyframe object tracking**.

### 2. Where Demand Is Highest (By Country Tier)
- **High-ARPU Primary Markets (Tier-1):** United States, UK, Ireland, EU, Canada, Australia. High awareness of sharenting risks (APA/UK/DPC studies), strict school photo guidance, and YouTube creator privacy rules; strong willingness to pay `$19.99/yr` for video privacy tools.
- **High-Volume Emerging Markets (Tier-2 / Tier-3):** India (DPDP Act 2023 awareness among schools/coaching centers/businesses), Brazil, Indonesia, LATAM.

### 3. What Happens If You Target Tier-3 Countries?
- **Pros:** Good organic installs for "blur face photo/video" and growing institutional privacy awareness (schools, coaching centers, small businesses).
- **Cons / Reality Check:** Budget mid-range phones (e.g., Redmi 9 tier) struggle thermally with live GPU video masking (already mitigated by hiding 4K/60fps during live masking and stepping down to 720p when thermally `SEVERE`), and willingness to pay `$20/yr` subscriptions is very low.
- **Practical Strategy:** Ship V1 free without watermarks to build 4.5★+ ratings and trust globally; optimize Tier-1 ASO around **"live face blur camera"**, and later gate pro-creator extras (batch, license plates, editor emoji) rather than basic privacy.

## Go / No-Go Scorecard

| Dimension | Assessment | Decision implication |
| --- | --- | --- |
| Demand | Clear niche across parents, creators, schools, and privacy users (`PutMask` `~500K+`) | Solid organic niche |
| Platform risk | Zero social-API dependency; ML Kit `datatransport` sends anonymous diagnostics only | Declare honestly in Data Safety |
| Feasibility | M1–M8 built & Redmi-tested; M10 release readiness open | Verify 16KB `.so` alignment & R8 |
| Policy exposure | No biometric templates; honest "detection can miss faces" copy; `CAMERA`/`RECORD_AUDIO` | Rewrite privacy policy & Data Safety |
| Monetization | V1 intentionally 100% free (Paywall on hold until post-V1 update) | Zero V1 revenue |
| Standalone fit | Unique "live blur camera" wedge on Android | Conditional GO |
