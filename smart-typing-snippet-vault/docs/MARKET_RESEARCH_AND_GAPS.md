# Market Research, Feature Gaps & Ground Reality: Smart Typing Vault

## 1. Real-Life User Friction
1. **Android 1-Hour Clipboard Purge & OS Background Blocks:** Legacy clipboard apps (*Clip Stack*) broke or needed ADB hacks on Android 10+ when OS blocked background clipboard listeners.
2. **Permission & Privacy Anxiety:** Users hesitate to grant full `AccessibilityService` access or trust cloud keyboards with addresses, bank texts, and passwords.
3. **Static Dumb Clips:** Simple clipboard histories dump messy raw URLs without folders, dynamic date/form variables, or sensitive auto-expiry.

## 2. Exploitable Feature Gaps
- **Safe `InputMethodService` Quick-Paste Panel:** Zero `AccessibilityService` spying—tap globe/keyboard switcher to insert organized folders, AI prompts, or fill-in forms cleanly into any app.
- **Dynamic Placeholder Engine:** Fill `Hi {{client}}, sending {{link}} on {{today}}` right inside a pop-up sheet before pasting.
- **Sensitive Clip Auto-Wipe & Biometric Locker:** Auto-deletes copied OTPs/temporary codes in `2 minutes` while locking bank/ID snippets behind biometrics.
- **Built-In Clean-Paste Utilities:** Strip `utm_*` tracking junk from copied URLs and convert snippets to scannable offline QR codes.

## 3. Ground Reality Check
- Never market silent background clipboard capture if Android 10+ blocks it; make **Share-to-Vault**, **Quick Settings Tile**, and **IME Bar** fast and effortless instead.
