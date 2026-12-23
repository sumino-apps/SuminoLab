# InkPad-Notes: Go / No-Go & Investment Decision

> **Context:** `com.sumino.notes.notebook.handwriting.pdf` (`D:\InkPad-Notes`, working title **InkPad**) is a native, local-first Android handwriting notebook and PDF markup app built with Jetpack Compose (Material 3) and Jetpack Ink (`androidx.ink`, `minSdk = 26`, `targetSdk = 37`). V1 targets **non-Samsung Android tablets** (Lenovo, Pixel Tablet, OnePlus Pad, Xiaomi) plus phones in US/Tier-1 markets, with zero accounts, zero cloud sync, zero ads, and zero notebook caps.

---

## 1. Go / No-Go Decision

**Verdict: Strong Conditional GO (Clear Market Gap on Non-Samsung Android Tablets) — Validate ink latency on 2–3 non-Samsung tablets first; do NOT spend on paid marketing until V1 retention and tablet performance pass.**

- **Why GO:** There is a genuine, underserved gap for a **native, no-cap, Material 3 handwriting + PDF annotation app** on non-Samsung Android tablets. *Samsung Notes* is locked to Galaxy devices, *Goodnotes* for Android draws heavy lag/web-wrapper complaints (`~3.7★`), *Notability* (launched Android Aug 2026) caps free users at 5 notes behind `$11.99–$79.99/yr` subscriptions, and *Squid* (`10M+`) has a dated UI and paywalls PDF import.
- **Why Conditional:** V1 ships 100% free with zero ads/paywalls (`$0` direct revenue initially), and stylus/ink latency + palm rejection on fragmented non-Samsung Android tablets (USI, MPP, budget tabs) is a hard engineering bar.

---

## 2. Pros & Cons

### Pros
- **Real, verified market gap:** Non-Samsung tablet users (students, teachers, professionals) lack a modern, native, uncapped handwriting + PDF markup app.
- **Zero upstream/cloud data-loss risk:** Competitors' #1 1-star theme after lag is broken cloud sync overwriting notebooks (*Squid* Dropbox, *Noteshelf*, *Goodnotes*). V1 avoids cloud sync entirely and uses atomic local writes + `.inkpad` SAF backup.
- **Zero runtime permissions & clean Play Policy posture:** Uses SAF (`ACTION_OPEN_DOCUMENT`/`CREATE_DOCUMENT`/`OPEN_DOCUMENT_TREE`) and Android Photo Picker (`PickVisualMedia`), requiring zero dangerous permissions in V1.
- **Adaptive Android 16/17 readiness:** Built around `WindowSizeClass` (`Compact`, `Medium`, `Expanded`) so split-screen and multi-window resizing work from day one.

### Cons
- **Hardware & stylus fragmentation:** Stylus pressure, tilt, side-button, and palm rejection vary wildly across Lenovo/Pixel/OnePlus/Xiaomi tablets; ink lag on non-Samsung devices will cause immediate uninstalls if not spiked early.
- **Working title collision:** Working name *"InkPad"* must be replaced before Play Store submission because *Inkpad Notepad* already exists on Google Play.
- **Zero V1 revenue & API <30 PDF limits:** V1 has no billing/ads, and native `PdfRenderer` below API 30 lacks password/outline/link support without a 16KB-aligned PDFium fallback.

---

## 3. Competitor Research Summary

| Competitor | Observed Scale / Rating | Model | Key Weaknesses / Opportunity |
| --- | --- | --- | --- |
| **Samsung Notes** | `4.8★` | Free, no IAP | Galaxy-exclusive (cannot run on Pixel/Lenovo/OnePlus/Xiaomi tablets) |
| **Goodnotes** | `~3.7★` | Free 3 notebooks + `~$9.99/yr` | Web-wrapper (PWA), S Pen/stylus lag, micro-stutter, weak offline, palm-rejection glitches |
| **Notability** (Android Aug 2026) | `4.2–4.5★` | Free 5 notes, `$11.99–$79.99/yr` | Android 12L+ only, "demo" 5-note cap, manual sync refresh, poor phone UX |
| **Squid** | `10M+`, `~4.1★` | Free core + `~$9.99/yr` | Dated UI, paywalled PDF import, Dropbox sync overwrites, slow large-PDF redraw |
| **Kilonotes / Noteshelf 3** | `10M+` (`4.2–4.4★`) | Freemium / VIP / `$9.99–$12.99` | Paywall creep ("VIP disappeared"), cramped phone UI, cross-device sync complaints |
| **Nebo (MyScript)** | `~4.7★` | One-time IAP | Flat notebook list, few templates, basic PDF support |

---

## 4. Investment Decision (Should You Put Time & Money Into It?)

**Short Answer: Invest engineering time in the M1 ink-latency spike on real non-Samsung tablets first; put ZERO paid-marketing money in during V1.**

1. **Run the hardware ink spike first:** Test `androidx.ink` (`1.0.0`) + `input-motionprediction` + `graphics-core` on 2–3 non-Samsung tablets and 1 phone before building out the full editor.
2. **Clear brand & PDF API decisions:** Choose a unique Play Store app name (replacing "InkPad") and finalize API 26–29 PDF handling (`D6` vs 16KB-aligned PDFium).
3. **Measure V1 retention before V2/Billing:** Ship V1 free/uncapped, measure D7/D30 retention and organic tablet adoption, then evaluate V2 (Study Cards, `ROLE_NOTES`, Glance widgets, optional fair Pro tier).
