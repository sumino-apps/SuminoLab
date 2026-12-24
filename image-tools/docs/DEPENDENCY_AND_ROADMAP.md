# Dependency, Future Scope and Roadmap

Strategic assessment based on `D:\Image-Tools` Markdown docs; application source code was not directly inspected.

## Platform & Technical Dependencies

| Layer | Dependency and possible failure | Business impact | Response |
| --- | --- | --- | --- |
| **48MP–200MP Bitmap Memory** | Batching dozens of high-res photos causing OOMs on 3GB–4GB RAM devices | Batch crashes = 1-star reviews | `inJustDecodeBounds` + `inSampleSize` + `Dispatchers.Default`/`IO` already designed; run low-RAM device stress tests |
| **Target KB Convergence** | Very small budgets (`20 KB`) on huge dimensions can't converge by quality alone | Upload failure on exam/visa portals | Adaptive dimension scaling fallback (`store-listing.md` disclaimer) |
| **Android Photo Picker & MediaStore** | System Photo Picker (`PickMultipleVisualMedia`) + Android ≤9 `WRITE_EXTERNAL_STORAGE` | Missing saved files or Play media-permission rejection | Keep Photo Picker (no `READ_MEDIA_IMAGES`); verify gallery save paths |
| **Play Billing & AdMob Policy** | current Play subscription cancellation/pending rules & interstitial pacing | Policy warning or billing disputes | Follow `subscription.md` states `08A–17E` and verify Data Safety |

## 30 / 60 / 90-Day Validation Plan

- **Days 1–30:** Run low-RAM batch stress tests, verify live Billing SKUs + AdMob pacing, and pull 90-day Console baseline.
- **Days 31–60:** Optimize ASO across high-intent clusters (*compress to 50kb*, *passport photo maker*, *heic to jpg*, *remove exif/c2pa*) and track tool-level retention.
- **Days 61–90:** Tune Tier-1 vs. Tier-3 pricing (PPP for Lifetime Pro) before considering any paid UA.
