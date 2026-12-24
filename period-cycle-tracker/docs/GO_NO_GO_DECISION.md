# Period & Cycle Tracker: Go / No-Go & Investment Decision

> **Context:** Pre-build concept for an Android **Period & Cycle Tracker**. No code or UI has been built yet.

---

## 1. Go / No-Go Decision

**Verdict: Conditional GO (Strong Privacy-First Market Wedge) — ONLY if built 100% offline/no-account/zero-ad-trackers with strict Google Play Health Apps Policy compliance.**

- **Why GO:** Huge evergreen global category (*Flo* `100M+`/`570M total`, *Clue* `50M+`), and **both market leaders have massive user trust/paywall friction**: *Flo* settled a 2021 FTC case over sharing health data with Meta/Facebook and frustrates users with constant upsell pop-ups, while *Clue* pushed mandatory account creation (`$9.99/mo` / `$39.99/yr`) that angered privacy-minded users. A clean, **100% local, zero-account, PIN/Biometric-locked, zero-ad-SDK** cycle tracker fills a real gap.
- **Why Conditional:** Falls squarely under Google Play's strict **Health Apps Policy** (mandatory Health Apps Declaration, clear non-medical/non-contraception disclaimers, strict Data Safety accuracy), and keeping ads out means organic ASO + fair optional Pro IAP must carry monetization.

---

## 2. Pros & Cons

### Pros
- **Massive recurring retention:** Users open a period tracker every month for years—yielding far higher LTV/retention than one-off utilities.
- **Zero server cost & privacy moat:** All cycle logs stay encrypted locally (`Room` + `SQLCipher` + local backup), completely avoiding *Flo*'s data-sharing controversy and *Clue*'s forced sign-up backlash.
- **Low engineering complexity:** Calendar, cycle prediction math, symptom/mood tags, reminders, and local encrypted backup require zero cloud GPUs or third-party APIs.

### Cons
- **Dominant incumbents:** *Flo* (`4.7★`, `100M+`) and *Clue* (`4.5★`, `50M+`) spend heavily on marketing and brand trust.
- **Strict Play Health Policy & liability:** Never claim medical diagnosis, contraception ("birth control"), or fertility guarantees; requires Health Apps Declaration and accurate privacy policy.
- **Ad-monetization sensitivity:** Putting third-party ad trackers (which share device IDs/IPs) inside a reproductive-health app triggers severe privacy backlash and user uninstalls.

---

## 3. Competitor Research Summary

| Competitor | Observed Scale & Rating | Model & Pricing | Common 1★–3★ Complaints / Opportunity |
| --- | --- | --- | --- |
| **Flo** | `100M+` Play (`570M+` total), `~4.7★` | Free core + aggressive Flo Premium subscription | Constant paywall pop-ups, lengthy onboarding, historical 2021 FTC health-data-sharing controversy (added Anonymous Mode later) |
| **Clue** | `50M+`, `~4.5★` | Free core + Clue Plus (`~$9.99/mo`, `$39.99/yr`) | Backlash over mandatory account sign-up compromising anonymity; expensive subscription |

---

## 4. Investment Decision (Should You Put Time & Money Into It?)

**Short Answer: Worth building a lean, 100% offline/zero-ad-tracker MVP if you commit to strict Play Health Policy compliance and clean Material 3 craft—spend ZERO on paid UA.**

1. **Make Privacy the Real Architecture (Not Just Marketing):** Omit `INTERNET` (or zero third-party ad/analytics SDKs), zero account login, biometric/PIN app lock, and encrypted local JSON/ZIP backup.
2. **Pass Play Health Apps Policy Cleanly:** Complete Play Console Health Apps Declaration, keep medical/non-contraception disclaimers visible, and set Target Audience `13+` / `18+`.
3. **Fair One-Time / Low Annual Pro:** Keep period logging, calendar, predictions, reminders, and PIN lock **100% free**; sell a clean `$4.99–$9.99` one-time Pro unlock (custom themes, symptom/cycle analytics, PDF doctor-visit summary, stealth icon).
