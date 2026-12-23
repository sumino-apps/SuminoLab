# Revenue Model and Unit Economics

Actual live revenue, conversion, and retention for `com.sumino.scripttake.video.camera.teleprompter` have not been supplied.

## Current V1 Posture vs. V2 Monetization Blueprint (`pro.md`)

- **V1 Owner Decision (`2026-12-09`):** V1 ships **100% free** with zero watermarks, zero script caps, and zero paywalls while validating core quality and retention. *(Note: `README.md` `10 Dec 2026` records `billing-ktx:9.2.1` and `ads-mobile-sdk:1.7.0` wired in Gradle/manifest—verify inactive/gated posture before release so Play Console declarations match.)*
- **V2 Planned Pricing (`pro.md`, US / Tier-1 base, AB 2863 & Play 2026 compliant):**
  - **Yearly:** `$29.99 / year` (7-day free trial, default selected, computed "Save 64%" badge)
  - **Monthly:** `$6.99 / month`
  - **Lifetime:** `$59.99` one-time (`2×` yearly, addressing subscription fatigue)
- **Strict Rules:** **Never a watermark** (free or Pro), **never paywall accessibility** (`Lexend`/`OpenDyslexic`, mirror, contrast stay free), **no ads during recording/prompter**, and keep free tier usable end-to-end (3 scripts + TXT/MD + 720p/1080p30 + unlimited takes).

## Unit Economics Assessment

| Model | Fit | Main risk | Recommendation |
| --- | --- | --- | --- |
| **V1 Free + Zero Watermark** | Best for 4.6★+ launch reviews and word-of-mouth against BIGVU/Teleprompter.com | Zero direct V1 revenue | Keep V1 free until D7/D30 retention and camera stability are proven |
| **V2 Lifetime (`$59.99`) + Yearly (`$29.99`)** | Strong fit for regular creators/educators (sits well below BIGVU `$180/yr` & Teleprompter.com `$90/yr`) | Weak conversion if Voice-Follow Scroll & Captions aren't included yet | Ship **Voice-Follow Scroll** + **Auto Captions/SRT** alongside V2 Pro |

## Data Needed (First 90 Days Post-Launch)

Track (consent-gated): DAU/MAU, D1/D7/D30 retention, scripts created per user, average script length, take completion/trim usage, crash-free/ANR rate, and top countries.
