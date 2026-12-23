# Dependency, Future Scope and Roadmap

Strategic assessment based on `D:\InkPad-Notes` Markdown docs; application source code was not directly inspected.

## Platform & Technical Dependencies

| Layer | Dependency and possible failure | Business impact | Response |
| --- | --- | --- | --- |
| **Jetpack Ink (`androidx.ink:1.0.0`)** | `minSdk = 26` required; front-buffered rendering (`graphics-core`) limited to API 29+; stylus lag/palm glitches on non-Samsung tabs | Poor writing feel = instant uninstall | Run M1 latency spike on 2–3 non-Samsung tablets; buffer strokes synchronously to prevent wet-to-dry flicker |
| **PDF Rendering (`PdfRenderer` / `PreV`)** | API 26–29 lacks password/links/outline; 500+ page PDFs risk OOMs | Import failures or crashes | Lazy tile rendering + LRU cache; decide API 26–29 strategy (`D6` vs 16KB-aligned PDFium) |
| **16KB Page Alignment & R8** | `ink-nativeloader` or native PDF `.so` failing 16KB check; AGP `9.5.3` shrinking breaking reflection | Play Store rejection or release crashes | Verify 16KB alignment and test R8 build early |
| **Large-Screen Resizability (`targetSdk = 37`)** | OS ignores orientation lock & resize opt-out on `sw600dp+` | Lost editor state on split-screen/rotate | Persist page, zoom, scroll, and tool state in `ViewModel`/`SavedStateHandle` |
| **Play Policy & Naming** | Working title *"InkPad"* collides with *Inkpad Notepad*; `READ_MEDIA_IMAGES` restricted | Store rejection or confusion | Rename before release; use Photo Picker + SAF (zero runtime permissions in V1) |

## Phased Roadmap & Validation Gates

- **Phase M1 (Spike):** Validate `androidx.ink` latency, palm rejection, and wet-to-dry rendering on real non-Samsung tablets + 1 phone.
- **V1 Launch (Screens 01–10):** Ship free, uncapped handwriting + PDF markup + atomic `.inkpad` SAF backup under a cleared app name.
- **V2 Updates (Screens 11–13):** Study Cards (SM-2), `ROLE_NOTES` Quick Note (API 34+), Glance widgets, Presentation mode, ML Kit Digital Ink search, Audio-synced strokes, PDF text search.
- **Decision Gate (90 Days Post-Launch):** Evaluate tablet retention and user requests before adding any V2 Pro tier; zero paid UA until organic retention is proven.
