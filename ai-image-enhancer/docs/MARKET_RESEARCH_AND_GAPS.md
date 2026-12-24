# AI Image Enhancer: Market Research and Decision Brief

Product: Pre-build concept (`AI Image Enhancer: Upscale, Restore, Deblur & Sharpen`).

## Recommendation

Proceed conditionally with an **AI Image Enhancer** ONLY under a **Hybrid Architecture**: run `2×/4×` upscaling and sharpening **on-device (`$0` API cost)** for free/ad-supported users, and gate heavy **cloud face/old-photo restoration (`$0.005–$0.01/img`)** behind **pre-paid Credit Packs or capped Pro Subscriptions**. Position directly against *Remini*'s pain points: **no faux-free trial traps, natural face fidelity, and fast offline sharpening**.

## Research Pack

- [Go / No-Go & Investment Decision](GO_NO_GO_DECISION.md)
- [Documented Product Baseline](DOCUMENTED_PRODUCT_BASELINE.md)
- [Competitors and Review Evidence](COMPETITORS_AND_REVIEW_EVIDENCE.md)
- [Revenue Model and Unit Economics](REVENUE_MODEL.md)
- [Dependency, Future Scope, and Roadmap](DEPENDENCY_AND_ROADMAP.md)
- [Sources and Research Limitations](SOURCES.md)

## Audience Priorities

| Segment | Job to be done | Willingness to pay | Priority |
| --- | --- | --- | --- |
| Families restoring old/vintage photos | Repair faded, scratched, low-res childhood or ancestor photos naturally | High (one-time `$4.99–$14.99` restoration credit pack without recurring subs) | Primary |
| Everyday users fixing blurry/compressed pics | Sharpen blurry portraits, night shots, or WhatsApp-compressed images | Medium (prefer free on-device or small one-time unlock over `$9.99/wk`) | Primary |
| E-commerce sellers, realtors & students | Upscale product photos or sharpen blurry scanned text/documents | Medium–High (batch upscale + document sharpen) | Secondary |

## Ground Reality: Real Value, Payer Behavior & Country Demand

### 1. Does the Idea Have Real Value & Do Users Actually Pay?
- **Real Value (Yes):** Fixing blurry memories, restoring old family prints, and upscaling compressed social/product images is a high-emotion, tangible utility.
- **Who Actually Pays (Ground Reality):** Casual users hate weekly subscriptions and trial traps (*Remini*'s #1 complaint), **but** users restoring old family photos or needing sharp business/product images happily buy **one-time Credit Packs (`$2.99–$9.99` for 20–50 restores)** or fair **Annual Pro** plans—provided the preview genuinely preserves the person's real face instead of inventing a plastic AI face.

### 2. Where Demand Is Highest (By Country Tier)
- **High-ARPU Markets (Tier-1):** United States, UK, Canada, Australia, EU. High nostalgia/genealogy old-photo restoration spend and high tolerance for `$4.99–$19.99` packs/subscriptions.
- **High-Volume Markets (Tier-2 / Tier-3):** India, Indonesia, Brazil, Philippines, Pakistan, Middle East. Massive install volume (mid-range phones lack Pixel Photo Unblur / Galaxy Enhance-X).

### 3. What Happens If You Target Tier-3 Countries?
- **Pros:** Huge organic install demand from mid-range/budget Android users wanting sharper photos.
- **Cons / Reality Check:** If Tier-3 free users hit a **cloud GPU** endpoint (`$0.005–$0.01/image`) funded only by Tier-3 rewarded ads (`~$0.0005–$0.002/ad`), **you will lose money on every free photo**. Subscriptions also churn near 100% in Tier-3.
- **Practical Strategy:** Keep **On-Device Upscale/Sharpen (`$0` server cost)** free + ad-supported for Tier-3 volume, and sell **low-cost one-time Credit Packs / Lifetime On-Device Pro** (`₹99–₹299` / `$2.99–$4.99`) so every cloud restoration call is profitable.

## Go / No-Go Scorecard

| Dimension | Assessment | Decision implication |
| --- | --- | --- |
| Demand | Massive proven market (*Remini* `100M+`), strong anti-Remini sentiment | Strong opportunity |
| Unit economics | Hybrid (`$0` on-device + `$0.005–$0.01` paid cloud) protects margins | **Must enforce hybrid split** |
| Feasibility | Needs LiteRT/NCNN `.tflite` spike (tiling/OOM + 16KB `.so`) + cloud proxy | Run 1-week tech spike first |
| Policy exposure | Play AI reporting button (for generative face restore), Photo Picker, Data Safety | Build reporting + disclosure early |
| Standalone fit | Safer and cheaper per call than generative hair/outfit AI | Conditional GO (Hybrid model) |
