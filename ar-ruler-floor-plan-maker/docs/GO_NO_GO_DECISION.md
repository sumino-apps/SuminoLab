# AR Ruler & Floor Plan Maker: Go / No-Go & Investment Decision

> **Context:** Pre-build market research for an Android ARCore distance, room dimension, and floor plan app. No code or UI has been built yet.

## 1. Go / No-Go Decision
**Verdict: Conditional GO (Pro Floor-Plan / Laser-Ready Niche) — NO-GO as a generic ad-heavy "AR Tape Measure" clone.**

- **Why NO-GO for a Generic AR Ruler Clone:** Casual ARCore ruler apps suffer a `3.8–4.2★` rating ceiling because **most Android phones lack LiDAR/ToF sensors** (unlike iPhone Pro models). ARCore plane detection drifts on plain white walls, solid-color carpets, shiny tiles, and low-light rooms—users blame the app with 1-star *"completely inaccurate"* reviews, compounded by review backlash against aggressive ads/paywalls (*AR Ruler App* complaints).
- **Why Conditional GO for a Serious Floor Plan + Renovation Estimator:** *magicplan* (`10M+` downloads, `4.3★`, `120K+` reviews) proves high commercial demand when AR capture is paired with **manual dimension snapping/editing**, **Bluetooth laser meter pairing (Bosch/Leica/Hilti)**, **2D CAD/PDF export**, and **material/renovation estimation**.

## 2. Pros & Cons
- **Pros:** High perceived "wow" factor for ASO/video ads; strong Tier-1 B2B willingness to pay among contractors, realtors, insurance adjusters, and interior remodelers; `$0` cloud cost if PDF/DXF generation runs locally.
- **Cons:** **Android hardware fragmentation** (lack of LiDAR/ToF, varying ARCore calibration quality across budget Android phones); steep 3D/ARCore + interactive 2D floor-plan canvas engineering effort; high refund/1-star risk if users expect millimeter laser accuracy from a `$200` phone camera.

## 3. Ground Reality (Willingness to Pay & Country Demand)
- **Top Demand Countries:**
  - **Tier-1:** USA, UK, Germany, France, Australia, Canada (contractors, realtors, restoration/insurance adjusters, DIY home renovation). High willingness to pay `$9.99–$29.99/mo` or per-report fees when exports save hours of manual drafting.
  - **Tier-2 / Tier-3:** India, Brazil, Turkey, Southeast Asia (high curiosity downloads for "measure with camera", but budget phones perform worst with ARCore and users rarely pay for subscriptions).
- **Tier-3 Reality:** High uninstall rate after 1–2 test measurements due to budget camera/ARCore limitations and zero tolerance for paywalls on basic tape-measure usage.

## 4. Investment Decision
Only invest if positioned as a **Floor Plan Maker & Room Dimension Sketcher** where AR camera scanning is **assisted by manual tap-to-correct lengths, snap-to-90° walls, room area/paint/tile calculators, and optional Bluetooth laser meter input**—never market pure phone-camera AR as contractor-grade millimeter accuracy without honesty calibration disclaimers.
