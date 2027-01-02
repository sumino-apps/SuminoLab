# On-Site Micro-Invoice & Instant QR Receipt: Go / No-Go & Investment Decision

> **Context:** Pre-build concept for a 20-second offline mobile receipt, parts-and-labor bill, and dynamic payment QR app for solo service techs (`$0` server cost).

## 1. Go / No-Go Decision
**Verdict: Strong GO (Fast Zero-Risk Solo Build with Dual Tier-1 + India Demand) — Beats *Invoice Simple*'s 3-Invoice Cap & Recurring Subscription Jumps.**

- **Why GO:**
  1. **Direct Backlash Against *Invoice Simple*'s Paywalls:** Users praise *Invoice Simple*'s field speed **but** hate the tiny `~3`-invoice free cap, steadily rising subscriptions (`~$6.99+/mo`), and unexpected annual auto-renewal complaints.
  2. **Solves *Wave*'s Mobile-Companion Weakness:** *Wave* is great on desktop, **but** overkill for a technician finishing a `20-minute` AC repair or lock change who just wants to add parts + labor, show a **payment QR code** on their phone, and WhatsApp a clean receipt immediately.
  3. **Zero Backend & Zero Payment Processing Liability (`$0` Server):** Instead of becoming a regulated payment processor taking `2.9% + $0.60`, the app generates standard local **UPI deep-link QR codes** (India) or custom static payment links/QR codes (PayPal/Venmo/bank info in Tier-1) so money goes **100% directly to the technician** with zero fees!
- **Why Careful Execution Matters:**
  1. **Avoid Accounting/ERP Bloat:** Do NOT chase full double-entry bookkeeping, inventory warehouses, or payroll. Win strictly on **20-second on-site speed + instant QR display + clean WhatsApp PDF receipt**.

## 2. Pros & Cons
- **Pros:** `$0` server cost; zero payment-processor licensing/compliance headaches; instant global + India usefulness (`UPI QR` is massive in India!); pure Kotlin + Compose + Room + `PdfDocument`; zero risky Play permissions.
- **Cons:** Saturated generic "invoice maker" keywords (win via ASO around **fast service receipt + UPI/QR payment + repair job bill**); solo buyers hate paying monthly—One-Time Pro is essential.

## 3. Ground Reality (Willingness to Pay & Country Demand)
- **Top Demand Countries:**
  - **India (Huge Volume):** AC/appliance repair, electricians, plumbers, car detailers, tutors — dynamic **`upi://pay` exact-amount QR + GST/non-GST PDF receipt** sent on WhatsApp converts cleanly at `₹249–₹349` Lifetime.
  - **Tier-1 (USA, UK, Canada, Australia):** Handymen, mobile mechanics, locksmiths, cleaners paying **`$14.99–$19.99` One-Time Pro** to escape `$7–$15/mo` invoice apps.

## 4. Investment Decision
**Strong GO.** Build the **Parts & Labor Quick-Tap Catalog → Instant Exact-Amount Payment QR Modal → Branded `PdfDocument` WhatsApp/SMS Share** loop first.
