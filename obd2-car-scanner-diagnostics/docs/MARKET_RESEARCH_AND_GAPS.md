# Market Research, Feature Gaps & Ground Reality: OBD2 Car Scanner & Diagnostics

## 1. Who Uses Mobile OBD2 Apps & Why They Pay
1. **Anxious Check-Engine Owners:** Want to know immediately if a warning light is a loose gas cap (`P0455`) or an urgent misfire (`P0300`), plus reset trivial codes without paying a dealer `$100+` diagnostic fee.
2. **Used-Car Buyers (Huge Underserved Angle):** Need a 1-tap **"Used Car Pre-Inspection Check"** showing Readiness Monitors and *"Distance/Time since DTCs cleared"* to detect sellers who cleared warning lights right before a test drive.
3. **Car Enthusiasts & Hybrid/EV Owners:** Track coolant temp, battery SoH/cell deltas, turbo boost, transmission fluid temp, and custom dashboard gauges.

## 2. Competitor Gaps & Review Pain Points
- ***Torque Pro* Look & Feel:** Iconic feature depth (`0–60`, custom PIDs, plugins), but **dated 2010s UI**, clunky gauge configuration, and infrequent updates leave a clear opening for a modern Compose UI.
- **Clone Adapter Chaos:** Both *Car Scanner* and *Torque* face constant support noise from counterfeit ELM327 v2.1 adapters that omit required CAN commands. *Car Scanner* mitigates this partially; a visual **Adapter Health Diagnostic Report** builds massive trust.
- **Jargon Overload for Everyday Drivers:** Beginners don't understand raw hex PIDs or acronyms like `STFT`, `LTFT`, or `MAF`. Translating live numbers into **Normal / Watch / Warning ranges** wins mainstream DIYers.

## 3. Ground Reality Check
- Unlike pure software utilities, adoption is gated by **owning a `$10–$40` OBD2 adapter**. However, users who own an adapter have **near-100% activation intent** and far higher conversion to `$5–$12` Pro than casual utility downloaders.
- **No-Ads Dashboard Rule:** Never show intrusive ads while a user is sitting in a hot engine bay or driving—use a clean free core + Pro unlock.
