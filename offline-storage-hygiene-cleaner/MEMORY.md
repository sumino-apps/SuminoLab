# Offline Storage Hygiene & Large-Media Shrink Lab

## Identity and Source

- Developer: Sumino Apps (Pre-build concept — no repo, app name, or package ID created yet).
- Reference Competitors Analyzed: **Files by Google** (free, zero ads), **SD Maid SE** (`Pro` IAP, uses `MANAGE_EXTERNAL_STORAGE`/Shizuku), and **Duplicate Files Fixer**.
- Evidence: Play Store cleaner reviews, Google Play `All Files Access` (`MANAGE_EXTERNAL_STORAGE`) rejection rules, deceptive "RAM booster" bans, and safe `MediaStore` / `Media3` video-shrink alternatives.

## Initial Concept

100% offline media-storage reclamation lab focused strictly on **user-approved `MediaStore` / Photo Picker large-video compression (`Media3 Transformer`), burst-photo similarity review, and duplicate media cleanup**—avoiding forbidden `MANAGE_EXTERNAL_STORAGE` crawlers and snake-oil RAM cleaners (`$0` server cost).

## Audience

Smartphone owners (`128 GB / 256 GB` devices), parents, mobile 4K/60fps video shooters, and WhatsApp/Telegram power users running out of local storage while refusing monthly cloud storage subscriptions.

## Revenue Model

Unbuilt. Freemium (full storage bloat visualizer + safe duplicate scan + single-video shrink) + **One-Time Pro (`$9.99–$12.99` Tier-1 / `₹199` India)** for Batch 4K-to-1080p `Media3` Compression Queue (preserving EXIF timestamps & original copy option) and Smart Burst/Near-Duplicate Selector. `$0` server cost.

## Research Findings

- [Go / No-Go & Investment Decision](docs/GO_NO_GO_DECISION.md)
- [Market Research & Ground Reality](docs/MARKET_RESEARCH_AND_GAPS.md)
- [Documented Product Baseline](docs/DOCUMENTED_PRODUCT_BASELINE.md)
- [Competitors and Review Evidence](docs/COMPETITORS_AND_REVIEW_EVIDENCE.md)
- [Revenue Model and Unit Economics](docs/REVENUE_MODEL.md)
- [Dependency and Roadmap](docs/DEPENDENCY_AND_ROADMAP.md)
- [Sources and Limitations](docs/SOURCES.md)

## Working Rules

Follow [workspace memory](../MEMORY.md). Keep this folder standalone; do not compare with other projects.
