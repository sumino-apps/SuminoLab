# Concept & Feature Possibilities: Smart Typing Vault & Dynamic Quick-Paste Brain

## 1. Core Real-Life Problem & Concept
Android clears copied clipboard items after roughly one hour and only surfaces a tiny raw history. Every day, smartphone users repeatedly re-type their email, shipping address, portfolio/social links, bank/payment text, job application blurbs, support replies, hashtags, and structured AI prompts across dozens of apps.

**Core Concept:** A private, zero-cloud **Personal Typing Brain** combining permanent pinned snippets, dynamic placeholder templates, smart clipboard retention, and friction-free pasting via a lightweight Quick-Paste Utility Keyboard, Quick Settings Tile, and Share Menu—without touching remote servers (`$0` backend).

## 2. What Can Be Included in the App (Feature Scope)

### Core Offline V1 Modules
1. **Encrypted Local Snippet & Clipboard Vault:** Organize pinned texts into color-coded folders (`Identity`, `Work Replies`, `Links`, `AI Prompts`, `Addresses`) backed by Room FTS4 instant search.
2. **Dynamic Smart Placeholders:** Insert live values into reusable templates such as `{{today}}`, `{{time}}`, `{{clipboard}}`, or prompt popups (`Hi {{client_name}}, here is {{link}}`) before pasting.
3. **Lightweight Quick-Paste Keyboard Switcher (`InputMethodService`):** Tap the OS keyboard globe/IME icon anytime to browse pinned snippets, search templates, and paste in 1 tap—without requiring invasive `AccessibilityService` monitoring.
4. **Sensitive Clip Guard & Auto-Wipe:** Automatically detects or tags OTPs, temporary tokens, and private IDs with a configurable `2-minute` auto-delete timer plus optional biometric vault lock for banking/ID cards.
5. **Instant QR & Share-Card Generator:** Convert any stored Wi-Fi config, link bundle, or contact snippet into a clean scannable QR code on the spot.

### Unlimited Expansion Roadmap (Still Offline-First)
- **Prompt Variable Studio:** Store modular AI writing/coding prompts with dropdown choices (`Tone: Formal / Casual`, `Length: Short / Detailed`).
- **Text Transformer Utilities Inside Paste Sheet:** Clean tracking parameters from URLs (`utm_*`), fix ALL CAPS, format bullet lists, or extract emails/phone numbers from copied paragraphs locally.
- **Portable Encrypted Backup:** Password-protected JSON/archive export via Google Drive SAF so users never lose years of crafted snippets when switching phones.

## 3. Technical & Server Discipline
- **Server / Cloud Dependency:** None (`$0` backend, `INTERNET` permission optional/omitted for trust).
- **Play Policy Hygiene:** Prefer standard Android `InputMethodService` + `ClipboardManager` + `TileService` + Share Target over broad `AccessibilityService` keylogging risks.
