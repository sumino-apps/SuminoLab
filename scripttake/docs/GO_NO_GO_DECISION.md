# ScriptTake: Video Teleprompter — Go / No-Go & Investment Decision

> **Context:** `com.sumino.scripttake.video.camera.teleprompter` (`D:\ScriptTake`) is a camera-first Android video teleprompter built with Jetpack Compose (Material 3), Room (FTS4), CameraX `1.6.0`, and Media3 `1.6.1`. Documented capabilities include zero watermarks, no forced account, free dyslexia-friendly fonts (`Lexend`, `OpenDyslexic`), DOCX/RTF/TXT/MD/PDF import, pause/resume video+prompter sync, line-level retake, live mic VU meter (phone/wired/BT), PCM RMS auto-silence trim, captions, audio boost, and alternate aspect-ratio exports.

---

## 1. Go / No-Go Decision

**Verdict: Conditional GO (Creator Utility Product) — Clear the P0 Play Policy blockers (`READ_MEDIA_VIDEO`, `POST_NOTIFICATIONS`, `backup_rules.xml`, billing/Firebase alignment) and P1 mirror/OOM bugs first; do NOT spend on paid UA until Voice-Follow Scroll + Localization + 90-day metrics are validated.**

- **Why GO:** Zero third-party social-media platform dependency; strong differentiation built directly against top 1-star competitor complaints (no watermarks ever, no forced account, free `Lexend`/`OpenDyslexic`, line-level retake, silence trimming, live BT/USB/phone mic VU meter, and no 60-second/750-char free cap).
- **Why Conditional:** Two big realities: (1) Free native tools (*CapCut*, Instagram *Edits*/Reels camera) have made basic scrolling teleprompters a free commodity, so long-term paid conversion relies on **Voice-Follow Scroll**, **Auto Captions/SRT**, and **Localization**; and (2) `PRODUCTION_AND_MARKET_UPGRADE_AUDIT.md` (`2026-12-09`) flagged critical **P0 Play Policy blockers** (`READ_MEDIA_VIDEO`, unused `POST_NOTIFICATIONS`, empty `backup_rules.xml`, billing/ad/Firebase alignment) that must be verified resolved before scaling.

---

## 2. Pros & Cons

### Pros
- **Solves top creator complaints:** Zero watermarks, zero mandatory login, free dyslexia fonts, and a transparent pause/resume sync between CameraX video and prompter scroll (`README.md` `10 Dec 2026`).
- **Strong built-in audio/edit edge:** Live `AudioLevelMeter` (phone/wired/BT mic check before recording 10-minute takes), PCM RMS auto-silence trimming, captions, audio boost, thermal/storage notices, and isolated `:crash` process recovery.
- **Play-compliant Pro blueprint ready for V2 (`pro.md`):** `$29.99/yr` (7-day trial, Save 64%), `$6.99/mo`, `$59.99` Lifetime—with California AB 2863 & Google Play subscription compliance built in—while **V1 ships 100% free** per owner decision (`2026-12-09`).

### Cons
- **Commodity pressure from free social tools:** CapCut and Instagram Reels/Edits include basic prompters for free.
- **Missing #1 praised category feature & localization:** Voice-follow scroll (91% positive sentiment in competitor reviews) is not yet built, and UI localization beyond English is still pending.
- **Audit-flagged P0/P1 items to confirm:** Must verify `READ_MEDIA_VIDEO` removal (use System Photo Picker only), unused `POST_NOTIFICATIONS` removal, `backup_rules.xml` exclusion, `PrompterWindow` vertical mirror guide alignment (`SCR-16`), and `CompositingStrategy.Offscreen` OOM fix on 10k–50k word scripts (`SCR-48`).

---

## 3. Competitor Research Summary

| Competitor | Observed Scale / Price | Strengths | Common 1★–3★ Complaints / Gaps |
| --- | --- | --- | --- |
| **BIGVU / Teleprompter.com / Soyla** | `100K`–`1M+`; `$14.99–$19.99/mo` or `$89.99/yr` | Voice-follow scroll, auto captions, cloud sync | Aggressive paywalls (60–75s / 750-char caps), 720p limits, watermarks, subscription fatigue |
| **PromptSmart+** | Niche leader | Speech-recognition VoiceTrack scrolling | Voice-tracking freezes/jumps in echoey rooms or with Bluetooth mics |
| **Elegant / Nano Teleprompter** | Popular lightweight | Fast floating overlay over stock camera | Floating overlay carries Android FGS/Play policy friction; lacks integrated take/trimmer workflow |
| **CapCut / Instagram Edits** | Mass-market free | Free basic built-in prompter | Lacks dedicated cues (`[pause]`, `[breath]`), line-level retake, FTS4 script library, and hardware clicker support |

---

## 4. Investment Decision (Should You Put Time & Money Into It?)

**Short Answer: Fix P0 Play blockers and P1 mirror/OOM bugs first, launch cleanly, and put ZERO paid-marketing money in until 90-day retention and Voice-Follow Scroll validation.**

1. **Pre-Release Verification (`PRODUCTION_AND_MARKET_UPGRADE_AUDIT.md`):** Confirm `READ_MEDIA_VIDEO` & unused `POST_NOTIFICATIONS` are stripped, `backup_rules.xml` excludes device-specific prefs/broken take URIs, `CompositingStrategy.Offscreen` won't crash on 10k+ word scripts, and Manifest/Data Safety matches active Firebase/AdMob/Billing config (`README.md` `10 Dec 2026`).
2. **Pull 90-Day Baseline:** Track DAU/MAU, D1/D7/D30 retention, takes-per-user, crash-free/ANR rate, and top countries.
3. **High-ROI V2 Additions:** Build **on-device offline Voice-Follow Scroll**, **8–10 language localization (incl. Hindi)**, and re-enable the `pro.md` Lifetime/Yearly/Monthly paywall once retention justifies it.
