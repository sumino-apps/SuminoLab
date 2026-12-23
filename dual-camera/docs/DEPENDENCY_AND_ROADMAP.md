# Dependency, Future Scope and Roadmap

Strategic assessment based on `D:\Dual-Camera` Markdown docs; application source code was not directly inspected.

## Platform, Hardware & Policy Dependencies

| Layer | Dependency and possible failure | Business impact | Response |
| --- | --- | --- | --- |
| **Concurrent Camera HAL (`API 30+`)** | Budget/mid-range OEMs lack `concurrentCameraIds` or throw `RuntimeException` on probe | Silent crashes or user disappointment | `ConcurrentCameraProbe` catches HAL exceptions and demotes cleanly to 2-step sequential; store copy explains both modes |
| **Codec & OpenGL Threads** | `MediaCodec` over-reporting concurrent encoder instances (`>= 3`), 48MP+ `OOM`, EGL surface races | `CrashActivity` on specific OEMs | All P0/P1/P2 crash audit fixes applied (`RUNTIME_CRASH_AUDIT.md`) + `PowerManager` thermal monitor |
| **Play Store Policy & Listing** | `CAMERA`, `RECORD_AUDIO`, optional `POST_NOTIFICATIONS`, Data Safety (consent-gated Firebase), R8 + 16KB native alignment | Store warning or release crash | Verify `proguard-android-optimize.txt` R8 release build + 16KB `.so` alignment; keep Ads/Billing disabled in Data Safety while deferred |

## 30 / 60 / 90-Day Validation Plan

- **Pre-Launch:** Run real-device verification of the R8 release build across concurrent + sequential devices.
- **Days 1–30:** Ship 100% free; pull Play Console crash-free rate, concurrent vs. sequential split, and D1/D7 retention.
- **Days 31–60:** Track which mode (`DUAL`, `REACTION`, `DUAL_FORMAT`, `Teleprompter`) drives highest D30 return rate.
- **Days 61–90:** Decide on Wave 2 (`W1–W5` features like AI Selfie Cutout) and whether to enable optional Pro monetization.
