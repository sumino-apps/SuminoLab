# Calculator Vault: Market Research and Decision Brief

Product: Sumino Apps, `com.sumino.calculatorlock.photo.vault`.

## Recommendation

Position **Calculator Vault** as a **zero-internet, AES-256-GCM encrypted local media & document sanctuary** disguised as a working calculator. Compete directly against ad-bloated, permission-heavy rivals (*HideU* and *Calculator Lock* clones) on **true offline safety (no `INTERNET` permission)**, **Photo Picker privacy**, **30-day Trash**, and **Argon2id `.cvault` backups**. Keep store metadata transparent to pass Google Play policy.

## Research Pack

- [Go / No-Go & Investment Decision](GO_NO_GO_DECISION.md)
- [Documented Product Baseline](DOCUMENTED_PRODUCT_BASELINE.md)
- [Competitors and Review Evidence](COMPETITORS_AND_REVIEW_EVIDENCE.md)
- [Revenue Model and Unit Economics](REVENUE_MODEL.md)
- [Dependency, Future Scope, and Roadmap](DEPENDENCY_AND_ROADMAP.md)
- [Sources and Research Limitations](SOURCES.md)

## Audience Priorities

| Segment | Job to be done | Trust / Adoption Driver | Priority |
| --- | --- | --- | --- |
| Everyday privacy-seekers (shared devices/family phones) | Hide personal photos, videos, and private notes behind a normal-looking calculator | Zero internet permission, smooth real calculator, reliable unhide | Primary |
| Security-conscious professionals & travelers | Store confidential PDFs/IDs/receipts offline with coercion protection | AES-256-GCM + SQLCipher, Decoy PIN vault, `.cvault` backup | Primary |

## Ground Reality: Real Value, Payer Behavior & Country Demand

### 1. Does the App Have Real Value & Do Users Actually Pay?
- **Real Value (Yes):** Millions of users on shared or inspected Android phones genuinely want local, password-locked media/document storage.
- **Who Actually Pays (Ground Reality):** Most casual users expect basic photo/video hiding for free and tolerate light monetization—**except** locking "unhide/export" triggers immediate 1-star outrage. Actual payers in the market pay **$1.99–$9.99 (one-time/Pro)** for **ad removal, Decoy/Fake PIN vaults, icon disguises, intruder selfie logs, and backup/recovery tools**.

### 2. Where Demand Is Highest (By Country Tier)
- **High-Volume Markets (Tier-2 / Tier-3):** India, Indonesia, Brazil, Pakistan, Bangladesh, Middle East, Mexico. Massive organic search volume (`100M+` category scale) driven by shared family devices and high mobile-only usage.
- **High-ARPU Markets (Tier-1):** United States, UK, Canada, Australia, EU. Lower install volume than Tier-3, but much higher willingness to pay for zero-internet, AES-256-GCM security without ad trackers.

### 3. What Happens If You Target Tier-3 Countries?
- **Pros:** Huge organic install velocity and easy keyword discovery.
- **Cons / Reality Check:** High support/1-star risk if users clear app data or uninstall without understanding local encryption (losing photos permanently), and very low conversion on recurring subscriptions.
- **Practical Strategy:** Make **PIN recovery + `.cvault` backup reminders** unmistakable in the Vault Dashboard, never paywall unhide/restore, and consider an optional low-ticket **one-time Pro unlock** if monetization is enabled later.

## Go / No-Go Scorecard

| Dimension | Assessment | Decision implication |
| --- | --- | --- |
| Demand | Huge evergreen category (`100M+`–`270M` leaders) | Strong organic demand |
| Platform risk | Zero network/cloud/server dependency (`INTERNET` omitted) | High independence |
| Feasibility | Clear `:core:security` + AES-256-GCM + SQLCipher spec | Verify backup/unhide reliability |
| Policy exposure | `<activity-alias>` disguises & Fake Crash need transparent Play listing | Audit Play Deceptive Behavior rules |
| Monetization | Currently excluded in `APP_FUNCTIONAL_SCOPE.md` (`$0`) | Optional one-time Pro later |
| Standalone fit | Strong privacy-first alternative to ad-heavy clones | Conditional GO |
