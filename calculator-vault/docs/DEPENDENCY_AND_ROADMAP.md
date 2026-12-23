# Dependency, Future Scope and Roadmap

Strategic assessment based on `D:\Calculator-Vault` Markdown docs; application source code was not directly inspected.

## Platform, Security & Policy Dependencies

| Layer | Dependency and possible failure | Business impact | Response |
| --- | --- | --- | --- |
| **Android Keystore & `.cvault` Backup** | Uninstall/clear-data wipes app-private encrypted files and Keystore keys | Permanent data loss → 1-star reviews | Surface `.cvault` Argon2id backup prompts prominently; warn users before uninstall |
| **Google Play Deceptive Behavior Policy** | `<activity-alias>` launcher icon disguises + Fake Crash modal | Policy rejection if store listing hides vault nature | Ensure Play Store title/description/screenshots clearly disclose Calculator Vault functionality |
| **CameraX & Scoped Storage** | In-vault CameraX + Photo Picker (`PickVisualMedia`) + SAF (`OpenDocument`) | Failed imports/unhides across Android 10–17 | Test import, unhide to `DCIM`, and 30-day Trash shredding across API levels |

## 30 / 60 / 90-Day Plan

- **Pre-Launch:** Verify AES-256-GCM streaming performance on large videos, `.cvault` cross-device restore, and Play Store listing policy alignment.
- **Days 1–90 Post-Launch:** Monitor Play Console crash-free rate, uninstall/backup feedback, and retention before considering any optional Play Billing Pro tier.
