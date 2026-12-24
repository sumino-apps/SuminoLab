# Dependency, Future Scope and Roadmap

Strategic assessment based on `D:\Blur-Camera` Markdown docs; application source code was not directly inspected.

## Platform, Privacy & Technical Dependencies (`PLAY_STORE_RELEASE.md`)

| Layer | Dependency and possible failure | Business impact | Response |
| --- | --- | --- | --- |
| **16KB Native Alignment** | MediaPipe `tasks-vision`, ML Kit, CameraX, Media3 `.so` libraries | **Hard stop** under current Play Store enforcement | Inspect release AAB with APK Analyzer for 16KB alignment before launch |
| **ML Kit `datatransport` (`INTERNET`)** | Merges `INTERNET` + `ACCESS_NETWORK_STATE` for anonymous ML Kit diagnostics | Play Data Safety mismatch if claiming "no internet" | Keep `INTERNET` (owner architectural choice); declare Diagnostics in Data Safety & Privacy Policy |
| **Biometric & Legal Claims** | Illinois BIPA / India DPDP / school compliance sensitivity | Legal/policy risk if overclaiming compliance | Store zero face templates; never make legal-compliance promises in store listing |
| **Live Mask Thermal/CPU Load** | GPU BlazeFace + `OverlayEffect` on mid-range phones | Overheating or 0.8s unmasked frame flashes | Thermal `SEVERE` steps down to 720p; 4K/60fps hidden in live-mask video mode |

## Pre-Launch & 90-Day Roadmap

1. **M10 Release Gate:** External upload keystore, R8 release validation on real phone + emulator, 16KB alignment check, Privacy Policy rewrite, Data Safety form, and 12-tester 14-day closed test.
2. **Days 1–90 Post-Launch:** Track organic ASO installs, retention, and photo vs. video usage before scheduling V2 Pro extras (batch, license plates, editor emoji).
