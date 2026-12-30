# FEATURES.md: Dayshift

> Feature plan · Dec 29, 2026 · Status: **Owner: all features go into the app, none are left out**
> Based on: `RESEARCH.md`, `MARKET_GAPS.md`, `NEW_FEATURES.md`.

## 0. Owner rules
- Every feature is **free**. There is never a paywall on a feature.
- **V1:** all features. No ads, no paywall, and no setup, SDK, setting or empty space for them.
- **V2:** ads, and a paywall that only removes ads. Details are decided later.
- Insights history is free, however old it is.

## 1. Positioning
**One line:** A daily planner that tells you whether today fits, and gives you a new plan in one tap when the day changes.

**Where we win:** everything is free (recurring, calendar, widget, replan) · Replan with a preview · Take the day off, Start with my alarm, Something came up · reminders you can trust · no account.

**What we do not claim:** "works offline", "never miss a task", "best for ADHD", "free forever".

## 2. V1: all features, and where each one is
In the order of the app flow. 🆕 = from `NEW_FEATURES.md`, with its number. File = number of the file in `features/`.

| Feature | File | On the board |
|---|---|---|
| **A. Start** | | |
| Splash, privacy with one checkbox | 01 | StartApp |
| First day: hours, tasks, Replan | 02 | FirstDay |
| **B. Today** | | |
| Timeline: tasks, events, breaks, free time | 03 | DayHome |
| Day fit: free, too much, to place | 03, `LOGIC.md` §6 | DayHome, DayHome-Full |
| Up next: fits before the next event | 03, `LOGIC.md` §13 | DayHome |
| Energy: Low, Normal, High | 03, 04 | DayHome-Energy |
| Needs a new time, never "overdue" | 03 | DayHome-Full |
| Morning check, evening check | 04 | DayCheck |
| 🆕 2 Start with my alarm | 04 | DayCheck-Options |
| 🆕 13 Free gap finder | 03 | DayHome-Gap |
| 🆕 10 Get ready and travel, leave time | 03, `LOGIC.md` §12 | DayHome-GetReady, DayHome-Leave |
| 🆕 15 Plan and real day | 14 | LookBack-Day |
| **C. Replan** | | |
| One-tap plan, preview, change a time, lock, Apply, Undo | 03, `LOGIC.md` §7 | DayHome-Plan, DayHome-PickTime |
| Lighter day | 03, `LOGIC.md` §10 | DayHome-Light |
| Split a long task | 03, `LOGIC.md` §9 | DayHome-Split, DayHome-Parts |
| After 3 moves: is it too much? | 03 | DayHome-Moved |
| 🆕 1 Take the day off | 03 | DayHome-DayOff |
| 🆕 3 Something came up | 03 | DayHome-CameUp |
| 🆕 5 What gives? | 03, `LOGIC.md` §11 | DayHome-Gives |
| 🆕 6 See the other day too | 03 | DayHome-Plan |
| 🆕 8 Small jobs block | 03, `LOGIC.md` §8 | DayHome-SmallJobs |
| 🆕 11 Tell them I'm late | 03 | DayHome-Late |
| 🆕 22 Shift everything | 03 | DayHome-Shift |
| **D. Focus** | | |
| Timer from a task, or 15, 25, 50 m, or no end. Pause, +5 m, breaks | 05 | FocusTime |
| End alert with the screen off, ongoing notification | 05, 15 | FocusNote |
| Focus goal, history of today | 05 | FocusTime-Goal |
| 🆕 14 Learns your time | 05, 14 | FocusTime-Done, LookBack |
| 🆕 16 Quiet focus | 05 | FocusTime-Quiet |
| **E. Habits and routines** | | |
| Chosen days, amounts (8 glasses), history | 06 | HabitHome |
| A gentle count of weeks, skip days | 06 | HabitHome-One |
| Routines step by step, short version | 06 | HabitHome-Routine, -Run, -Short |
| **F. Calendar** | | |
| Day, 3 days, week, month. Move by dragging | 07 | CalendarHome |
| Read the phone calendar, write tasks back if wanted | 07 | CalendarHome-Calendars |
| All-day events, time zones, repeating blocks | 07, `LOGIC.md` §2, 11 | CalendarHome-Holiday |
| Day templates | 07 | CalendarHome-Templates |
| 🆕 21 Copy a day | 07 | CalendarHome-Copy |
| 🆕 12 When am I free? | 07 | CalendarHome-Free |
| 🆕 25 Plan your week | 08 | WeekPlan |
| **G. Tasks** | | |
| Quick add: name, time, due date, and where it fits | 03, 07, 10 | DayHome-Add, TaskList-Add |
| Add by typing: "Call mom tomorrow 5pm 15m" | 11 | TaskEdit-Typed |
| Flexible or fixed time, work or personal hours, priority, energy | 11 | TaskEdit, TaskEdit-More |
| Notes, steps, photo or file | 11 | TaskEdit-Steps |
| Repeat: daily, weekdays, weekly, every 2 weeks, monthly, after done | 11 | TaskEdit-Repeat, -After |
| Projects, tags, own lists | 10, 11, 12 | TaskList-Projects, ReadyLists-Own |
| Waiting (inbox), Planned (upcoming), Done, Archive, Search | 10 | TaskList |
| Duplicate, select many, paste a list, share menu | 10, 13 | TaskList-Select, -Paste |
| Board and priority grid | 10 | TaskList-Board, -Grid |
| 🆕 4 Runs by itself | 11 | TaskEdit-RunsItself |
| 🆕 7 Good until | 11 | TaskEdit-More |
| 🆕 9 Start by date ("Last day it still fits") | 11 | TaskEdit-Due |
| 🆕 18 One-tap action | 10, 11 | TaskList-Link, TaskEdit-Call |
| 🆕 19 Voice add | 11 | TaskEdit |
| 🆕 20 Scan a list | 10 | TaskList-Scanned |
| 🆕 26 From another app | 13 | BringTasks |
| 🆕 27 Life admin lists | 12 | ReadyLists |
| **H. Insights** | | |
| Weekly look back: done, moved | 14 | LookBack |
| Plan and real time, time by project, habits | 14 | LookBack-Time, -Project, -Habit |
| Full history, however old | 14 | LookBack-Year |
| **I. Reminders** | | |
| Tasks, events, habits, routines. Snooze, quiet hours | 15 | ReminderHome |
| Check, test, set again after a restart | 15 | ReminderHome-Sent, -Why |
| 🆕 17 Say it out loud | 11, 15 | TaskEdit-Reminder |
| **J. Without opening the app** | | |
| Widgets Up next, Today, Add. Tile, shortcuts | 16 | WidgetHome |
| **K. Settings and data** | | |
| Hours for each day, breaks, work days, 🆕 24 Rotating hours | 09 | WorkHours |
| Space between tasks, length of new tasks, long tasks in the morning | 17 | SettingsHome-Tasks, -Long |
| Week start | From the phone | |
| Backup file, automatic backup, restore | 17 | SettingsHome-Data |
| Import from Microsoft To Do | 13, once its format is known | BringTasks |
| Share a day or a list as text or an image | 03, 10 | DayHome-Share, TaskList-Share |

