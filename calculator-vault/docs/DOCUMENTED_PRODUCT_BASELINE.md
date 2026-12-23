# Documented Product Baseline

This baseline reconciles Markdown documents from `D:\Calculator-Vault` (`CORE_CONCEPT.md`, `docs/APP_FUNCTIONAL_SCOPE.md`, `docs/disguise/stealth_disguise.md`). Application source code was **not** directly inspected in this workspace.

## Documented Architecture & Capabilities

| Module / Screen | Documentary evidence | Research treatment |
| --- | --- | --- |
| **`:feature:calculator` & PIN Setup (Screens 01–02)** | `APP_FUNCTIONAL_SCOPE.md` | Real math calculator; Master PIN + `=` unlocks vault; 3-step PIN wizard + recovery question |
| **`:core:security` Encryption & Auth** | `APP_FUNCTIONAL_SCOPE.md` | AES-256-GCM (`CipherInputStream`/`OutputStream`), SQLCipher Room DB, Android Keystore, BiometricPrompt, Argon2id/PBKDF2 |
| **Media, Docs, Notes & In-Vault Camera (Screens 03–11)** | `APP_FUNCTIONAL_SCOPE.md` | Photos/Videos via `PickVisualMedia`, Docs/Notes via SAF `OpenDocument`, In-Vault CameraX bypassing MediaStore, 4x zoom viewer |
| **Trash, Backup & Intruder (Screens 12–14)** | `APP_FUNCTIONAL_SCOPE.md` | 30-day Trash with multi-pass shredding, offline `.cvault` encrypted container backup, Intruder Selfie (3 failed tries) |
| **Stealth & Decoy (`feature/disguise`, Screen 16)** | `stealth_disguise.md`, `APP_FUNCTIONAL_SCOPE.md` | Decoy PIN dummy vault, Fake Crash modal (2s long-press "Close app" bypass), 5 `<activity-alias>` icons, Panic Triggers (`onStop`/flip) |
| **Zero-Network / Zero-Ads Posture** | `APP_FUNCTIONAL_SCOPE.md` | `INTERNET` omitted; Firebase, Analytics, Ads SDKs, and Cloud Sync strictly out of scope |

## Verification & Policy Checklist

- Verify Play Store listing transparency for `<activity-alias>` icon disguising and Fake Crash UI.
- Verify `.cvault` Argon2id backup/restore across device reinstalls and Android 14–17 Scoped Storage unhide paths.
