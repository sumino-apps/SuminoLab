# Route Planner & Distance Tools

## Identity and Source

- Developer: Sumino Apps (Pre-build concept — no repo or package ID created yet).
- Evidence: Pre-build market, Google Maps Platform 2025–2026 pricing, and competitor research (`2026-12-24`).

## Initial Concept

Google API-based Android app combining multi-stop route planning (waypoint optimization) and map distance calculation tools.

## Audience

Courier/delivery drivers, field service technicians, sales reps, travelers/road-trippers, and everyday users measuring map or road distances.

## Revenue Model

Unbuilt. Must protect against **Google Maps Platform API billing overages** (`Compute Routes Pro` `$10/1k`, `Route Matrix` `$5–$10/1k elements`, `Places Autocomplete` `$2.83/1k`) by separating `$0` on-device geodesic distance tools from subscription/credit-gated road-route optimization.

## Owner Thoughts and Decisions

Owner requested full market research for a Google API-based **Route Planner & Distance Tools** project idea before designing UI or starting development.

## Research Findings

Start with [Go / No-Go & Investment Decision](docs/GO_NO_GO_DECISION.md) and [Market Research and Gaps](docs/MARKET_RESEARCH_AND_GAPS.md). Supporting documents:

- [Documented Product Baseline](docs/DOCUMENTED_PRODUCT_BASELINE.md)
- [Competitors and Review Evidence](docs/COMPETITORS_AND_REVIEW_EVIDENCE.md)
- [Revenue Model and Unit Economics](docs/REVENUE_MODEL.md)
- [Dependency and Roadmap](docs/DEPENDENCY_AND_ROADMAP.md)
- [Sources and Limitations](docs/SOURCES.md)

## Working Rules

Follow [workspace memory](../MEMORY.md). Keep this folder standalone; do not compare with other projects. Do not start UI/code until Google Maps API cost controls and target segment are confirmed.