## 3. Order for building V1

Nothing is left out, this is only the order: `BUILD_PLAN.md` §2.

**Risk:** V1 is now large, and too many features will fill up Today. Rule: Today shows only the timeline, Day fit, Up next and Replan. Everything else opens in its own place, when it is needed.

## 3b. What is left
**In the design: nothing from §2**, with these exceptions, all decided:

| What | Why |
|---|---|
| Dark theme | The option is in Settings. The colors are set up in the code later (owner) |
| A written reason for every move in the preview | The preview shows the old and the new time. The reason itself is not written on the screen |
| Lock screen glance (#23) | Not on every phone, and it would show task names. Left out with the widget rule (owner: only what needs no extra permission) |
| Tablet, foldable, watch | Phones only for now (owner) |

**From the owner:** app name, support email address, web addresses of the Privacy Policy and the Terms.

## 4. V2
- Ads, and a "Remove ads" payment. Nothing else.
- Decided at that time: which screens, which network, consent, price. No work on this now.

## 5. Decisions

| # | Question | Status |
|---|---|---|
| 1 | Which features | ✅ All of them (owner, Dec 29, 2026) |
| 2 | Paywall | ✅ Only for ads, in V2 (owner, Dec 29, 2026) |
| 3 | Cloud sync, AI, team, location | The design has the versions without a server, `NEW_FEATURES.md` §3 |
| 4 | Replan runs by itself or asks first | The design always shows a preview |
| 5 | Replan on weekends | The design plans only on days with work hours. Personal tasks can go on rest days |
| 6 | App name | The owner sets it himself. Dayshift is a working name and already on the App Store |
| 7 | Features #24 to #27 | ✅ All four are in (owner, Dec 29, 2026) |
| 8 | Insights history older than 1 year | ✅ Free (owner, Dec 29, 2026) |
| 9 | Devices and look | ✅ Android phones only, portrait only, light theme only in the design. The Theme option stays in Settings, and dark is made in the code later. No tablet, foldable or watch (owner, Dec 29, 2026) |
