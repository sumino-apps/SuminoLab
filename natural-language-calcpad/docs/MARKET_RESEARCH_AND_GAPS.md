# Market Research, Feature Gaps & Ground Reality: Natural-Language CalcPad

## 1. Real-Life Market Pain Points
1. **Standard Calculators Lose Context Immediately:** Typing `1450 * 0.18 + 300` leaves no labels, cannot fix line 2 without redoing everything, and breaks down for trip splits or shopping comparisons.
2. **Syntax vs. Ambiguity Trade-Off (*CalcNote* vs *LogicNote*):** Formula pads require strict syntax learning, while naive natural-language pads confuse users when descriptive prose numbers (e.g., `"Room 4 rent 1200"`) accidentally enter the sum.
3. **Subscription Creep on Simple Pads:** Users push back strongly when basic text-calculators switch to recurring subscriptions.

## 2. Exploitable Feature Gaps
- **Live Syntax-Tinted Token Highlighting:** Visually distinguishes parsed numbers/operators (`primary` blue), named variables (`tertiary`), and ignored labels (`onSurfaceVariant`) in real time—plus 1-tap "treat number as text" toggle!
- **Mobile-First Quick Math Ribbon:** Sticky thumb bar above keyboard (`+18%`, `20% off`, `split`, `to INR`, `= total`, `days`) eliminates slow keyboard symbol-switching.
- **Built-In Everyday Decision Templates:** Instant sheets for *Trip Split*, *Shopping Discount & GST/Tax*, *Freelance Project Estimate*, *Rent & Utilities*, and *Currency Travel Pad*.
- **Offline-Resilient Cached FX + Date Math:** Pre-bundled FX JSON cache keeps travel conversions working on airplanes, with manual 1-tap public rate refresh when online.

## 3. Ground Reality Check
- Keep the active typing canvas 100% ad-free—users abandon calculator apps immediately if interstitials interrupt mid-calculation.
