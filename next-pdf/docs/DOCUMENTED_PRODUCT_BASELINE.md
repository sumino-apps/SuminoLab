# Documented Product Baseline

This baseline reconciles Markdown documents from `D:\Next PDF` (`README.md`, `CHANGELOG.md`, `docs/project_roadmap.md`, `docs/audio_reader/listen_tts.md`, `docs/converters/universal_converters.md`, `docs/ocr/ocr.md`, `docs/security_and_tools/security_and_tools.md`, `storelisting/store-listing.md`). Application source code was **not** directly inspected in this workspace.

## Documented Capabilities

| Capability | Documentary evidence | Research treatment |
| --- | --- | --- |
| **Native PDF Viewer & Night Mode** | `project_roadmap.md` | Native `PdfRenderer` viewer, Jump-to-Page, Details sheet, hardware `ColorMatrix` Invert Colors Night Reading Mode |
| **PDF Tools Hub (`PdfToolsEngine`)** | `project_roadmap.md` | Merge PDFs (`MergePdfDialog`), Split PDF (page range extraction), Extract Pages as high-res PNGs |
| **Note-to-PDF & Images-to-PDF** | `project_roadmap.md`, `CHANGELOG.md` | `NotePdfRenderer`, scan flow & Review Scan screen, Images-to-PDF engine |
| **On-Device OCR & Converters** | `project_roadmap.md`, `docs/ocr/`, `docs/converters/` | ML Kit On-Device OCR, Universal Converters, TTS Audio Reader (`listen_tts`), Security & Tools |
| **Home, Folders & Settings** | `project_roadmap.md` | Room library, Folder management, search/tabs/chips, Theme selector (System/Light/Dark), Cache cleaner, A4/Letter defaults |
| **Compose Studio Parity** | `project_roadmap.md` | Light/Dark, `@MultiDevicePreview` (Phone, Landscape, Tablet, Foldable), `@FontScalePreviews` |

## Pending / Verification Items

- **Store Listing Incomplete:** `storelisting/store-listing.md` currently has empty Short Description and Full Description fields (`PDF Tools – Reader & Editor` title).
- **Large-PDF & Low-RAM Stress Testing:** Verify `PdfRenderer` tile caching, Merge/Split memory spikes, and OCR latency on 200+ page documents.
- **16KB Page Alignment & Target API:** Verify native `.so` libraries (ML Kit / PDF rendering) for Google Play 16KB page-size and latest Target SDK compliance.
- **Monetization Wiring:** Confirm active AdMob/Billing/Data Safety posture before release.
