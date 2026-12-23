# Competitors and Review Evidence

Sources are linked in [SOURCES.md](SOURCES.md).

## Competitor Map

| Product / Category | Observed Scale | Strengths | Common 1★–3★ Complaints / Gaps |
| --- | --- | --- | --- |
| **Photo & Picture Resizer / LitPhoto / Image Compressor** [S2] | `10M+`–`25M+` (`4.4–4.6★`) | Fast batch resize, KB target compression, JPEG/PNG/WebP conversion | Intrusive full-screen video ads after saving/batching; paywalled unlimited batch, custom KB, or EXIF removal; blurry text when hitting strict KB caps; crashes on large batches |

## How `Image-Tools` Competes on Top User Pain Points

1. **Inaccurate KB Targets / Blurry Text:** Uses a 4–5 iteration Binary Search quality optimizer (`15–95`) + optional dimension scaling (`store-listing.md`) so portal uploads stay strictly under `20KB/50KB/100KB` at maximum perceptual clarity.
2. **Batch Crashes on 48MP+ Cameras:** Prevents OOMs via `inJustDecodeBounds` + power-of-2 `inSampleSize` decoding on `Dispatchers.Default`/`IO`.
3. **Paywalled Basics:** `subscription.md` explicitly guarantees basic compression, standard resizing, and core EXIF/privacy cleaning stay **100% free forever**.
4. **Missing Form & Privacy Extras:** Combines ID/Passport Photo Maker, Watermark (with white-background removal), Blur, and C2PA Content Credentials stripping in one app.
