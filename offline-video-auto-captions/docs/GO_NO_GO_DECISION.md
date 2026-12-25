# Offline Video Auto-Captions & SRT Studio: Go / No-Go & Investment Decision

> **Context:** Pre-build concept for a 100% on-device video auto-captioning, word-level subtitle timing, and MP4/SRT export app (`whisper.cpp` + Media3 Transformer). No code or UI has been built yet.

## 1. Go / No-Go Decision
**Verdict: Conditional GO — High Creator Demand Driven by Anti-*Blink* Export-Paywall Backlash, Conditional on Local Whisper Speed, Thermal Safety & 16KB Native Compliance.**

- **Why GO:**
  1. **Direct Fix for *Blink*'s Most Hated Trap:** *Blink: Captions & Teleprompter* (`1M+` downloads, `4.3★`, `100K+` reviews) generates captions free, lets creators spend 20 minutes styling their reel, and **then blocks exporting/saving behind a recurring subscription** + **forces Google account sign-in** + burns AI credits on noisy audio!
  2. **`$0` Cloud GPU Cost:** Running quantized `whisper.cpp` (`2–5 MB` `.so`, `Tiny`/`Base` models `~40–145 MB`) locally extracts timestamps & captions directly on the user's phone—meaning **zero cloud transcription bills** and unlimited offline editing on commutes/shoots.
  3. **Transparent Free Standard Export Builds Viral 5★ Trust:** Letting creators export `.srt` and standard 1080p MP4 captions free (clearly labeling animated kinetic pop styles & 4K as Pro upfront!) earns instant goodwill vs. bait-and-switch apps.
- **Why Conditional:**
  1. **Free Competition from *CapCut*:** *CapCut* also offers auto-captions (often gating/moving templates to Pro over time, though regional availability & cloud privacy concerns push creators toward standalone tools).
  2. **Heavy Native + Video Pipeline:** Combines `whisper.cpp` (NDK r26b/r27+ 16KB page alignment + `150–300 MB` RAM) with `Media3 Transformer` hardware re-encoding + custom `Canvas`/`Overlay` word-by-word text animation—needs solid mid-range device QA.

## 2. Pros & Cons
- **Pros:** `$0` cloud transcription cost; solves *Blink*'s #1 complaint (surprise export paywall + forced login); huge Reels/Shorts/TikTok creator demand; works 100% offline.
- **Cons:** *CapCut* sets high template expectations for kinetic pop captions; local Whisper + video transcode takes longer and warms budget chips on >5-minute videos; must verify 16KB `.so` alignment and word-level DTW/timestamp alignment accuracy.

## 3. Ground Reality (Willingness to Pay & Country Demand)
- **Top Demand Countries:**
  - **Tier-1:** USA, UK, Canada, Australia, Germany (high creator/business Reels output, zero tolerance for *CapCut* privacy/bans or surprise *Blink* subscriptions; willingly pay `$14.99–$24.99` Lifetime or `$4.99/mo`).
  - **Tier-2 / Tier-3:** India, Brazil, Indonesia, Mexico (massive Reels/Shorts creator volume; strong need for Hinglish/English/Portuguese `.srt` & bold yellow/white captions).
- **Tier-3 Reality:** Indian creators uninstall immediately if hit by a *Blink*-style surprise export wall; offering free standard captions + affordable **One-Time Pro (`₹299–₹499`)** for kinetic styles & 4K export converts cleanly.

## 4. Investment Decision
**Conditional GO.** Validate a 2-week prototype combining **1) Audio extraction via Media3 -> `whisper.cpp` token/word timestamps** and **2) Media3 Transformer GL/Canvas kinetic caption overlay burn-in** on a 60-second 1080p clip before investing in full template design.
