# Documented Product Baseline

This baseline reconciles Markdown documents from `D:\Blur-Camera` (`README.md`, `MEMORY.md`, `MARKET_RESEARCH.md`, `PLAY_STORE_RELEASE.md`). Application source code was **not** directly inspected in this workspace.

## Documented Milestones (`MEMORY.md` §1)

| Milestone | Status | Documented Capabilities |
| --- | --- | --- |
| **M1–M2: Core & Startup** | **Done** | `:app` + `:core:designsystem` (`SuminoLabTheme`), Splash → Onboarding (3) → Privacy → Permissions → Camera; media screens always dark (`ImmersiveTheme`) |
| **M3: Live Masking Camera** | **Done** | CameraX `OverlayEffect` (Preview + Video), front MediaPipe BlazeFace (GPU) + back ML Kit FAST, `FaceTracker` + `MaskTimeline` (800ms whole-frame fallback), 5 effects (Blur, Pixelate, Mosaic, Solid, Emoji via `EmojiPickerView`), "Keep me visible" (`1.5×` largest face), portrait lock with counter-rotating icons, thermal 720p step-down |
| **M4: Photo Editor** | **Done** | Detection passes, tap face to show/hide, Brush, Shape tool, undo/redo, compare, pixel re-encode save without EXIF/GPS |
| **M5: Video Editor** | **Done** | One-pass `SequentialVideoFrames` analysis, per-face tracks, manual area + time range, sound, GPU export (already-masked camera videos open with Area + Sound only) |
| **M6–M8: Gallery, Player, Settings** | **Done** | Room saved records, share-check warning (visible face check), ExoPlayer video player, detection/effect preview, quality, theme, feedback |
| **M9: Crash Recovery** | **Removed** | Dropped `16-12-2026` |
| **M10: Release Readiness** | **Open** | External keystore signing, R8 verification, **16KB `.so` alignment check** (MediaPipe + ML Kit), Privacy Policy rewrite, Data Safety form, 12-tester closed test |

## Documented Feature Gaps vs. Competitors (`MARKET_RESEARCH.md` §4.2)

- **No License-Plate Detection** (offered by *AutoBlur* on iOS).
- **No Batch Multi-Photo/Video Processing** (*Auto Blur Faces* on iOS).
- **No Keyframe Manual Object Tracking** in video editor.
- **Emoji Covers Are Camera-Only** (not yet available in Photo/Video editors).
- **No iOS App / No Open-Source Audit Signals**.
