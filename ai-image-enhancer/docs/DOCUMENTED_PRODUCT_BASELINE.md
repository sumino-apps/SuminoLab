# Documented Product Baseline (Pre-Build Concept)

No codebase, manifest, or UI exists yet. This baseline defines the recommended **Hybrid Architecture** before committing to build.

## Recommended Feature & Execution Split

| Feature | Recommended Engine | Cost & Risk |
| --- | --- | --- |
| **2× / 4× Photo Upscale & Sharpen** | **On-Device** via LiteRT (`.tflite`) / NCNN tiled super-resolution | **`$0` API cost**; needs tile-stitching to avoid OOM on 3GB RAM devices and 16KB `.so` alignment |
| **Document / Text Sharpening** | **On-Device** contrast/edge/deblur filters + lightweight ML | **`$0` API cost**; huge daily utility for students & office scans |
| **Severe Motion Deblur & Old Photo Restoration (Faces + Scratches)** | **Cloud GPU API** (*Replicate* / *Fal.ai* `Real-ESRGAN` + `CodeFormer`/`GFPGAN`) | **`$0.005–$0.01/img`**; strictly credit/Pro-gated |
| **Interactive Before / After Slider** | Compose split-view pinch-zoom canvas | High conversion driver—users decide based on genuine eye-test |

## Mandatory Pre-Build Architecture Rules

1. **System Photo Picker (`PickVisualMedia`):** Never request `READ_MEDIA_IMAGES` (Play Policy blocker).
2. **Backend Proxy + Play Integrity:** Keep cloud GPU API keys off the APK; validate Play Billing receipts/credits server-side.
3. **In-App AI Output Report Button:** Required by Google Play AI Policy on any generative face-restoration result screen.
