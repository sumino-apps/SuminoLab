# Revenue Model and Unit Economics

Unit-economics model based on verified 2025–2026 cloud upscaler API pricing [S3] vs. on-device inference.

## Cloud vs. On-Device Cost Math

| Tier / Action | Inference Cost | Monetization | Margin Outlook |
| --- | --- | --- | --- |
| **Free On-Device Upscale / Sharpen** | **`$0.00`** | Non-intrusive post-save banner/interstitial ads + optional Ad-Free unlock | Positive margin in all countries (even Tier-3) |
| **Cloud Old-Photo / Face Restore (`$0.005–$0.01/img`)** | **`~$0.01/img`** | **Credit Packs** (e.g. `30 Restores for $2.99` = `$0.10/img` gross → `$0.08` net after Play fee) | `~8×` gross margin (`$0.07` profit per restore) |
| **Tier-3 Rewarded-Ad Funded Cloud Restore** | **`~$0.01/img`** | Rewarded Ad (`$0.0005–$0.0025` payout) | **LOSS (`-75%` to `-95%`)** — Strictly avoid! |

## Recommended Monetization Design

1. **Free Tier:** Unlimited on-device `2×` upscale, sharpen, and document clarity (light ads) + `2` one-time welcome cloud restoration credits (Play Integrity device-checked to prevent reinstall farming).
2. **Credit Packs (`$1.99` / `$4.99` / `$9.99`):** Non-expiring credits for heavy cloud face/old-photo restoration—zero subscription-trap anger.
3. **Pro Pass (`$19.99/yr` or `$29.99` Lifetime On-Device + Monthly Cloud Quota):** Ad-free, `4×` batch on-device upscaling, plus a capped monthly allowance (e.g., `50` cloud restores/mo) to protect against API cost spikes.
