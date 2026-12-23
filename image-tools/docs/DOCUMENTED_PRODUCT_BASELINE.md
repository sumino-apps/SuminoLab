# Documented Product Baseline

This baseline reconciles Markdown documents from `D:\Image-Tools` (`README.md`, `CHANGELOG.md`, `PROJECT_SCOPE.md`, `RESEARCH_AND_DEVELOPMENT.md`, `docs/subscription/subscription.md`, `storelisting/store-listing.md`). Application source code was **not** directly inspected in this workspace.

## Documented Capabilities & Architecture

| Subsystem | Documentary evidence | Research treatment |
| --- | --- | --- |
| **Memory-Safe Image Engine** | `RESEARCH_AND_DEVELOPMENT.md` §2–3 | `inJustDecodeBounds` probe + power-of-2 `inSampleSize` downsampling; 4–5 step Binary Search quality optimizer (`15–95`) for exact KB/MB budgets |
| **Resize, Convert & PDF** | `PROJECT_SCOPE.md`, `store-listing.md` | Scale by % (`25/50/75%`) or long edge (`1080p/1920p/4K`), "Don't enlarge" toggle, JPEG/PNG/WebP (lossy/lossless)/HEIC, JPG-to-PDF |
| **Privacy & C2PA Cleaner** | `RESEARCH_AND_DEVELOPMENT.md`, `store-listing.md` | Pre-process Privacy Scanner + stripping GPS, camera/lens serials, EXIF, XMP/IPTC, and **C2PA Content Credentials** |
| **Creator & Form Tools** | `CHANGELOG.md` (`05 Dec`), `store-listing.md` | Passport/ID Photo Designer (head guides + KB limit enforcement), Blur Pro Editor (auto/rect/brush), Watermark (text/logo + white-bg removal) |
| **Batch, Compare & History** | `PROJECT_SCOPE.md`, `CHANGELOG.md` (`07 Dec`) | Multi-threaded `Dispatchers.Default`/`IO` worker (50+ images), live size estimator, Before/After pinch-zoom slider, Room history, isolated `:crash` recovery |
| **Monetization Spec (`feature/premium`)** | `docs/subscription/subscription.md` | 8 Play-2026-compliant states (`08A–08C`, `17A–17E`): `$1.99/mo`, `$9.99/yr`, `$19.99` Lifetime, UPI pending & grace period states |

## Open Verification Items

- Verify live AdMob + Play Billing (`feature/premium`) activation vs. Play listing ("Contains ads" header).
- Stress-test 50+ 48MP–200MP batch runs and exact `20KB/50KB` dimension+quality fallback on 3GB/4GB RAM devices.
- Verify target SDK 37, Data Safety declarations, and 16KB native library alignment (if any native codecs/libs are bundled).
