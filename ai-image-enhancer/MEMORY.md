# AI Image Enhancer (Upscale, Restore, Deblur & Sharpen)

## Identity and Source

- Developer: Sumino Apps (Pre-build concept — no repo or package ID created yet).
- Evidence: Pre-build market, on-device/cloud unit-economics, and Google Play AI Policy research (`2026-12-24`).

## Initial Concept

AI-powered photo enhancer offering resolution upscaling, old/damaged photo restoration, motion/focus deblurring, and detail sharpening.

## Audience

Everyday users fixing blurry/low-res photos, families restoring vintage photos, e-commerce sellers, and real-estate/document users sharpening text or product shots.

## Revenue Model

Unbuilt. Recommended hybrid architecture: **on-device `.tflite`/LiteRT upscaling & sharpening (`$0` API cost) for free users**, plus **paid Credit Packs or capped Pro Subscriptions** for heavy cloud face/old-photo restoration (`$0.005–$0.015/image`).

## Owner Thoughts and Decisions

Owner requested full pre-build research (Go/No-Go, Pros & Cons, Competitors, Ground Reality, Country Demand, Tier-3 impact, Policy & Cost analysis) before designing UI or starting development.

## Research Findings

Start with [Go / No-Go & Investment Decision](docs/GO_NO_GO_DECISION.md) and [Market Research and Gaps](docs/MARKET_RESEARCH_AND_GAPS.md). Supporting documents:

- [Documented Product Baseline](docs/DOCUMENTED_PRODUCT_BASELINE.md)
- [Competitors and Review Evidence](docs/COMPETITORS_AND_REVIEW_EVIDENCE.md)
- [Revenue Model and Unit Economics](docs/REVENUE_MODEL.md)
- [Dependency and Roadmap](docs/DEPENDENCY_AND_ROADMAP.md)
- [Sources and Limitations](docs/SOURCES.md)

## Working Rules

Follow [workspace memory](../MEMORY.md). Keep this folder standalone; do not compare with other projects. Do not start UI/code until the owner approves the Go/No-Go & Unit Economics gates.
