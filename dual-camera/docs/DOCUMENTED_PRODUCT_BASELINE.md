# Documented Product Baseline

This baseline reconciles Markdown documents from `D:\Dual-Camera` (`README.md`, `PROJECT_SCOPE.md`, `docs/MARKET_RESEARCH_AND_GAPS.md`, `docs/RUNTIME_CRASH_AUDIT.md`, `store-listing/store listing 1 Dec 2026.md`). Application source code was **not** directly inspected in this workspace.

## Documented Capabilities (Milestones 1–3 + Phases A–F Complete)

| Subsystem | Documentary evidence | Research treatment |
| --- | --- | --- |
| **5 Shooting Modes** | `MARKET_RESEARCH_AND_GAPS.md` §2 | `FRONT_ONLY`, `BACK_ONLY` (Night/HDR/Beauty/Bokeh), `DUAL` (Concurrent GL PIP/Split + 2-Step Sequential), `REACTION` (segment picker + echo guard + `-2000..+2000ms` sync), `DUAL_FORMAT` (9:16 + 16:9 via `DualPreviewRenderer`) |
| **OpenGL Video Compositor (Phases A–E)** | `MARKET_RESEARCH_AND_GAPS.md` §5, `README.md` (`18 Dec`) | Custom `DualVideoCompositor` with circle/rounded/rect PIP, borders, live mid-recording swap & drag, 6 live GPU color filters, `PowerManager` thermal monitor, HEVC (`H.265`) w/ AVC fallback, Dual Timelapse (`1×/2×/5×/10×`), Timestamp stamp |
| **Audio & Pro Camera Controls** | `MARKET_RESEARCH_AND_GAPS.md` §5, `README.md` | Live audio meter + USB/Wired/BT SCO/BLE routing (`setCommunicationDevice`), Video Stabilization probe, grid styles, flash/torch, tap-to-focus/EV, pause/resume |
| **Editor, Teleprompter & Tools** | `README.md` (`07 Dec`), `MARKET_RESEARCH_AND_GAPS.md` | Separate sequential front/back track re-edit, Dual photo re-layout, crop/trim/mute, `BrandingRenderer`, Room Teleprompter library, Camera Presets, Before/After ghost overlay |
| **Crash Hardening & Safety** | `RUNTIME_CRASH_AUDIT.md` | All P0/P1/P2 fixes applied: codec thread guards, DataStore `CorruptionException` handler, 48MP+ OOM downsampling, GL `HandlerThread` guards, Android 11–13 `concurrentCameraIds` HAL catch, `proguard-android-optimize.txt`, `:crash` isolation |
| **Monetization & Privacy Scope** | `MARKET_RESEARCH_AND_GAPS.md` §3 & §6 | **100% free** (Ads/Billing deferred); **zero Location/GPS features** per owner decision; consent-gated Firebase |

## Wave 2 Next-Gen Backlog (`W1–W5`, Deferred Until Post-Launch Validation)

- **W1:** Custom PIP shapes (Oval, Hexagon, Heart, Pill), border styling, rotation-vector horizon level (`G11`, `G14`).
- **W2:** AI Selfie Cutout (`mlkit:segmentation-selfie`), live privacy blur mask, custom scene caption (`G10`, `G15`).
- **W3–W5:** Hands-free smile shutter + 2s BTS clip (`G16`), Editor BGM mixer + voice-tracked teleprompter (`G17`), Dual Rear multi-lens pairing + Concurrent separate tracks + Manual ISO/Shutter/WB + 10-bit HLG HDR (`G12–G14`, `G17`).
