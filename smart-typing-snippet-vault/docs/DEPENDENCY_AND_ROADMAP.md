# Dependency & Roadmap: Smart Typing Vault

## 1. Technical & Google Play Policy Dependencies
- **Play Policy — Avoid `AccessibilityService`:** Rely cleanly on Android's documented `InputMethodService` (never claim or declare `BIND_ACCESSIBILITY_SERVICE` unless strictly necessary for accessibility), `TileService` (`ACTION_QS_TILE`), `ACTION_PROCESS_TEXT` (context-menu "Save to Vault" on selected text), and `ACTION_SEND` Share Sheet.
- **Android 10+ Clipboard Privacy Limits:** Background apps cannot read system clipboard silently; read clipboard only inside active app window focus or IME focus, and support Android 13+ `ClipDescription.EXTRA_IS_SENSITIVE` masking!
- **Trust & Data Safety:** Omit `INTERNET` permission completely (or limit strictly to Play Billing via Play Services) so Data Safety reads `"No data collected / No data shared"`.

## 2. Phased Roadmap
1. **Phase 1 (IME & Clipboard Spike — 1–2 Weeks):** Build fast `InputMethodService` snippet picker + 1-tap `switchToLastInputMethod()` flow + `ACTION_PROCESS_TEXT` context-menu capture.
2. **Phase 2 (MVP Vault — 3 Weeks):** Room FTS4 vault, dynamic variable modal, URL tracking stripper, offline QR card renderer.
3. **Phase 3 (Pro Security — 1–2 Weeks):** `BiometricPrompt` folder lock, auto-wipe timers, AES-encrypted JSON SAF export, Play Billing.
