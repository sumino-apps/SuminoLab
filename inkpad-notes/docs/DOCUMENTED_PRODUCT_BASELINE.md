# Documented Product Baseline

This baseline reconciles Markdown documents from `D:\InkPad-Notes` (`docs/PROJECT_OVERVIEW.md`, `docs/RESEARCH_AND_TECH_DECISIONS.md`, `docs/PLAY_POLICY_AND_EDGE_CASES.md`, `InkPad — App Design-project/docs/RESEARCH.md`). Application source code was **not** directly inspected in this workspace.

## Documented Architecture & V1 Scope

| Capability | Documentary evidence | Research treatment |
| --- | --- | --- |
| **Native Ink & Stylus Engine** | `PROJECT_OVERVIEW.md`, `RESEARCH_AND_TECH_DECISIONS.md` | `androidx.ink` (`1.0.0`), `InProgressStrokes`, `CanvasStrokeRenderer`, `input-motionprediction`, ballpoint/fountain/pencil/highlighter, stroke/area eraser, lasso, shape auto-correct |
| **PDF Markup & Navigation** | `PROJECT_OVERVIEW.md`, `RESEARCH_AND_TECH_DECISIONS.md` | `PdfRenderer` / `PdfRendererPreV` tile rendering, outline/bookmarks/links, flattened `PdfDocument` export, print |
| **Library, Pages & Organization** | `PROJECT_OVERVIEW.md` | Screens 01–10: Splash, Welcome, Library (All/Recent/Favorites/Folders/Archive/Search/Selection), Folder, Editor, Pages Grid, 30-day Trash, Settings, About |
| **Atomic Storage & Local Backup** | `PROJECT_OVERVIEW.md`, `PLAY_POLICY_AND_EDGE_CASES.md` | Serialized `StrokeInputBatch` bytes via atomic temp-write + rename (`FileStore`), Room `2.8.5` index, manual `.inkpad` ZIP + periodic SAF auto-backup |
| **Adaptive Large-Screen UI** | `PROJECT_OVERVIEW.md` | `:core:designsystem` (`SuminoLabTheme`), `WindowSizeClass` (`Compact`, `Medium`, `Expanded`), `minSdk = 26`, `targetSdk = 37` |
| **Zero-Permission V1 Posture** | `PLAY_POLICY_AND_EDGE_CASES.md` | SAF + Photo Picker (`PickVisualMedia`) + `MediaStore` (API 29+); no `INTERNET`, no `READ_MEDIA_IMAGES`, no ads, no accounts |

## Documented V2 / Future Scope (Not in V1)

- **V2:** Study cards (SM-2 spaced review, Screen 11), Quick Note lock-screen via `ROLE_NOTES` (API 34+, Screen 12), Glance home widgets 2×2 & 4×2 (Screen 13), custom templates, external display presentation + laser, ML Kit Digital Ink search/recognition, audio-synced strokes, PDF text search.
- **Deferred / Out of Scope:** Handwriting-to-math, cloud sync, real-time collaboration, AI summaries, OneNote/Goodnotes file import.

## Open Technical & Release Verification Items

1. **M1 Ink Latency Spike:** Verify ink latency, front-buffered rendering, and palm rejection on 2–3 non-Samsung tablets + 1 phone.
2. **API 26–29 PDF Strategy:** Decide between showing `D6` (`Couldn't import`) for password-protected PDFs below API 30 vs. adding a 16KB-aligned PDFium library.
3. **16KB Native Alignment & R8:** Verify `ink-nativeloader` `.so` alignment and `optimization.enable = true` release build.
4. **App Name Clearance:** Replace working title *"InkPad"* before Play Console submission.
