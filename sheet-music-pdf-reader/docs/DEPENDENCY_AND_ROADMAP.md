# Dependency and Roadmap: Android Sheet Music Reader & PDF Setlist Stand

## 1. Technical & Play Policy Dependencies
- **Core Stack:** Kotlin 2.x, Jetpack Compose (`WindowSizeClass` tablet/foldable layouts + `Expanded` 2-up landscape support), `PdfRenderer` with LRU bitmap pre-render cache, Jetpack Ink (`androidx.ink`, `minSdk = 26`), Room (library/setlists/links), Media3 `ExoPlayer` for linked backing tracks, SAF (`OPEN_DOCUMENT`/`CREATE_DOCUMENT`).
- **Play Policy Compliance:** Pure zero-permission V1 (`SAF` avoids broad storage permissions; `KeyEvent` captures Bluetooth pedals without extra runtime permissions). Confirm `androidx.ink` native `.so` dependencies pass 16KB page-alignment checks.

## 2. Phased Roadmap
1. **Phase 1 (PDF Pre-Render & Pedal Spike — 2 Weeks):** Build zero-lag `PdfRenderer` LRU cache + half-page turn + auto-crop prototype and benchmark on a 150-page orchestral PDF + Bluetooth page-turn pedal.
2. **Phase 2 (Stage MVP — 5 Weeks):** Material 3 library & drag-and-drop setlists, `androidx.ink` stylus markup + music stamps, metronome, Drive SAF backup.
3. **Phase 3 (Pro & Audio — 2 Weeks):** Flattened PDF export, repeat/coda jump links, linked backing track player, Play Billing One-Time Pro.
