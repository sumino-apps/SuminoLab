# Documented Product Baseline: Smart Typing Vault & Dynamic Quick-Paste Brain

## 1. V1 Core Scope (100% Offline, `$0` Server Cost)
1. **Encrypted Local Snippet Vault (Room FTS4):** Folders (`Personal`, `Work Replies`, `Links`, `AI Prompts`, `Sensitive`), instant prefix/keyword search, pin favorites.
2. **Quick-Paste Utility Keyboard (`InputMethodService`):** Minimal Material 3 paste-sheet keyboard invoked via Android's keyboard switcher button—supports search, folder chips, dynamic placeholder prompts, and instant insert back to user's main keyboard.
3. **Dynamic Template Placeholders:** Built-in tokens (`{{today}}`, `{{time}}`, `{{clipboard}}`) + interactive multi-field prompt popup on paste.
4. **Security & Hygiene Controls:** Biometric lock folder (`BiometricPrompt`), auto-wipe countdown (`1m/2m/5m`) for temporary sensitive clips, and 1-tap tracking-parameter URL cleaner.
5. **Share Target, Quick Settings Tile & QR Card:** Save highlighted text from any browser via Android Share Menu; render Wi-Fi/contact/link snippets as offline QR codes; encrypted SAF export.

## 2. Deliberately Excluded from V1
- `AccessibilityService` keystroke monitoring (eliminates major Play Policy suspension risk).
- Cloud sync accounts (`no INTERNET` / zero server dependency).
