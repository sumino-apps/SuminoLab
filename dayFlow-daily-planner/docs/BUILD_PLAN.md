# BUILD_PLAN.md: how to build it

> Order, structure, permissions and tests. No code. The structure is a suggestion for Kotlin and Compose. If the owner already set up something else in Android Studio, use that.

## 1. Structure

| Module | Holds | May use |
|---|---|---|
| `app` | The one activity, navigation, Hilt setup, splash | everything |
| `core:model` | Plain data classes and enums | nothing |
| `core:planner` | The engine of `LOGIC.md`. **Pure Kotlin, no Android** | `core:model` |
| `core:data` | Repositories, settings, calendar reader, backup | `core:database`, `core:model` |
| `core:database` | Room | `core:model` |
| `core:ui` | Theme and the shared parts of `UI_KIT.md` | `core:model` |
| `core:reminders` | Alarms, notifications, channels, receivers | `core:data`, `core:planner` |
| `feature:start`, `today`, `daycheck`, `focus`, `habits`, `calendar`, `weekplan`, `hours`, `tasks`, `editor`, `lists`, `transfer`, `insights`, `reminders`, `settings` | One module for each feature file | `core:*`, never another feature |
| `widget` | Glance widgets, tile, shortcuts | `core:data`, `core:planner` |

One developer may start with fewer modules. Two things are not negotiable: the planner stays free of Android, and features do not know each other.

**Inside a feature:** `Route` (gets the ViewModel) → `Screen` (state in, events out, can be previewed) → parts. One `UiState`, one sealed type for events, one for the open sheet. The ViewModel calls use cases, use cases call the planner and repositories.

**Flow of data:** Room and the calendar → repositories as `Flow` → use case adds the plan → `UiState` → screen. Back: event → use case → one transaction → everything updates by itself. Widgets and alarms listen to the same data.

**Clock:** now, today and the time zone come from one injected clock. Never call the system time inside logic, or nothing can be tested.

## 2. Order

After every phase the app can be installed and used.

| Phase | Build | Files | Done when |
|---|---|---|---|
| **0 Base** | Modules, theme, shared parts, navigation with four empty tabs, Room with the first tables, clock, string resources, debug menu with sample data (the day of the boards) | `UI_KIT.md`, `DATA_MODEL.md`, `INTERACTIONS.md` | The sample day can be loaded with one tap |
| **1 Engine** | `core:planner`: gaps, fit, Replan, shift, lighter, day off, parts, small jobs, lead time, Up next | `LOGIC.md` | All tests of `LOGIC.md` §19 pass, the worked example too |
| **2 Today** | The page, sheets, preview, Undo, New task sheet | 03 | Works with sample data and own tasks |
| **3 Tasks and editor** | Tabs, Find times, editor, text parser, repeat, projects, tags | 10, 11 | A week can be planned with it |
| **4 Start and hours** | Splash, privacy, onboarding, Hours with rotating shifts | 01, 02, 09 | A new user gets from the icon to a planned day |
| **5 Reminders** | Alarms, notifications, permission questions, Reminders page, Morning and evening | 15, 04 | Rings on time on three brands of phones |
| **6 Calendar** | Phone calendar, day, month, grid with drag, templates, Plan your week | 07, 08 | Replan goes around real events |
| **7 Focus** | Session, timer page, notification, learned length | 05 | Right after a restart |
| **8 Habits** | Habits, routines, running a routine | 06 | |
| **9 Insights** | Daily summary, chart, suggestions, Sunday reminder | 14 | |
| **10 Outside the app** | Widgets, tile, shortcuts, share target | 16 | |
| **11 More ways in** | Ready-made lists, import, scan, voice | 12, 13, 10, 11 | |
| **12 Data and settings** | Settings, backup, restore, feedback, About, updates | 17 | A backup moves to another phone |
| **13 Release** | Performance, TalkBack, texts, store, dark theme if wanted | all | §6 |

If there is little time: phases 0 to 6 are the core of the app. But the owner decided that version 1 ships with **all** features.

Settings rows appear in the phase that builds what they open. A row never leads to nothing.

## 3. Permissions

| Permission | For | Asked | Without it |
|---|---|---|---|
| `POST_NOTIFICATIONS` (Android 13+) | Reminders, Focus, morning and evening | At the first reminder, at most twice | Everything is saved, nothing rings |
| `SCHEDULE_EXACT_ALARM` (Android 12+, off by default from 14) | Reminders on the minute, end of the timer | Once, after notifications were allowed | Up to 10 m or more late, and the app says so |
| `READ_CALENDAR` | Show events and plan around them | When "Show events" is tapped, at most twice | Tasks and breaks only |
| `WRITE_CALENDAR` | "Show my tasks in other calendars" | When the switch is turned on | The switch stays off |
| `ACCESS_NOTIFICATION_POLICY` (settings page) | Quiet phone in Focus | When the switch is turned on | The timer works, the phone is not silent |
| `RECEIVE_BOOT_COMPLETED` | Set alarms again after a restart | Never asked | |

**Not used:** microphone, camera, storage, contacts, location, phone, foreground service, `USE_EXACT_ALARM`, full-screen intents, ignoring battery optimization. Voice, camera, photos, files, calls, maps and email go through other apps or Android's own pickers.

Check the Play rules for exact alarms and the Data safety form before the first upload. They change.

## 4. Libraries
AndroidX and Material 3 for everything they can do. In addition only what was checked in `LIBRARIES.md`: kizitonwose Calendar (month, week strip, heat map), Vico (one bar chart), Reorderable (order of steps), ML Kit text recognition (scan), Google's licenses plugin, Play in-app updates and review. Add nothing else without a reason in writing.

## 5. Tests

| Kind | What |
|---|---|
| Unit, random data | The engine, text parser, list parser, pattern of shifts, kept-up weeks, focus times, reminders, CSV reader. This is where the mistakes are |
| Unit | Every ViewModel: each event leads to the right state, each action has its Undo |
| Database | Migrations, transactions, restore of a backup |
| Compose UI | One test for each row of "Every tap" in the feature files |
| Screenshot | The main boards of each feature, at 100% and 200% font, small phone (360 × 640) and large phone |
| By hand | Reminders with the screen off, restart, new time zone, clock change, no space left, battery savers of three brands |

## 6. Ready for release
- [ ] "Done when" of all 17 feature files is true.
- [ ] No row of `FEATURES.md` is missing.
- [ ] Every screen works with TalkBack, 200% font and animations off.
- [ ] Every permission denied: the app still makes sense.
- [ ] Cold start under one second on a mid-range phone ◆, a baseline profile is in the build, scrolling Today drops no frames.
- [ ] R8 on, tested with the release build: backup, import and widgets too.
- [ ] No text in the code, no name of another app, no promise that cannot be proven.
- [ ] No network request except the store, web pages and the download of the scan model. If a crash reporter is added, the privacy policy and the Data safety form are changed first.
- [ ] Android 7, 10, 13, 14 and the newest version were tested.

## 7. Traps
| Trap | Do this |
|---|---|
| Free time worked out in the UI | Only the engine does it. Widget, notification and page must show the same number |
| A preview saved "for a moment" in Room | Keep it in memory |
| Counting seconds with a running loop | Save when it started, work out the rest |
| Repeating tasks created for a year | One open copy at a time |
| `LocalDate` made from milliseconds | Use `java.time` with the zone of the phone |
| Red for something that did not happen | It "needs a new time", with an outline |
| Up next and + placed in the FAB slot | One row in `bottomBar` |
| Asking for all permissions at the start | Each one where it is needed |
| Copying HTML from the boards | Read `features/` and `screens/`, build with Compose |
