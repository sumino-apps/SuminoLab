# Dependency and Roadmap: No-Cap Group Bill & Trip Expense Splitter

## 1. Technical & Play Policy Dependencies
- **Core Stack:** Kotlin 2.x, Jetpack Compose (Material 3), Room (groups, members, expenses, splits, settlements), ML Kit Text Recognition (on-device itemized receipt scan, `$0` cost), `PdfDocument` + CSV generator.
- **Play Policy Compliance:**
  - If strictly offline V1: Zero account deletion requirement, zero server costs, zero dangerous permissions (use Photo Picker `PickVisualMedia` for optional receipt snapshots).
  - If Cloud Group Sync is added in V2: Must implement Google Play in-app + web Account Deletion compliance and clean Data Safety disclosures.

## 2. Phased Roadmap
1. **Phase 1 (Offline No-Cap MVP — 4 Weeks):** Unlimited expenses & groups, all 4 split modes + multiple payers, graph-based minimum-transfer debt simplifier, WhatsApp/PDF/CSV settlement export, *Splitwise* CSV importer.
2. **Phase 2 (Pro Features & Receipt OCR — 3 Weeks):** On-device ML Kit receipt itemizer, multi-currency FX cache, UPI settle-up helper, Trip Pass & Lifetime Billing.
3. **Phase 3 (Optional Cross-Platform Group Sync):** Read-only web trip summary link + opt-in cloud multi-device sync once retention/ASO proves demand.
