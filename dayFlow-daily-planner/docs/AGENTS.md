# AGENTS.md

> **Copy this file into the root folder of the Android project** (next to `settings.gradle.kts`), and keep the folder `docs/` beside it. Android Studio's agent reads `AGENTS.md` from the root with every question, and other coding agents do the same. For Claude Code, also add a file `CLAUDE.md` in the root with the single line `@AGENTS.md`.

You are working on an Android daily planner for phones, by Sumino Apps. Working name: Dayshift. The day is a column of blocks. When the day changes, one tap on Replan shows a new plan, and nothing is saved before Apply.

**The design is finished. Do not redesign, do not add features, do not ask what the app should do. It is all written in `docs/`.**

## Read before you write code
1. `docs/START_HERE.md`: overview and how the docs work. Once for each session.
2. For the feature you work on: `docs/features/NN-name.md` (behavior, clicks, logic, texts) and `docs/screens/NN-name.md` (every element with text, icon, color, size).
3. When it touches planning, dates or free time: `docs/LOGIC.md`. When it touches storage: `docs/DATA_MODEL.md`. For shared parts of the UI: `docs/UI_KIT.md`. For Back, sheets, dialogs, Undo: `docs/INTERACTIONS.md`.
4. What to build next, modules, permissions, tests: `docs/BUILD_PLAN.md`.

## If two sources differ
Behavior and texts: `features/` wins, then `LOGIC.md`, then `INTERACTIONS.md`, then `screens/`. Colors, type and shapes: the theme in the code wins. If something is not written anywhere, take the simplest solution that fits the rules, and say so.

## Stack
Kotlin, Jetpack Compose, Material 3, MVVM with a clean domain layer, Coroutines and Flow, Hilt, Room, DataStore, Navigation Compose, Glance, WorkManager. minSdk 24 with desugaring for `java.time`. No server, no account, no ads, no analytics, no paywall.

## Rules that are never broken
- The planning engine is pure Kotlin without Android classes, and has unit tests before it has a UI.
- Nothing is written before Apply. After every change: a snackbar with Undo.
- Events, breaks, locked tasks and tasks with a set time are never moved by the app.
- Never write "overdue", "missed" or "failed". No red for tasks.
- Ask for a permission only when it is needed, at most twice, then only "Open settings". The app works without any of them.
- No dead taps, and no two buttons for the same thing.
- Touch targets of 48 dp, TalkBack texts, 200% font size.
- Every text is a string resource in US English. The app name is one resource.
- Phones, portrait, light theme. The Theme setting exists, dark comes later.
- Boards called `Today-*`, `V2Today*`, `Old-*`, `Set-*`, `Perm-*`, `Replan-*`, `Task-*`, `Tasks-*` and others listed in `docs/screens/README.md` are an old design. Never use them.

## When you finish a feature
Go through "Done when" in its file, and name what is missing. Do not say it is done if something is left.
