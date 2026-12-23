# Dependency, Future Scope and Roadmap

Strategic assessment; no application source or runtime behavior was inspected.

## Platform & Technical Dependencies

| Layer | Dependency and possible failure | Business impact | Response |
| --- | --- | --- | --- |
| **PDF Rendering & Memory** | Large 200+ page PDFs or multi-file Merge causing OOMs | Crashes on budget Android devices | Audit LRU tile cache, page-by-page streaming in `PdfToolsEngine`, and low-RAM testing |
| **ML Kit OCR & Native Libs** | Bundled OCR/PDF `.so` libraries failing 16KB page-size check or inflating APK size | Play Store rejection or lower install conversion | Verify 16KB alignment and consider Play Feature Delivery / dynamic ML Kit model if APK is large |
| **Scoped Storage / SAF** | Android 11–17 file access & URI permission persistence | "Cannot open/save PDF" bugs | Verify SAF `OpenDocument`/`CreateDocument` and Room URI permissions |
| **Play Store & Policy** | Blank store listing fields, Data Safety, Target API 35–37 | Rejection or poor ASO | Complete `store-listing.md`, audit Data Safety, and verify R8 release build |

## 30 / 60 / 90-Day Validation Plan

- **Days 1–30 (Launch Readiness):** Complete store listing copy/screenshots, verify 16KB alignment + large-PDF stability, and establish 90-day analytics baseline.
- **Days 31–60 (Retention & ASO):** Track which tools bring users back (Viewer vs Merge/Split vs OCR vs TTS) and optimize ASO keywords (*PDF reader*, *merge PDF*, *PDF OCR*, *night mode PDF*).
- **Days 61–90 (Monetization Gate):** Test fair Pro/rewarded unlock packaging only after crash-free rate and D7/D30 retention pass baseline gates.
