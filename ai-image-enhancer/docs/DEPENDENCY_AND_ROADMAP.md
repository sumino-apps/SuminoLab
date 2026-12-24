# Dependency, Future Scope and Roadmap

Pre-build feasibility and policy gate analysis.

## Platform, Cost & Policy Dependencies

| Layer | Dependency / Risk | Impact | Mitigation |
| --- | --- | --- | --- |
| **On-Device `.tflite` / NCNN Engine** | Tiled bitmap stitching OOMs, slow CPU fallback, APK bloat (`15–40 MB`), **16KB native `.so` alignment** | Crashes on budget phones or Play Store rejection (mandatory Play Store deadline) | Run 1-week LiteRT/NCNN tile spike on 3GB RAM device + APK Analyzer 16KB check |
| **Cloud GPU API (`Replicate` / `Fal.ai`)** | `$0.005–$0.01/img` cost, cold-start latency, reinstall credit farming | Cash burn on free users | Enforce Play Integrity API + server-side credit ledger |
| **Google Play AI Policy** [S2] | Generative face restoration requires **in-app Report/Flag button**, Data Safety photo-upload disclosure, and NCII/safety guards | Store rejection | Include report button on every cloud-restored result + clear Data Safety |
| **Photo Picker (`PickVisualMedia`)** | `READ_MEDIA_IMAGES` rejected for utility editors | Store rejection | Use System Photo Picker exclusively |

## Pre-Build Validation Gates (Before Full UI)

1. **1-Week Technical Spike:** Benchmark an on-device LiteRT/NCNN upscaler (`2×/4×`) + tile stitcher on a budget phone and verify 16KB `.so` alignment.
2. **Visual Eye-Test Benchmark:** Compare on-device output vs. `$0.005–$0.01` cloud *Real-ESRGAN*/*CodeFormer* on 20 blurry/vintage photos.
3. **Commit Only If:** On-device quality is good enough to satisfy free users at `$0` API cost, AND credit-pack math guarantees positive margin on cloud restores.
