# InkPad-Notes: Market Research and Decision Brief

Product: Sumino Apps, `com.sumino.notes.notebook.handwriting.pdf` (working title **InkPad** — rename before Play Store release).

## Recommendation

Build and launch as a **native, local-first handwriting notebook and PDF annotation app** tailored for **non-Samsung Android tablets** (plus full phone support via `Compact`/`Medium`/`Expanded` layouts). Avoid cloud sync and paywall caps in V1; compete on **smooth native `androidx.ink` writing**, **clean Material 3 tablet UI**, **vector PDF markup**, and **reliable `.inkpad` SAF backup**.

## Research Pack

- [Go / No-Go & Investment Decision](GO_NO_GO_DECISION.md)
- [Documented Product Baseline](DOCUMENTED_PRODUCT_BASELINE.md)
- [Competitors and Review Evidence](COMPETITORS_AND_REVIEW_EVIDENCE.md)
- [Revenue Model and Unit Economics](REVENUE_MODEL.md)
- [Dependency, Future Scope, and Roadmap](DEPENDENCY_AND_ROADMAP.md)
- [Sources and Research Limitations](SOURCES.md)

## Audience Priorities

| Segment | Job to be done | Likely payment driver (Post-V1) | Priority |
| --- | --- | --- | --- |
| Students on non-Samsung tablets (Lenovo, Pixel, OnePlus, Xiaomi, Tab A non-S-Pen) | Take handwritten lecture notes & annotate PDF slides without 3–5 notebook caps | Study cards, handwriting search/ink-to-text, audio sync, custom templates | Primary |
| Professionals & teachers | Mark up, sign, and export PDFs cleanly without lag or account walls | Unlimited PDF tools, external display presentation, extra export formats | Primary |
| Galaxy users wanting better organization | Alternative to Samsung Notes when needing nested folders, richer templates, or PDF workflows | Clean organization & templates (do not compete on S Pen latency claims) | Secondary |

## Ground Reality: Real Value, Payer Behavior & Country Demand

### 1. Does the App Have Real Value & Do Users Actually Pay?
- **Real Value (Yes):** Android tablet handwriting & PDF markup is a major pain point—most popular iPad ports (*Goodnotes*, *Notability*) either lag on Android or aggressively cap free notebooks at 3–5 files.
- **Who Actually Pays (Ground Reality):**
  - Students resist `$10–$80/yr` subscriptions on top of buying a budget/mid-range Android tablet, and hate "paywall creep" (moving previously free features behind Pro).
  - Actual payers (when V2+ monetization is added) pay for **genuine power workflows**—one-time/fair annual upgrades for **offline Study Cards, Voice/Audio-to-Stroke sync, Handwriting Search/OCR, Custom Templates, or Presentation Laser Mode**—never for removing artificial 3-notebook caps.

### 2. Where Demand Is Highest (By Country Tier)
- **High-ARPU Primary Target (Tier-1):** United States, UK, Canada, Australia, Germany/EU, Japan/Korea. High tablet penetration among college students and professionals; strong willingness to pay in USD for reliable iPad-grade Android alternatives (default page size **Letter** for US-first).
- **High-Volume Secondary Markets (Tier-2 / Tier-3):** India, Brazil, Indonesia, Southeast Asia. High student volume on budget tablets (Lenovo, Xiaomi, Redmi Pad) and Android phones, though price sensitivity is very high.

### 3. What Happens If You Target Tier-3 Countries?
- **Pros:** Large student volume using budget Android tablets and phones for PDF lecture notes and exam prep.
- **Cons / Reality Check:** Very low willingness to pay for `$10+/yr` subscriptions, high proportion of older/budget tablets lacking front-buffered low-latency ink APIs (API 29+) or active styluses, and low AdMob eCPM if ads were ever used.
- **Practical Strategy:** Keep V1 focused on **US / Tier-1 (English)** first as documented in `PROJECT_OVERVIEW.md`, while keeping `minSdk = 26` and smooth vector ink so budget/older tablets globally still run reliably.

## Go / No-Go Scorecard

| Dimension | Assessment | Decision implication |
| --- | --- | --- |
| Demand | Underserved non-Samsung Android tablet handwriting + PDF gap | Strong opportunity |
| Platform risk | Zero third-party cloud/social dependency; pure AndroidX (`androidx.ink`, `PdfRenderer`) | High independence |
| Feasibility | Requires early hardware spike for ink latency & palm rejection | Validate M1 spike first |
| Policy exposure | Zero runtime permissions in V1; must rename working title "InkPad" & verify 16KB `.so` libs | Clean Play compliance |
| Monetization | V1 intentionally 100% free (no ads/paywall); future V2 Pro possible | Zero V1 revenue |
| Standalone fit | Clear differentiation vs. Galaxy-only / laggy PWA / capped rivals | Conditional GO |
