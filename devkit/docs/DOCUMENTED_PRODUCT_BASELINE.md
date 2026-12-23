# Documented Product Baseline

This baseline reconciles Markdown documents from `D:\DevKit` (`docs/PROJECT_MEMORY_AND_LEARNING.md`, `docs/MASTER_IMPLEMENTATION_BLUEPRINT.md`, `ui-refrance/TOOL_WORKSPACES_SPEC.md`). Application source code was **not** directly inspected in this workspace.

## Confirmed Overrides (`PROJECT_MEMORY_AND_LEARNING.md`)

Even though older specs (`MASTER_IMPLEMENTATION_BLUEPRINT.md`) mention Pro billing/telemetry, current repo rules strictly exclude:
- **No Firebase** (Analytics, Crashlytics, Remote Config, Auth).
- **No Ads & No UMP Consent**.
- **No Play Billing / Pro Paywall** (`billing-ktx` removed, `core/billing/` excluded).
- **No Custom `:crash` Module** and **No Custom `:app` Theme** (uses `:core:designsystem` `SuminoLabTheme` directly).
- **Zero Runtime Permissions:** Uses SAF (`OpenDocument`/`CreateDocument`) and explicit user-tapped `Paste` only (never background clipboard reading).

## Documented Tool Modules (`TOOL_WORKSPACES_SPEC.md`)

| Module | Documented Tools |
| --- | --- |
| **A: JSON & Data** | Formatter & Beautifier, Minifier, Validator/Linter, Virtualized Tree Viewer (JSONPath copy), Structural JSON Compare, JSON-to-CSV |
| **B: API & Data** | Offline JWT Decoder & Expiry Checker (no signature verify), Base64 (Std/URL-safe), URL Encoder/Query Inspector, Local cURL Parser (no network execution) |
| **C: Coding & Text** | Regex Tester (500ms ReDoS timeout + library), Unified/Split Text Diff, Hash Generator (MD5/SHA-1/256/512), UUID v4, Timestamp Converter, Case Converter |
| **D: Android Tools** | Color Studio (Compose/XML/ARGB/CSS), DP/PX/SP Live Density Converter, XML Formatter/Minifier, Deep Link Intent Tester |
| **E–G: Inspectors & Refs** | Device Inspector (Display Hz/DPI, RAM, Storage, Sensors), APK/Manifest Inspector, HTTP/Permissions/MIME References, `Ctrl+K` Command Palette, Room History & Snippets |
