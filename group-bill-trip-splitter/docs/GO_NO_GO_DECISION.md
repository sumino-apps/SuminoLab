# No-Cap Group Bill & Trip Expense Splitter: Go / No-Go & Investment Decision

> **Context:** Pre-build concept for a fast, fair group bill & trip expense splitter targeting users frustrated by *Splitwise* paywalls. No code or UI has been built yet.

## 1. Go / No-Go Decision
**Verdict: Conditional GO — Massive Viral Demand Triggered by *Splitwise*'s 4-Expense/Day Cap, Conditional on Choosing Offline-First Ledger vs. Cloud Multi-User Sync Scope.**

- **Why GO:**
  1. **Category Leader Self-Sabotaged:** *Splitwise* crippled its free Play Store tier by capping users at **4 expenses per day** behind a **`~$60/year`** subscription—causing widespread 1-star Play Store and Reddit anger, especially among vacation groups who easily log 8–15 expenses daily!
  2. **Competitors Still Leave Openings:** *Tricount* absorbed huge *Splitwise* migration by staying free, **but** heavily promotes *bunq* digital banking products in-app and removed direct CSV/PDF exports; *Settle Up* restricts recurring bills and deep history behind *Group Premium* + ads.
  3. **Built-In Group Virality (`K > 3`):** One trip organizer sets up the group and immediately invites 3–10 friends—creating organic installs with `$0` ad spend if shared links/summaries feel effortless.
- **Why Conditional:**
  1. **Cloud Sync vs. `$0` Server Cost Trade-Off:** Real-time multi-device editing (where 5 friends each log bills from their own phones) requires Firebase/Supabase sync, authentication, and Play Account Deletion compliance (plus Android + iOS mixed-group demand!). Conversely, an **Offline-First Single-Organizer Trip Splitter** (with instant shareable Web-view/PDF/WhatsApp settlement cards) costs `$0` to run in V1, **but** cannot let 5 iPhone+Android friends edit simultaneously.

## 2. Pros & Cons
- **Pros:** Enormous organic search demand ("Splitwise alternative", "trip expense splitter"); clear competitor hatred over 4/day expense caps and `$60/yr` pricing; high viral group invite potential; great fit for **Single-Trip Pass (`$2.99`)** monetization.
- **Cons:** Mixed Android + iPhone friend groups expect cross-platform access if live cloud sync is promised; *Tricount* already sits as a free competitor backed by *bunq*; recurring backend hosting costs if real-time sync + receipt image storage are unrestricted for free users.

## 3. Ground Reality (Willingness to Pay & Country Demand)
- **Top Demand Countries:**
  - **Tier-1:** USA, UK, Canada, Germany, Australia (group vacations, ski/road trips, shared apartment roommates). High willingness to pay `$2.99` for a vacation pass or `$9.99/yr` vs. `$60/yr` *Splitwise*.
  - **Tier-2 / Tier-3:** India, Brazil, Southeast Asia (college roommates, Goa/Manali trips, office outings).
- **Tier-3 Reality:** Indian users **hate `$60/yr` subscriptions** (`₹5,000/yr`), love **UPI settle-up links**, and happily pay tiny one-time trip packs (`₹49–₹99` / Lifetime `₹199`) or accept light post-trip ads if daily expenses are unlimited!

## 4. Investment Decision
**Greenlight ONLY with a clear architectural choice upfront:** either (1) build **Offline-First Organizer Ledger + Shareable WhatsApp/PDF/UPI Settlement** first (`$0` server cost, validate ASO), OR (2) commit to lightweight **Firebase/Supabase + Link-Based Web Viewer** so mixed Android/iOS friend groups can view/settle without forcing iPhone friends to install an app.
