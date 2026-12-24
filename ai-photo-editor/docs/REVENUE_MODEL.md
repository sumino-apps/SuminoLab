# Revenue Model and Unit Economics

This is a **cloud-inference unit-economics model** based on verified 2025–2026 GPU API pricing [S3].

## The Cloud Cost Trap

| Operation | Typical API Cost per Output | Google Play Fee (15%–30%) | Minimum Retail Price to Break Even (with 3× buffer) |
| --- | --- | --- | --- |
| **On-Device Background Cutout** | `$0.00` | N/A | Free (Ad-supported or funnel) |
| **Fast Cloud Edit (1K draft)** | `$0.015 – $0.03` | ~20% avg | Cannot fund via Tier-3 rewarded ads (`~$0.001/ad`) |
| **High-Res Portrait / Outfit Swap** | `$0.03 – $0.11` | ~20% avg | Needs **Credit Packs** (e.g., `25 edits for $4.99` = `$0.20/edit` gross → `$0.16` net) |

## Viable vs. Fatal Monetization Models

| Model | Verdict | Why |
| --- | --- | --- |
| **Free + Rewarded Ads for Cloud Edits** | **FATAL (Negative Margin)** | Tier-3/Tier-2 ad eCPM pays a fraction of a cent while cloud GPU APIs charge `$0.015–$0.05+` per call |
| **Pre-Paid Credit Packs (`$4.99` / `$9.99`) + On-Device Free Funnel** | **VIABLE (Tier-1 / Sellers)** | Every cloud call is pre-funded; caps liability and avoids subscription-trap 1-star reviews |
| **Transparent Weekly/Monthly Pro (`$6.99–$9.99/mo` w/ fair monthly credit cap)** | **VIABLE (With Strict Cap)** | Must cap monthly cloud generations (e.g., 50–100/mo) so power users don't burn your margin |
