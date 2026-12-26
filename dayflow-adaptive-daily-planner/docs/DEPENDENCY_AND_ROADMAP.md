# Dependency and Roadmap: DayFlow – Adaptive Daily Planner

## 1. Technical & Play Policy Dependencies
- **Core Stack:** Kotlin 2.x, Jetpack Compose (Material 3 + custom drag-and-drop timeline Canvas), Room, DataStore, Hilt, `CalendarContract` (`CalendarProvider` read/write strictly opt-in behind runtime permission), `WorkManager` + `AlarmManager` (`SCHEDULE_EXACT_ALARM` onboarding + `POST_NOTIFICATIONS`), Jetpack Glance widgets, ongoing Focus Timer foreground notification.
- **Algorithm QA Gate:** Thoroughly unit-test the local interval-packing scheduler across timezones, all-day events, locked blocks, buffer minutes, priority weights, and undo rollback snapshots!
- **Play Policy Compliance:** Clean utility surface—no background location, no AccessibilityService, no medical/clinical claims, pure Kotlin/AndroidX 16KB-safe.

## 2. Phased Roadmap
1. **Phase 1 (Core Planner & Deterministic Rescheduler — 5 Weeks):** Room schema, Drag-and-Drop Day Timeline, Tasks + Subtasks, Habit Tracker, Pomodoro Focus Timer, Rule-Based "Rebalance Day" Preview/Undo engine, Unit Tests.
2. **Phase 2 (Adaptation Intelligence & Widgets — 3 Weeks):** Overbooking detector, Energy-level filter, Routine Recovery mode, `CalendarProvider` conflict overlay, Glance Today widget, Drive SAF backup, Play Billing Pro.
