# Calculator Vault: Go / No-Go & Investment Decision

> **Context:** `com.sumino.calculatorlock.photo.vault` (`D:\Calculator-Vault`) is a 100% offline, zero-internet-permission privacy vault disguised as an authentic working calculator. Architecture includes `:core:security` (AES-256-GCM streaming, SQLCipher, Android Keystore, Argon2id `.cvault` backup), `:feature:calculator`, In-Vault CameraX, 30-day Trash with file shredding, Intruder Selfie, Decoy Vault, Dynamic `<activity-alias>` icons, and Fake Crash bypass. Ads, Firebase, and Cloud are explicitly **out of scope**.

---

## 1. Go / No-Go Decision

**Verdict: Conditional GO (High-Demand Utility, Zero-Internet Trust Wedge) — NO-GO on paid marketing; validate Play Store "disguised app" policy clarity and zero-data-loss reliability first.**

- **Why GO:** Massive evergreen Play Store demand (`HideU` `100M+`, category `4.2–4.3★`), and competitors suffer massive privacy backlash over **aggressive ads**, **cloud-sync anxiety**, and **broad permissions** (*Query All Packages*, Accessibility). A genuinely **zero-internet, AES-256-GCM encrypted, Photo Picker + SAF** vault is a strong trust differentiator.
- **Why Conditional:** Two major risks: (1) Under current `APP_FUNCTIONAL_SCOPE.md` rules, **Ads and monetization SDKs are excluded** (meaning `$0` direct revenue unless an optional Play Billing Pro tier is allowed later), and (2) **Google Play's Deceptive Behavior / Misleading Claims policies** require careful store-listing transparency when shipping `<activity-alias>` icon changers and Fake Crash disguises, plus users leave brutal 1-star reviews if uninstalling wipes vaulted media.

---

## 2. Pros & Cons

### Pros
- **True zero-internet trust moat:** Omitting `android.permission.INTERNET` completely removes user anxiety about hidden uploads of private photos/videos.
- **Solves top 1★–3★ competitor pain points:** Photo Picker (`PickVisualMedia`) + SAF (`OpenDocument`) avoids scary broad storage/accessibility permissions; 30-day Trash + Argon2id `.cvault` offline backup prevents permanent data loss.
- **Deep security features:** AES-256-GCM streaming, SQLCipher, In-Vault CameraX (bypasses public gallery), Decoy PIN vault, Intruder Selfie, and Panic Triggers (flip face-down / `onStop`).

### Cons
- **Zero direct revenue (Current Scope):** `APP_FUNCTIONAL_SCOPE.md` explicitly prohibits ads and tracking SDKs (`$0` income unless an offline-safe Play Billing Pro tier is added later).
- **Play Policy sensitivity on stealth features:** Dynamic icon disguising (`Weather`, `Notes`, `Music`, `Scanner`) and Fake Crash dialogs can trigger Play Store **Misleading/Deceptive App** scrutiny if not clearly disclosed in the store listing and Data Safety/metadata.
- **Uninstall data-loss hazard:** Android deletes app-private encrypted files on uninstall; if users ignore `.cvault` offline backup, they permanently lose personal photos and blame the app in 1-star reviews.

---

## 3. Competitor Research Summary

| Competitor | Observed Scale / Rating | Model | Common 1★–3★ Complaints / Gaps |
| --- | --- | --- | --- |
| **HideU** (Smart Utils) | `100M+`–`270M`, `4.2–4.3★` | Free + heavy ads + IAP (`$1.99–$9.99`) | Permanent data loss on uninstall/cache-clear, intrusive full-screen ads, forgotten PIN lockouts |
| **Calculator Vault / Lock variants** | `10M+`–`100M+` | Free + ads + Pro | Privacy anxiety over `QUERY_ALL_PACKAGES`, Accessibility services, and cloud sync; crash glitches after OS updates |

---

## 4. Investment Decision (Should You Put Time & Money Into It?)

**Short Answer: Do NOT spend on paid UA. Verify Play Policy compliance on `<activity-alias>` / Fake Crash and bulletproof `.cvault` backup/unhide flows first.**

1. **Play Policy & Onboarding Check:** Confirm store listing clearly identifies the app as a private vault (no deceptive claims), and warn users loudly during onboarding that **uninstalling deletes local encrypted files unless backed up via `.cvault`**.
2. **Test Recovery & Migration:** Verify PIN recovery, `.cvault` Argon2id backup/restore across phone switches, and Android 14–17 Scoped Storage unhide flows.
3. **Decide Monetization Later:** Keep core hide/unhide/backup 100% reliable and ad-free; evaluate an optional offline Play Billing Pro unlock (Decoy Vault, Fake Crash, Dynamic Icons, Intruder Selfie) only after 90-day retention and ratings are verified.
