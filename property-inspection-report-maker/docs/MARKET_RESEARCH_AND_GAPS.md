# Market Research, Feature Gaps & Ground Reality: Property Inspection & Report Maker

## 1. Who Desperately Needs This & Why They Pay
1. **Small Landlords & Letting Agents (1–50 Units):** Need indisputable, timestamped photo evidence at Move-In and Move-Out so deposit deductions hold up cleanly without paying `$50–$70/mo` for enterprise PMS software.
2. **Airbnb / Short-Term Rental Hosts & Turnkey Cleaners:** Need rapid pre-guest / post-guest photo checklists proving room readiness and documenting guest damage for platform claims (AirCover).
3. **New-Build Snagging & Maintenance Inspectors:** Walk empty apartments/houses without Wi-Fi marking defects, circling cracks/leaks on photos, and emailing a structured snag-list PDF immediately.

## 2. Competitor Gaps (*HappyCo*, *zInspector*, *InspectCheck*)
- **Overkill Enterprise Lock-In (*HappyCo*):** Geared toward massive multi-family operators integrated with Yardi/RealPage—inaccessible for solo landlords and small agencies.
- **Steep Per-Seat SaaS Pricing (*InspectCheck* `$49.99–$69.99+/mo`, *zInspector* `~$22/user/mo`):** Overpriced for someone doing 2–10 inspections per month.
- **Missing "Clone Previous Inspection for Side-by-Side Compare":** Most generic checklist/form apps cannot pull Room #2 ("Kitchen Sink") from the prior Move-In report and place its photo **directly beside** the subsequent Move-Out photo inside the same PDF row! That single feature sells Pro upgrades effortlessly.

## 3. Ground Reality Check
- **Do not chase vanity download millions:** 5,000 active paying landlords/inspectors at `$15/mo` (`$75,000 MRR`) beats 500,000 free Tier-3 ad users.
- **Memory-Safe Multi-Photo PDF Engine Is the Core Technical Moat:** Inspections regularly contain 40–120 high-res photos; rock-solid downsampling (`BitmapFactory.Options.inSampleSize` / target 1200px JPEG streaming) ensures fast export on mid-range phones without crashes.
