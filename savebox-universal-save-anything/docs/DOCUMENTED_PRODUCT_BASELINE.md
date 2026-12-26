# Documented Product Baseline: SaveBox – Universal Save Anything

## 1. Owner Specification Summary (`SaveBox` 3-Page Brief)
- **Navigation:** `Inbox`, `Collections`, `Quick Add`, `Search`, `Reminders`.
- **Capture:** Android Share Menu (`ACTION_SEND` links, text, images, files), manual URL/note paste, Photo Picker screenshot selection, Home Quick-Add shortcut.
- **Organizer:** Nested collections/folders, tags, favorites, pinned items, categories (Articles, Recipes, Shopping, Travel, Work, Study, Videos, Screenshots), bulk archive/duplicate cleanup.
- **Search & Read-Later:** Room FTS search over titles, notes, URLs & ML Kit OCR extracted text; saved views (Unread, Favorites, Reminders); offline user-provided files & reading queues.
- **Actions & Security:** Reminders/snooze, suggested action cards (calendar/URL/phone/address), shopping wishlist target-price notes, biometric/PIN encrypted private collections, local backup/restore.

## 2. Recommended Tight MVP Scope
- **Phase 1 MVP (Focused Visual & Share Inbox):** Share-Intent capture + Photo Picker screenshot import, Inbox triage -> Collections/Tags, Room FTS + ML Kit OCR full-text search, Screenshot-to-Action pills, `WorkManager` reminders, local Drive SAF backup.
- **Defer / Avoid:** Full web-page HTML archiver servers & cloud cross-device sync until mobile retention (`D30`) proves real demand.
