# Aqua Water Reminder: Market Research and Decision Brief

Product: Sumino Apps, `com.sumino.aqua.water.reminder`.

## Recommendation

Launch and grow **Aqua Water Reminder** as a **fast, offline-first, Material 3 hydration tracker** that solves the biggest complaints on Android: zero ads interrupting 1-tap logging, free drink types (coffee/tea/juice/milk with BHI hydration factors), zero-app-open Glance widgets & QS tile, and built-in OEM reminder diagnostics (`CheckRemindersScreen`). Align Play Console declarations and complete R8 verification (`P2-8`) before scaling ASO.

## Research Pack

- [Go / No-Go & Investment Decision](GO_NO_GO_DECISION.md)
- [Documented Product Baseline](DOCUMENTED_PRODUCT_BASELINE.md)
- [Competitors and Review Evidence](COMPETITORS_AND_REVIEW_EVIDENCE.md)
- [Revenue Model and Unit Economics](REVENUE_MODEL.md)
- [Dependency, Future Scope, and Roadmap](DEPENDENCY_AND_ROADMAP.md)
- [Sources and Research Limitations](SOURCES.md)

## Audience Priorities

| Segment | Job to be done | Likely Retention / Payment Driver | Priority |
| --- | --- | --- | --- |
| Daily desk workers & students | Remember to drink water during busy hours without spammy alarms | 1-tap Glance widgets, QS tile, pause presets (`1h/2h`), quiet hours | Primary |
| Fitness, health & bottle drinkers | Track water + coffee/tea/electrolytes accurately with smart targets | BHI Drink Types (`countedMl`), bottle fractions (`¼–Full`), Goal Estimator, CSV export | Primary |
| Privacy-first users | Track hydration without accounts, cloud servers, or ad trackers | 100% local Room storage, JSON backup/restore, optional one-time Supporter IAP | Secondary |

## Ground Reality: Real Value, Payer Behavior & Country Demand

### 1. Does the App Have Real Value & Do Users Actually Pay?
- **Real Value (Yes):** Smart reminders, 1-tap widgets, bottle fractions, and OEM alarm diagnostics genuinely help users build a consistent daily hydration habit.
- **Who Actually Pays (Ground Reality):** Casual users expect basic water logging and reminders to be **100% free** and immediately 1-star apps that fire interstitial ads after every glass or lock coffee/tea behind subscriptions. Actual payers (proven by *Water Goose* at `$9.99` one-time and *WaterMinder* at `~$15/yr`) are **committed fitness/minimalist users** who pay a modest one-time fee for **ad-free craft, extra visual themes, deeper insights, or Health Connect / Wear OS integration**.

### 2. Where Demand Is Highest (By Country Tier)
- **High-Volume Markets (Tier-2 / Tier-3):** India, Brazil, Mexico, Indonesia, Southeast Asia, Middle East. Strong organic volume especially during hot summers and fitness waves.
- **High-ARPU Markets (Tier-1):** United States, UK, Canada, Australia, Germany/EU. Strongest appreciation for zero-ad, no-account Material 3 privacy apps and highest willingness to pay for optional Pro/Supporter or Health Connect upgrades.

### 3. What Happens If You Target Tier-3 Countries?
- **Pros:** High seasonal organic downloads (summer peaks) and strong review volume if notifications work reliably on Xiaomi/Vivo/Samsung/Realme phones.
- **Cons / Reality Check:** Very low AdMob eCPM (if ads were ever enabled), near-zero subscription conversion, and high sensitivity to OEM background battery killers silencing reminders.
- **Practical Strategy:** Keep core logging, drink types, widgets, and backup 100% free globally to earn `4.7★+` ratings; rely on `CheckRemindersScreen` for Tier-3 OEM stability, and target **Tier-1** ASO if introducing an optional `$4.99–$9.99` one-time Supporter/Pro pack later.

## Go / No-Go Scorecard

| Dimension | Assessment | Decision implication |
| --- | --- | --- |
| Demand | Evergreen health/habit category (`10M+`–`50M+` leaders) | Strong organic potential |
| Platform risk | Zero third-party social/API dependency; pure Room + AlarmManager + Glance | High independence |
| Feasibility | V2 built (`19 Dec 2026`), P0/P1 audit items resolved | Complete R8 & test verification (`P2-8`) |
| Policy exposure | Exact Alarm fallback, Health/Medical disclaimer, Firebase consent, store listing mismatch | Align Play header vs. "no ads" copy |
| Monetization | Currently unmonetized (`$0`; SDKs declared but inactive) | Keep free for launch; optional IAP later |
| Standalone fit | Distinct Android Material 3 & privacy leader | Strong GO |
