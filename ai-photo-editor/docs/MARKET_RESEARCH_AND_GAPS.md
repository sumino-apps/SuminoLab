# AI Photo Editor: Market Research and Decision Brief

Product: Pre-build concept (`AI Photo Editor: Hair, Outfit, Background & Portrait`).

## Recommendation

**Do not build a generic ad-supported AI Photo Editor.** High cloud GPU costs (`$0.015–$0.113/image`), `100M+–800M+` incumbents (*YouCam*, *Facetune*, *Lensa*, *Photoroom*), free native AI chat tools (*Gemini*/*ChatGPT*), and strict Google Play GenAI moderation rules make a broad consumer launch high-risk. Proceed **only** if scoped to a focused, credit-gated **Tier-1 paid workflow** (with on-device background removal as the free funnel).

## Research Pack

- [Go / No-Go & Investment Decision](GO_NO_GO_DECISION.md)
- [Documented Product Baseline](DOCUMENTED_PRODUCT_BASELINE.md)
- [Competitors and Review Evidence](COMPETITORS_AND_REVIEW_EVIDENCE.md)
- [Revenue Model and Unit Economics](REVENUE_MODEL.md)
- [Dependency, Future Scope, and Roadmap](DEPENDENCY_AND_ROADMAP.md)
- [Sources and Research Limitations](SOURCES.md)

## Audience Priorities (If Built)

| Segment | Job to be done | Willingness to pay | Fit |
| --- | --- | --- | --- |
| Small e-commerce / boutique sellers | Swap backgrounds, put products on clean studio/AI fashion scenes | High (`$9.99/mo` or credit packs) | Best commercial fit |
| Job seekers & professionals | Generate clean studio headshots, formal outfit swaps, clean backgrounds | Medium–High (one-time `$4.99–$19.99` pack) | Strong niche fit |
| Casual selfie/social users | Fun hair colors, trendy outfits, portrait filters | Very low in Tier-3; high churn in Tier-1 | Negative margin if ad-funded |

## Ground Reality: Real Value, Payer Behavior & Country Demand

### 1. Does the Idea Have Real Value & Do Users Actually Pay?
- **Real Value (Yes, for specific outcomes):** Trying a new hairstyle before a salon visit, creating a LinkedIn headshot, or cleaning product photos has real value.
- **Who Actually Pays (Ground Reality):** Casual users want to play with 10 hairstyles/outfits for free and immediately uninstall when asked to pay `$8/month`—while costing you `$0.20–$0.50` in cloud GPU API bills during those 10 tries! Only **professionals, online sellers, and Tier-1 buyers** reliably pay enough to cover cloud inference + Play Store 15–30% fees + acquisition costs.

### 2. Where Demand Is Highest (By Country Tier)
- **High-ARPU Markets (Tier-1):** United States, UK, Canada, Australia, Western Europe, Japan/Korea. High `$7.99–$9.99/mo` subscription & credit-pack tolerance; justifies `$0.03–$0.05` API calls.
- **High-Volume Markets (Tier-2 / Tier-3):** India, Indonesia, Brazil, Philippines, Pakistan, Middle East. Massive install curiosity for AI outfit/hair swaps, **but catastrophic unit economics** if cloud APIs are exposed to free/ad-supported users.

### 3. What Happens If You Target Tier-3 Countries?
- **Pros:** Viral install spikes if marketed on Reels/Shorts.
- **Cons / Reality Check:** **Guaranteed financial loss** unless strictly paywalled before cloud GPU calls. A single Tier-3 user watching 5 rewarded ads generates `~$0.005–$0.01`, while 5 cloud outfit/portrait edits cost you `$0.15–$0.25`. Subscriptions (`$7.99/mo`) also fail to convert in Tier-3.
- **Practical Strategy:** If launched, keep **Background Removal on-device** (free, `$0` API cost) and **strictly lock Cloud Hair/Outfit/Portrait AI behind pre-paid Credits** (never free unlimited trials, never rewarded-ad-unlocked cloud diffusion).

## Go / No-Go Scorecard

| Dimension | Assessment | Decision implication |
| --- | --- | --- |
| Demand | Huge category (`100M+–800M+`), but heavily saturated | Needs razor-sharp niche |
| Unit economics | Cloud GPU (`$0.015–$0.113/img`) > Tier-3 ad revenue (`~$0.001/ad`) | **Critical blocker** without strict paid credits |
| Feasibility | Requires backend proxy, billing verification, moderation pipeline, and GPU APIs | Heavy engineering vs. offline apps |
| Policy exposure | Play GenAI Policy (mandatory in-app report button, NCII/deepfake blocks, selfie Data Safety) | High compliance burden |
| Standalone fit | High risk for indie solo builder unless credit-gated in Tier-1 | Conditional NO-GO (broad) / Niche-only GO |
