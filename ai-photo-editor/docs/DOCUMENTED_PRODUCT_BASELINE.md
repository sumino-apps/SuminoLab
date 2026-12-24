# Documented Product Baseline (Pre-Build Concept)

No codebase, manifest, or UI exists yet. This baseline captures the proposed scope and technical architecture required if built.

## Proposed Capabilities vs. Execution Reality

| Feature | Execution Path | Cost & Feasibility |
| --- | --- | --- |
| **Background Removal & Replacement** | On-device ML Kit Subject/Selfie Segmentation + local canvas backdrops | **`$0` API cost**, fast, Play-safe offline |
| **Hair Style / Color Transformation** | Cloud Image-Editing / Diffusion API (e.g., *Fal.ai*, *Replicate*, *Gemini*) | **`$0.015–$0.05/img`**, requires identity-preserving prompt/masking |
| **Outfit / Wardrobe Swap** | Cloud Virtual Try-On / Diffusion Edit API | **`$0.03–$0.08/img`**, prone to hand/body artifacts without specialized try-on models |
| **Portrait Transformation / Headshots** | Cloud Multimodal / LoRA / Face-preserving pipeline | **`$0.03–$0.11/img`**, high risk of uncanny valley if identity drifts |

## Mandatory Pre-Build Architecture Requirements

1. **Backend Proxy & Abuse Guard:** Never embed Replicate/Fal/Gemini API keys inside the Android APK; route through a backend verifying Play Billing tokens/device integrity (Play Integrity API).
2. **In-App Moderation & Reporting UI:** Google Play mandates a direct **Report/Flag button** on every AI output screen + server-side safety filtering.
3. **Android Photo Picker:** Use `PickVisualMedia` (avoid `READ_MEDIA_IMAGES` policy rejections).
