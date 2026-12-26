# MVP Plan — DayFlow (Android)

Checked: Dec 26, 2026.

The MVP is one daily loop: plan the day, see if it fits, replan in one tap when it doesn't. Habits, routines, projects and sync wait until people use that loop.

**Promise:** "Your day changed? Tap Replan." No red overdue counter, ever. Unfinished tasks get a new suggested slot instead.

## 1. MVP features (build order)

1. **Quick add:** title, duration, priority, deadline, and "fixed time" or "flexible".
2. **Today timeline:** flexible tasks plus read-only device calendar events, free time shown in the gaps.
3. **Overbooked warning:** "You planned 7 h but have 4 h free", with a suggestion of what to move.
4. **Replan:** one button and an evening prompt. Proposes new slots for unfinished tasks, with preview, lock and undo.
5. **Next best task card:** one task that fits the time you have now, by deadline and priority.
6. **Energy toggle:** low, normal or high. Low energy shows short and easy tasks first.
7. **Focus timer linked to a task:** records actual time, which later powers estimate vs actual insights.
8. **Reminders and basic recurring tasks**, with the exact-alarm permission flow.
9. **One Glance widget:** next task and a Replan button.
10. **Paywall** after onboarding (see `REVENUE_MODEL.md`).

## 2. Feature list MVP vs suggested MVP

| Item | Feature list MVP (section 12) | Suggested MVP | Why |
|---|---|---|---|
| Task list | Yes | Yes | Base of the app |
| Calendar | Yes | Yes, day view + read-only device events | Replan needs a timeline |
| Reminders | Yes | Yes, with exact-alarm flow | Reliability is a known complaint |
| Recurring tasks | Yes | Yes, basic (daily/weekly) free | Structured users dislike weekly repeat being Pro only |
| Habit tracker | Yes | **No, move to V1.1** | HabitNow, Me+, TickTick already do it well |
| Focus timer | Yes | Yes, linked to tasks | Gives real time spent |
| Rule-based rescheduling | Yes | Yes, with preview, lock and undo | The core edge |
| Daily review | Yes | Yes, morning prompt + evening review | Builds the daily habit |
| One home-screen widget | Yes | Yes, next task + Replan | |
| Overbooked warning | Not listed | **Add** | Cheap, shows the "realistic day" idea |
| Next best task | Not listed | **Add** | Cheap, strong first-day value |
| Energy toggle | Not listed | **Add (simple)** | Rare feature, easy rule |
| Paywall | Not listed | **Add** | Most purchases happen on day 0 |

## 3. Leave out of the MVP

Habit tracker, morning and evening routines, routine recovery, projects and tags, monthly calendar, attachments, cloud sync, weekly reports. TickTick and HabitNow already do these well, so they add build time without making DayFlow different.

## 4. What will make it stand out

- **Forgiving by design:** "Moved to tomorrow" instead of "Overdue".
- **Android-first and offline:** Structured and Sunsama are weaker on Android.
- **Fair price:** a fraction of Motion's $19–29/month.
- **Fast:** local Room database, no lag on task completion (unlike recent TickTick complaints).
- **A clear audience:** for example "planner for busy days that never go to plan", or ADHD users, a proven, vocal audience (Tiimo, Structured).

## 5. Validate before the full build

Put a simple Play listing or landing page with the Replan promise in front of planner users on Reddit and collect sign-ups.

## 6. Technical risks

- **Exact alarms:** On Android 14+, `SCHEDULE_EXACT_ALARM` is denied by default for new installs. `USE_EXACT_ALARM` is allowed only for calendar and alarm clock apps under Play policy. Ask for the permission with a clear screen (`ACTION_REQUEST_SCHEDULE_EXACT_ALARM`), check `canScheduleExactAlarms()`, and fall back to `setWindow()` (Android Developers).
- **Reminder reliability:** test on Xiaomi, Samsung, Oppo and Vivo battery savers (Any.do users complain about missed reminders).
- **Calendar permission:** `READ_CALENDAR` is optional; explain why before asking.

More detail in `TECH_STACK_AND_PERMISSIONS.md`. Every point of the feature list, with its version, is in `FULL_FEATURE_LIST.md`.
