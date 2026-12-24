# Market Research, Feature Gaps & Ground Reality: AR Ruler & Floor Plan Maker

## 1. The Android AR Measurement Reality
Unlike Apple's Pro devices equipped with LiDAR scanners, the vast majority of Android handsets rely strictly on **monocular RGB camera + IMU visual-inertial odometry via ARCore** (with only rare flagship exceptions having ToF/Depth sensors).
- **Where ARCore works well:** Well-lit rooms with textured floors (wood grain, patterned tiles, visible baseboards).
- **Where ARCore struggles:** Low light, plain white walls, glossy reflections, single-color carpets, and long distances (`>5m`) where drift compounds quickly.

## 2. Competitor Weakness & Exploitable Gaps
- **Casual *AR Ruler* Apps (`3.8–4.2★`):** Lock basic measurements behind forced weekly subscriptions (`$5–$9/wk`) or intrusive ads, causing immediate distrust when a reading is off by `3–8 cm`.
- **Enterprise *magicplan* (`10M+`, `4.3★`):** Powerful for pros, but suffers from a **steep learning curve** and **high recurring pro subscription pricing**—overkill for small contractors, handymen, landlords, or property photographers who just need clean 2D dimensioned floor plans and room square footage.
- **Unmet Gap:** **Hybrid AR + Manual Editable 2D Floor Plan + Instant Area/Paint/Flooring Calculator**. Let users capture a rough room quickly with ARCore, then tap any wall dimension to type the exact tape/laser measurement so the polygon auto-snaps cleanly into an accurate scaled PDF floor plan!

## 3. Ground Reality Check
- **DIY curiosity users churn quickly:** They measure one table or couch and uninstall.
- **Contractors, Painters, Flooring Installers, Realtors & Interior Designers stay and pay:** They need repeatable room area (`sq ft` / `m²`), wall surface area (subtracting doors/windows), and client-ready PDF floor plans.
