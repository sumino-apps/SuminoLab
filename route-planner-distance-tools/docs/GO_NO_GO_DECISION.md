# Route Planner & Distance Tools: Go / No-Go & Investment Decision

> **Context:** Pre-build concept for a **Google Maps Platform API-based** Android app combining **Multi-Stop Route Planning** and **Distance Tools**. No code or UI has been built yet.

---

## 1. Go / No-Go Decision

**Verdict: Conditional NO-GO as a free/ad-supported Google-API route optimizer — Conditional GO ONLY if you split `$0` on-device geodesic distance tools from strictly subscription/quota-gated Google Routes optimization (primarily for Tier-1/courier pros or capped `≤25` stop trips).**

- **Why NO-GO for an uncapped free Google API app:**
  1. **Google Maps Platform Pricing Trap (2025–2026 Per-SKU Caps):** Google replaced the flat `$200` pooled credit with per-SKU monthly free caps (`5,000` free **Routes Pro / Waypoint Optimization** calls/mo, then **`$10.00 / 1,000`**; `10,000` free **Places Autocomplete** calls/mo, then **`$2.83 / 1,000`**; **Route Matrix** billed **per element** $Origins \times Destinations$ at `$5–$10 / 1,000 elements`). A single 30-stop distance matrix = `900` elements (`$9.00` if Pro—just for ONE route!).
  2. **25-Waypoint Hard Ceiling:** Google `Compute Routes` caps intermediate stops at **25 waypoints**, whereas professional courier drivers (*Circuit/Spoke* `10M+`) routinely optimize **50–150+ stops** per shift.
  3. **Tier-3 Ad Math Fails on API Calls:** Tier-3 ad eCPM pays fractions of a cent while every `Compute Routes Pro` + `Places Autocomplete` workflow costs `$0.01–$0.05+`.

---

## 2. Pros & Cons

### Pros
- **High willingness to pay among delivery/field pros:** Couriers, field technicians, and mobile sales reps gladly pay **`$9.99–$19.99/month`** (*Spoke/Circuit*, *RoadWarrior*) because optimized routes save fuel and 1–2 hours daily.
- **High-volume organic search for Distance Tools:** Distance/area measurement apps pull `500K–50M+` downloads, and **straight-line/geodesic distance math runs 100% on-device at `$0` API cost**.
- **Built-in navigation handoff:** Launching turn-by-turn directions into the user's installed Google Maps / Waze app via intents avoids building complex navigation UIs and respects Google Maps Platform ToS.

### Cons
- **Strict Google API cost scaling & ToS:** Every `optimizeWaypointOrder=true` call jumps to the Pro tier (`$10/1k` after `5,000`/mo); Google Maps ToS restricts caching route geometries or building competing turn-by-turn nav.
- **25-waypoint limit:** Cannot serve 50–150 stop heavy delivery couriers using Google `Compute Routes` alone without matrix chunking or a separate solver.
- **Free native competitor (*Google Maps*):** Casual users with 2–8 stops use free Google Maps directly unless you offer effortless **stop reordering**, **voice/OCR manifest entry**, or **multi-unit distance/radius tools**.

---

## 3. Competitor Research Summary

| Competitor | Observed Scale | Pricing & Model | Common 1★–3★ Complaints / Gaps |
| --- | --- | --- | --- |
| **Spoke (formerly Circuit)** | `10M+` couriers | Free (10 stops max), Lite `$9.99/mo`, Pro `$19.99/mo` | 10-stop free cap feels unusable for couriers; `$20/mo` feels steep for gig drivers; rigid mid-route edits |
| **RoadWarrior** | Millions | Free (8–10 stops), Pro `$14.99/mo`, Teams `$49/mo+` | Dated UI, rigid start/end base settings, paywalled bulk uploads |
| **Upper Route Planner** | SMB / Fleet | Starts `~$50/user/mo` | Too expensive and bloated for solo drivers |
| **Distance & Area Apps** (*Distance & Area Measurement*, *Measure Map*) | `500K`–`50M+`, `3.8–4.3★` | Free w/ ads + Pro IAP | Intrusive full-screen ads while tapping pins, GPS drift, paywalls on KML/CSV |

---

## 4. Investment Decision (Should You Put Time & Money Into It?)

**Short Answer: Do NOT build an unlimited Google-API route optimizer funded by ads. Proceed ONLY if you clearly pick one of these two financially safe architectures:**

1. **Path A — Smart Distance & Trip Tool (Lowest Risk):** Make geodesic point-to-point distance, radius circles, and elevation/unit tools **100% on-device (`$0` API cost)**, use session-tokenized/debounced Places Autocomplete, and lock Google Road-Route & `Waypoint Optimization` (`≤25` stops) behind **paid Pro / daily strict free caps (e.g., 3 road optimizations/day)**.
2. **Path B — Courier Multi-Stop Optimizer (Higher ARPU, Harder Scope):** Price at **`$7.99–$14.99/mo`** (undercutting *Circuit/Spoke*'s `$19.99/mo`) with a **strict ≤5–10 stop free cap** (`Essentials` only, no `Pro` optimization on free tier), voice/OCR stop entry, and Google Maps/Waze turn-by-turn handoff.
