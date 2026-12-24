# Dependency, Future Scope and Roadmap

Pre-build feasibility and policy gate analysis.

## Platform, Cost & Policy Dependencies

| Layer | Dependency / Risk | Impact | Mitigation |
| --- | --- | --- | --- |
| **Google Play AI-Generated Content Policy** [S2] | Mandatory **in-app Report/Flag button** on generated images; developer liable for NCII/deepfakes; strict biometric/selfie disclosures | **Immediate Play Store rejection or account ban** | Build in-app reporting endpoint + pre/post NSFW/NCII moderation + explicit selfie upload consent & Data Safety |
| **Cloud GPU API Costs & Latency** [S3] | *Fal.ai*, *Replicate*, *Gemini*, *Imagen* charges (`$0.015–$0.113/img`), rate limits, queue timeouts | Cash burn on free users or failed jobs | Proxy all calls behind server auth + Play Integrity + pre-paid credit ledger |
| **Android Photo Picker & Permissions** [S2] | `READ_MEDIA_IMAGES` rejected for photo editors | Store rejection | Use `PickVisualMedia` exclusively |

## Pre-Build Validation Gates (Before Writing UI)

1. **Test Model Quality First (In Playground/API):** Run 20 real selfies through *Fal.ai* / *Gemini* / *Replicate* hair & outfit endpoints—check if facial identity stays intact without uncanny artifacts.
2. **Pick One Wedge:** Decide between **AI E-Commerce/Background Studio** vs **AI Portrait/Headshot Pack** (avoid competing head-on with *YouCam*'s 800M+ beauty suite).
3. **Budget Backend + Moderation:** Confirm server, Play Integrity, and in-app content-report pipeline budget before committing to build.
