# Niche Sport Multi-Phase Round & Progression Lab: Go / No-Go & Investment Decision

> **Context:** Pre-build concept for an offline programmable round/interval timer + sport progression tracker built for combat sports (BJJ, Boxing, MMA) and climbing/grip athletes (`$0` server cost).

## 1. Go / No-Go Decision
**Verdict: Strong Conditional GO — High-Volume Proven Timer Category (`1M–10M+`) Differentiated via Sport-Specific Multi-Phase Logic & Zero Mid-Workout Ads.**

- **Why GO:**
  1. **Massive Proven App-Store Demand:** Interval timers (*Seconds Pro* `1M+`, *Tabata Timer* `1M–10M+`) and niche sport timers (*Crimpd* `100K+`) show persistent evergreen installs. Most generic HIIT timers fail serious combat-sport or climbing protocols (irregular round/rest ratios, asymmetric sparring blocks, hangboard `7s hang / 3s rest × 6` sets, voice move cues).
  2. **Dead-Zone Gyms Require Pure Offline + Loud AudioDucking:** Martial-arts dojos, climbing caves, and basement gyms have terrible cell service and play loud gym music. An offline Foreground Service timer that cleanly **ducks background Spotify/music (`AudioFocus`)** to speak `"30 seconds left — switch sides"` or `"Sprawl!"` works reliably offline.
  3. **Beats Subscription Friction & Clutter:** *Seconds Pro* (`$4.99–$7.99` one-time) proves athletes happily pay a one-time unlock rather than `$10/mo` SaaS subs just to run custom timers.
- **Why Conditional (Standing Out From Commoditized Timers):**
  1. **ASO Differentiation Is Mandatory:** Generic "HIIT / Tabata Timer" search terms are saturated; ASO and product UX MUST lead with **Combat Rounds + Hangboard/Grip Repeaters + Programmable Voice Cues + Progression Logging** (not just a generic red/green stopwatch!).

## 2. Pros & Cons
- **Pros:** `$0` server cost; clean Play Policy profile (`FOREGROUND_SERVICE_SPECIAL_USE` / media/timer cues + standard audio focus); strong community sharing (coaches share workout QR/JSON packs offline); zero health-sensor privacy risk.
- **Cons:** Saturated generic interval-timer keywords; audio focus/Bluetooth speaker lag variations across OEM phones must be QA'd cleanly.

## 3. Ground Reality (Willingness to Pay & Country Demand)
- **Top Demand Countries:** USA, UK, Canada, Australia, Brazil, Poland, Japan, Germany (massive BJJ/MMA/boxing & indoor bouldering booms paying `$9.99–$14.99` Lifetime); India (boxing/wrestling/calisthenics/fitness gyms paying `₹199–₹299` Lifetime).
- **Tier-3 Reality:** Gym coaches and athletes happily use free core rounds + watch rewarded/simple unlocks or pay `₹199` Lifetime to remove ads and export/share team round routines.

## 4. Investment Decision
**Strong Conditional GO.** Build around **Combat Round Builder + Hangboard/Grip Repeater Engine + Music-Ducking TTS Callouts** so it solves real sport-specific gaps generic Tabata clocks miss.
