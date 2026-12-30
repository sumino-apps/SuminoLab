# DayFlow – Adaptive Daily Planner

## Identity and Source

- Developer: Sumino Apps (Pre-build concept — no repo or package ID created yet; **needs a new app name** because "DayFlow" / "Day Flow" is already taken by multiple Android and iOS apps).
- Reference Competitors Analyzed: **Structured** (`1M+`), **FlowSavvy** (`50K+`), **TickTick** (`10M+`), **Todoist** (`49.9M`), **Forest** (`50M+`), **Google Tasks** (`41.6M`), **Me+** (`23.9M`), **HabitNow** (`5M+`), **Motion** (`$19–$29/mo`), **Morgen** (`$15–$30/mo`), **Sunsama** (`$17–$22/mo`), and **Exoplan** (iOS).
- Evidence: Complete pre-build market research, Adapty/RevenueCat benchmarks, Sonar ASO keyword difficulty, Android Developers exact-alarm docs, and 12-section feature-by-feature review inside [README.md](README.md) and `doc/`.

## Initial Concept

Offline-first, Android-first adaptive daily planner built around one forgiving loop: **plan the day -> see if it fits (Overbooked Warning) -> tap Replan in one tap (Preview, Lock, Undo) -> Focus Timer**. Never shows a red overdue pile.

## Audience

Busy users whose day changes mid-day, ADHD/visual planners, students, and freelancers (primary monetization markets: US and Europe; localized pricing for India/SE Asia).

## Revenue Model

Updated Dec 29, 2026 (owner): every feature is free, no paywall on any feature. V2 adds ads and a payment that only removes ads. Until V2: no ads, no paywall, and no setup for either. This replaces the earlier Free + Pro plan in `doc/REVENUE_MODEL.md`.

## Owner Thoughts and Decisions

Consolidated into `dayFlow-daily-planner` as the single canonical DayFlow research project in `D:\SuminoLab`.

- Dec 29, 2026: all features go into the app, none left out.
- Dec 29, 2026: no paywall on features. Paywall only for ads, and both come in V2.
- Dec 29, 2026: new features must be easy to add. No server, no heavy setup.
- Dec 29, 2026: four new features are in: Rotating hours, Plan your week, Switching from another app, Life admin lists.
- Dec 29, 2026: revenue is decided later. The paywall will only offer "no ads". Insights history stays free, even when it is older than one year.
- Dec 29, 2026: all docs are written in English.
- Current docs are in `docs/` (start with [docs/README.md](docs/README.md)). `doc/` is the earlier research.

## Research Findings

- [Project Research Overview](README.md)
- [Go / No-Go & Investment Decision](doc/GO_NO_GO_DECISION.md)
- [Market Research, ASO & Gaps](doc/MARKET_RESEARCH_AND_GAPS.md)
- [Competitors and Review Evidence](doc/COMPETITORS_AND_REVIEW_EVIDENCE.md)
- [Full 12-Section Feature List Review](doc/FULL_FEATURE_LIST.md)
- [Lean MVP Plan & Validation](doc/MVP_PLAN.md)
- [Revenue Model & Benchmarks](doc/REVENUE_MODEL.md)
- [Tech Stack, Exact Alarms & Permissions](doc/TECH_STACK_AND_PERMISSIONS.md)
- [Sources and Evidence Limits](doc/SOURCES.md)

## Working Rules

Follow [workspace memory](../MEMORY.md). Keep this folder standalone; do not compare with other projects.
