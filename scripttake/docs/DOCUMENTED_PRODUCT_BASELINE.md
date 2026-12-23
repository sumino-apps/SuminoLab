# Documented Product Baseline

This baseline reconciles Markdown documents from `D:\ScriptTake` (`README.md`, `docs/PROJECT_SCOPE_AND_MEMORY.md`, `docs/MARKET_GAP_AND_UI_RESEARCH.md`, `docs/audit/PRODUCTION_AND_MARKET_UPGRADE_AUDIT.md`, `ScriptTake – Video Teleprompter-project/docs/pro/pro.md`, `store-listing/store-listing.md`). Application source code was **not** directly inspected in this workspace.

## Documented Capabilities (`README.md` through `18 Dec 2026`)

| Subsystem | Documentary evidence | Research treatment |
| --- | --- | --- |
| **CameraX Teleprompter & Controls** | `README.md` (`08–10 Dec`, `18 Dec 2026`) | `TakeRecorder` (`1.6.0`), pause/resume sync (`RecordingPhase.PAUSED`), 720p–4K, 30/60fps, 9:16/16:9/1:1 + alternate aspect-ratio export, tap-to-focus, AE/AF lock, EV, Torch, Low Light Boost, stabilization |
| **Audio & Hardware Protection** | `README.md` (`08 Dec 2026`) | Live `AudioLevelMeter` (phone/wired/BT mic), thermal/battery/storage alerts, volume/Bluetooth clicker & keyboard shortcuts (`HardwareKeys`) |
| **Script Editor, Importers & FTS4** | `README.md` (`02 Dec`, `18 Dec 2026`) | Room FTS4 search, inline cues (`[pause]`, `[breath]`, `## sections`, notes), TXT/MD/DOCX/RTF/PDF import, script version history & backup, on-device script assistance |
| **Prompter UX & Accessibility** | `PROJECT_SCOPE_AND_MEMORY.md`, `store-listing.md` | `withFrameNanos` scroll (`Speed 1–10`, `60–260 WPM`, `Finish in`), free `Lexend` & `OpenDyslexic`, H/V mirror, Practice mode |
| **Takes, Trimmer & Post-Processing** | `README.md` (`05 Dec`, `08 Dec`, `18 Dec`) | `TakesScreen` (`Movies/ScriptTake`), Media3 `Transformer` filmstrip trim, PCM RMS auto-silence trim, captions, audio boost, `Best take`, line-level retake |
| **Compliance & Monetization State** | `pro.md` (`2026-12-09`), `README.md` (`10 Dec 2026`) | Owner decided V1 ships **100% free** (`pro.md`), while `README.md` (`10 Dec`) notes Firebase, Next-Gen AdMob (`1.7.0`), and `billing-ktx:9.2.1` were wired in build config |

## Documented Audit Gaps & Pending Items (`PRODUCTION_AND_MARKET_UPGRADE_AUDIT.md`)

- **P0 Play Policy Blockers to Verify Fixed:** Remove `READ_MEDIA_VIDEO` / `READ_MEDIA_VISUAL_USER_SELECTED` (route via System Photo Picker only), remove unused `POST_NOTIFICATIONS`, fix empty `backup_rules.xml` / `data_extraction_rules.xml`, and reconcile `billing-ktx` / `google-services.json` vs. Data Safety.
- **P1 Engineering Items to Verify Fixed:** `PrompterWindow` vertical-mirror guide alignment (`SCR-16`), `CompositingStrategy.Offscreen` full-text GPU crash risk on 10k+ word scripts (`SCR-48`), functional `[pause]` cue dwell, and API 24–28 MediaStore trim path.
- **Market Feature Gaps:** **On-device Voice-Follow Scroll** and **Multi-language Localization** (currently English-only).
