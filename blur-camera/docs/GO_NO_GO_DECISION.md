# Privacy Camera (Face Blur): Go / No-Go & Investment Decision

> **Context:** `com.sumino.face.blur.camera` (`D:\Blur-Camera`, **Privacy Camera — Face Blur Camera**) is a native Android camera and photo/video editor that detects and masks faces (and optional text/screens) **live while shooting** using CameraX `OverlayEffect`, MediaPipe BlazeFace (GPU, front lens), ML Kit FAST (back lens), and Media3 Transformer. V1 ships 100% free with zero watermarks, zero ads, and zero billing (paywall on hold until after first Play release).

---

## 1. Go / No-Go Decision

**Verdict: Conditional GO (Distinct Android Product Wedge) — NO-GO on paid marketing; clear 16KB native library alignment, ML Kit Data Safety disclosure, and R8/device testing first.**

- **Why GO:** Market research in `D:\Blur-Camera\MARKET_RESEARCH.md` found **no polished Android live-blur camera**—competing Android apps are mostly post-capture editors with watermarks, `540p/720p` caps, or dated UIs (*PutMask* `~500K+`, *ObscuraCam* unmaintained), and neither Samsung Gallery nor Google Photos ships an automatic "blur all faces" camera. Live masking + private cache (never leaking unmasked originals to gallery auto-backup) + EXIF/GPS stripping is a crisp, real-world wedge.
- **Why Conditional:** Niche consumer search frequency (event-driven rather than daily), `0.3–0.5s` live preview lag trade-off, missing license-plate/batch features, and **mandatory Play Console items** (MediaPipe `tasks-vision` + ML Kit **16KB page alignment** before Play Store enforcement, plus declaring ML Kit `datatransport` `INTERNET` usage logs in Data Safety).

---

## 2. Pros & Cons

### Pros
- **Clear Android market gap:** Live in-camera face masking (front MediaPipe + back ML Kit) + photo/video editors + 5 effects (Blur, Pixelate, Mosaic, Solid, Emoji) + "Keep me visible" (`1.5×` largest front face) + source-bitrate up to 4K export without watermarks.
- **Protects against gallery-backup leaks:** Camera captures stay in private app cache until masked; originals are saved only if "Keep original" is enabled, and saved photos re-encode from pixels with EXIF/GPS stripped.
- **Honest safety & Play compliance posture:** Never stores biometric face templates (fully compliant with biometric laws like Illinois BIPA), keeps share-check warnings, and avoids overclaiming "100% automatic".

### Cons
- **Hidden `INTERNET` permission via ML Kit `datatransport`:** App cannot claim "no internet" or "100% private"—must declare ML Kit anonymous diagnostics in Play Data Safety and state *"Photos and videos are processed on your phone and never uploaded"*.
- **16KB page-size & hardware performance risk:** MediaPipe `tasks-vision` + ML Kit `.so` libraries must pass 16KB alignment in APK Analyzer; live video masking disables 4K/60fps and drops to 720p when thermally `SEVERE`.
- **Zero V1 revenue & missing pro extras:** Paywall/Billing is on hold for V1 (`$0` direct revenue), and competitors on iOS offer license-plate detection, batch multi-photo blur, and keyframe manual object tracking.

---

## 3. Competitor Research Summary

| Competitor | Platform / Scale | Strengths | Weaknesses / Gaps |
| --- | --- | --- | --- |
| **PutMask (ClipCensor)** | Android, `~500K+` (unverified) | Auto face detection, photo + video, on-device | Editor only (no live camera blur), free version has watermark & `540p` cap |
| **ObscuraCam** | Android | Free, privacy-focused, pixelate/blackout | Appears unmaintained |
| **TrackBlur / Blur Face** | Android / iOS | Offline AI motion tracking, mosaic | Post-capture editors only |
| **CapCut / Signal** | Cross-platform | Built-in blur tools | CapCut is cloud-heavy/watermarked; Signal only blurs inside Signal chat |
| **iOS Live Blur Apps** (*FaceHider AI*, *NoFace*, *Private BlurCam*, *BlurPOV*) | iOS only | Live camera blur while recording; `$2.99–$6/wk` or `$19.99–$23/yr` | Not on Android; *FaceHider* free tier capped at `720p` |

---

## 4. Investment Decision (Should You Put Time & Money Into It?)

**Short Answer: Do NOT spend on paid UA. Complete M10 release-readiness checks (16KB `.so` alignment, R8 validation, Privacy Policy rewrite, Data Safety form, 12-tester closed test) and measure 90-day organic traction.**

1. **Pre-Release Verification (`PLAY_STORE_RELEASE.md`):** Check release AAB in APK Analyzer for **16KB page alignment** (MediaPipe + ML Kit + CameraX + Media3), validate R8 on real devices, rewrite privacy policy URL to disclose ML Kit diagnostics + no-biometric-templates, and set up external upload keystore.
2. **Pull 90-Day Post-Launch Data:** Track organic ASO installs (*blur face*, *face blur camera*, *privacy camera*), D1/D7/D30 retention, photo vs. video export ratio, and crash-free rate.
3. **Evaluate Future Pro Tier (V2+):** Only after V1 retention is proven, consider gating **advanced extras** (batch processing, license-plate blur, emoji in editors, extra strengths) while keeping core privacy blur unwatermarked.
