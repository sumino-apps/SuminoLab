# Document Scanner: Market Research and Decision Brief

Product: Pre-build concept (`Document Scanner`).

## Recommendation

**Do not build a standalone "scan-to-PDF" wrapper app.** With *Google Drive* pre-installed and *Adobe Scan* free, a basic scanner lacks a competitive moat. Proceed **only** if positioned as a **Zero-Account, Offline Privacy Scanner + PDF/ID/Receipt Organizer** (combining ML Kit scanning with offline OCR, PDF merge/compress/lock, and ID-card front+back layout).

## Research Pack

- [Go / No-Go & Investment Decision](GO_NO_GO_DECISION.md)
- [Documented Product Baseline](DOCUMENTED_PRODUCT_BASELINE.md)
- [Competitors and Review Evidence](COMPETITORS_AND_REVIEW_EVIDENCE.md)
- [Revenue Model and Unit Economics](REVENUE_MODEL.md)
- [Dependency, Future Scope, and Roadmap](DEPENDENCY_AND_ROADMAP.md)
- [Sources and Research Limitations](SOURCES.md)

## Audience Priorities (If Differentiated)

| Segment | Job to be done | Willingness to pay | Priority |
| --- | --- | --- | --- |
| Students & job applicants | Scan handwritten notes, certificates, and front+back ID cards into exact-KB PDFs without watermarks | Low (free + light ads / one-time `₹99–₹199`) | Primary volume |
| Freelancers & office staff | Scan receipts/contracts offline without Adobe login or CamScanner watermarks, extract OCR text, sign/lock PDFs | Medium (`$4.99–$14.99` one-time Lifetime Pro) | Primary revenue |

## Ground Reality: Real Value, Payer Behavior & Country Demand

### 1. Does the Idea Have Real Value & Do Users Actually Pay?
- **Real Value (Yes, Commoditized):** Scanning paper to PDF is an everyday need, **but** Android users already have *Google Drive* and *Adobe Scan* for free.
- **Who Actually Pays:** Almost nobody pays monthly subscriptions just to crop a document anymore. Users only pay a **modest one-time fee (`$4.99–$14.99`)** for **ad-free batch scanning, unlimited offline OCR, e-signatures, PDF password/compression tools, and zero watermarks** without an account.

### 2. Where Demand Is Highest & Tier-3 Impact
- **Tier-2 / Tier-3 (India, Indonesia, Brazil, SEA):** Huge download volume from students/exam forms, but tiny AdMob eCPM and near-zero subscription conversion.
- **Tier-1 (US, UK, EU):** Dominated by Apple Notes/Files on iOS and Adobe/Google Drive on Android; high competition for ASO keywords.

## Go / No-Go Scorecard

| Dimension | Assessment | Decision implication |
| --- | --- | --- |
| Demand | Huge category (`100M+`), but served by free built-in tools | Hard to differentiate alone |
| Feasibility | Very easy/cheap (`$0` via Google ML Kit Document Scanner API) | Zero moat by itself |
| Monetization | Tough standalone; needs PDF tools/vault/ID-card bundle | Conditional NO-GO standalone |
