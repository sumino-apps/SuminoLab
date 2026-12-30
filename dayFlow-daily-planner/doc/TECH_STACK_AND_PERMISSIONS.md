# Tech Stack and Permissions — DayFlow (Android)

Reviews section 11 of the feature list and lists the Android risks found in research. Exact-alarm facts come from Android Developers (see `SOURCES.md`); other platform notes are from general Android knowledge and should be checked against the docs while building.

## 1. Suggested stack (from the feature list) with review

| Area | Feature list | Verdict | Notes |
|---|---|---|---|
| UI and architecture | Jetpack Compose, Kotlin, MVVM | Keep | Material 3, edge-to-edge, dark mode, large fonts |
| Storage | Room, DataStore | Keep | Room for tasks/events/sessions; DataStore for settings like working hours. A fast local database answers the TickTick "lag" complaint |
| Dependency injection | Hilt | Keep | |
| Calendar | Calendar Provider with user permission | Keep, read-only in MVP | Needs `READ_CALENDAR`; ask only when the user turns it on. Writing events back (`WRITE_CALENDAR`) is V2 |
| Scheduling | Rule-based planner, WorkManager; AlarmManager where appropriate | Keep, with care | Reminders at a set time need `AlarmManager`. WorkManager is for background jobs (periodic minimum is 15 minutes), not for exact reminder times |
| Widgets | Glance | Keep | One widget in MVP: next task + Replan button. Refresh it from the app after every change |
| Timer | Lifecycle-aware timer and notification | Keep, choose the notification approach early | See section 3 |
| Monetization | AdMob, Google Play Billing | Keep Billing; AdMob optional | If AdMob is used, add the consent form for EEA/UK users. No ads on Today or Focus |

Extra pieces to add:
- **Boot receiver** (`RECEIVE_BOOT_COMPLETED`): alarms are cleared when the phone restarts, so re-set them on boot. Also re-set them when the time or time zone changes.
- **java.time** for dates; store instants in UTC plus the zone id (time zone support from section 2).
- **Backup:** Android Auto Backup + optional Google Drive SAF export can cover the Room database until optional sync (Pro, V2) is built.
- **R8:** keep rules for anything using reflection or serialization (for example a JSON export/backup).

## 2. Exact alarms (most important risk)

From Android Developers:
- On Android 14+, `SCHEDULE_EXACT_ALARM` is **denied by default** for new installs of apps targeting Android 13+. Apps restored from backup stay denied.
- Without it, `setExact()`, `setExactAndAllowWhileIdle()` and `setAlarmClock()` throw a `SecurityException`.
- `USE_EXACT_ALARM` (granted at install) is allowed **only for calendar and alarm clock apps** under Play policy. A planner may not qualify, so plan for `SCHEDULE_EXACT_ALARM`.

What DayFlow should do:
1. Declare `SCHEDULE_EXACT_ALARM`.
2. Call `canScheduleExactAlarms()` before every exact alarm.
3. If not allowed, show a clear screen ("Allow exact reminders so tasks remind you on time") and open `ACTION_REQUEST_SCHEDULE_EXACT_ALARM`.
4. Listen for `ACTION_SCHEDULE_EXACT_ALARM_PERMISSION_STATE_CHANGED` and re-check in `onResume()`.
5. If the user says no, fall back to `setWindow()` (minimum 10-minute window) and say reminders may be a little late.
6. Test with **Settings > Apps > Special app access > Alarms & reminders** turned off.

## 3. Focus timer notification

The feature list asks for an ongoing notification. Two ways:
- **Ongoing notification with a countdown chronometer** plus an alarm at the end time. No foreground service needed, so no service-type declaration. Simple and battery friendly.
- **Foreground service.** On Android 14+ every foreground service needs a declared type, and a focus timer doesn't fit most types well. Check the Play policy before choosing this.

Suggestion: start with the first way.

## 4. Permissions by Android version

| Android version | What changes for DayFlow |
|---|---|
| Android 8–11 (API 26–30) | Notifications on by default. Exact alarms need no permission |
| Android 12 (API 31–32) | `SCHEDULE_EXACT_ALARM` must be declared; user can turn it off under Alarms & reminders |
| Android 13 (API 33) | `POST_NOTIFICATIONS` becomes a runtime permission: ask on first reminder, with a clear reason. `USE_EXACT_ALARM` added (calendar and alarm apps only) |
| Android 14 (API 34) | `SCHEDULE_EXACT_ALARM` denied by default for new installs (section 2). Foreground services need a type |
| Android 15 (API 35) | Edge-to-edge is enforced for apps targeting API 35: handle insets on every screen |
| Android 16 (API 36) | On large screens, apps targeting API 36 can't lock orientation or stop resizing: test tablet and foldable layouts |

Every permission screen should cover three cases: granted, denied, and denied permanently (link to Settings).

## 5. Other technical risks

- **OEM battery savers** (Xiaomi, Samsung, Oppo, Vivo) can delay or kill reminders. Test on these phones and add a short "keep reminders working" help screen. Any.do users complain about missed reminders, so this matters.
- **Calendar data:** device calendars can be large; read only the visible days, off the main thread.
- **Replan engine:** keep it pure Kotlin (no Android classes) so it is easy to test and can't freeze the UI; run it on `Dispatchers.Default`.
