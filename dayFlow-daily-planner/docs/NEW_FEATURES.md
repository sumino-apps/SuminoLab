# NEW_FEATURES.md: Dayshift

> Dec 29, 2026 · Question: which features do other apps not have, that are easy to add?
> Conditions: no server, no paid API, no large model. Everything on the phone.
> Effort (one developer, estimate): S = a few days, M = 1–3 weeks.
> "Not found" means we did not see it in the apps whose listing, help page and feedback board we read. It is not a guarantee for the whole Play Store.
> This is the research. Some ideas became simpler in the design. What the app really does: `FEATURES.md` and `features/`.

## 0. TL;DR

1. **Strongest pick: "Take the day off".** It is at the top of Tiimo's feedback board (1,208 votes, about 5 years old, still "Planned").
2. **Wake-up sync** has been requested by 779 people for Structured. On Android, reading the phone's next alarm is a one-line API call.
3. Together with these, **"Something came up"** and **"Runs by itself"** bring our Replan closer to real life.
4. All of them use the same scheduler, which we have to build for Replan anyway. That is why they are cheap.
5. **Added by the owner on Dec 29, 2026:** #24 to #27 in §2b. All are in V1 and free.

## 1. New features (not found anywhere)

| # | Feature | What the user gets | How it is built | Evidence | Effort |
|---|---|---|---|---|---|
| 1 | **Take the day off** | Sick or on vacation: one tap spreads today's flexible tasks over the next days, reminders go quiet, and repeating tasks do not become "missed". Fixed things (doctor, meeting) are shown separately so you can check them. Works for a date range too | Replan engine + `paused_days` table | Tiimo: 1,208 votes, Planned. Also requested on Sunsama's board | S |
| 2 | **Start with my alarm** | Set tomorrow's alarm for 8:30 and the morning plan starts at 8:30 by itself. With a preview | `AlarmManager.getNextAlarmClock()` (API 21+). Only alarms set by clock apps. Read it at the evening check and when the app opens | Structured: wake-up time sync 779 votes | S |
| 3 | **Something came up** | Work lands in the middle of the day: press the button, pick 15 / 30 / 60 m or "until now". It becomes a time block and Replan opens for the rest of the day. At the end of the week you see how much time went this way | New block type + Replan | No app found with a one-tap version | S |
| 4 | **Runs by itself** | Laundry, oven, download: 5 m of work, then it runs by itself for 50 m. Another task can go in that time. "Take clothes out" reminder at the end | `hands_on` and `total` minutes on the task. The engine treats only `hands_on` as busy | Structured: overlapping tasks side by side 1,100 votes | M |
| 5 | **What gives?** | Add a task to a full day and the app asks: what should move instead? 2–3 options, one tap | Day fit check + tasks with the latest due dates | Request for an overbooking warning on Akiflow's board | S |
| 6 | **See the other day too** | The Replan preview shows more than today: "Wednesday will be 6 h of 7 h full". Tomorrow's load is not hidden | Load of the target day in the preview | FlowSavvy complaint: tasks move out of sight | S |
| 7 | **Good until** | A task such as "watch the movie" or "sale" quietly goes to "Expired" in Done after its date. No guilt | `expires_at` + daily cleanup | Akiflow: 2 votes. The request exists but it is small | S |
| 8 | **Small jobs block** | Tasks under 10 m are joined into one 30 m block, like a checklist | Grouping rule in Replan | Apps such as Task Batch exist on iPhone, not found in the big Android planners | S |

## 2. Exists somewhere, but paid, iPhone / web only, or in a small app

| # | Feature | Who has it | Our version | Effort |
|---|---|---|---|---|
| 9 | **Start by date** | Leva (web only, students) | "Report due Fri. Start by Wed." Counts back using your free time. "Due by" has 736 votes on Tiimo | S |
| 10 | **Get ready + leave time** | TimeLoop (Pro). Structured request 1,100 votes | Type "20 m ready + 30 m travel" on an event. "Leave at 2:10 PM". Remembered for that place next time. No Maps API | S |
| 11 | **Tell them I'm late** | TimeLoop (Pro) | Android share sheet with a ready message: "Running about 20 min late" | S |
| 12 | **When am I free?** | iPhone and Chrome tools | Copy free slots as text: "Thu 3–5 PM, Fri after 11 AM" | S |
| 13 | **Free gap finder** | Structured: time gap suggestions Planned (179 votes) | Tap a free gap: tasks that fit in that time | S |
| 14 | **Learns your time** | Estimeter (10+ installs), Leva | "Emails usually take 45 m." From focus timer data, on the phone | S |
| 15 | **Plan vs real day** | Story Plan (100+ installs) | Two strips at the end of the day: what you planned, what happened | S |
| 16 | **Quiet focus** | Not checked separately | Start focus and the phone goes to Do Not Disturb. On Android 15+ the app has its own mode (`AutomaticZenRule`). It needs special access, so it is optional | S |
| 17 | **Say it out loud** | TimeTune has voice reminders | "Gym in 10 minutes." Uses the phone's text-to-speech | S |
| 18 | **One-tap action** | Any.do | If a task has a number, address or link: Call / Directions / Open button | S |
| 19 | **Voice add** | Todoist, TickTick | The phone's speech box (`RecognizerIntent`), so the app needs no microphone permission | S |
| 20 | **Scan a list** | Todoist, TimeLoop | Tasks from a printed list or screenshot. ML Kit on the device, ~260 KB (the model downloads the first time). No promise for handwriting | M |
| 21 | **Copy a day** | Structured: Planned on Android (74 votes) | "Make Friday like today" | S |
| 22 | **Shift everything** | Structured, TimeLoop | "Move the rest by 15 m", fixed things stay | S |
| 23 | **Lock screen glance** | A normal widget, which can also appear on the lock screen from Android 16 QPR1+ | The same Glance widget. Option to hide task names | S |

## 2b. Added for Tier 1 users (owner, Dec 29, 2026)

Where all four are: `FEATURES.md`.

| # | Feature | What the user gets | How it is built | Evidence | Effort |
|---|---|---|---|---|---|
| 24 | **Rotating hours** | "4 on, 4 off", days and nights. The plan follows the shift, and sleep after a night is kept free. One day can be changed without touching the pattern | Pattern string + start date, pure Kotlin function `hoursFor(date)` | 14.8% of US workers do not work a normal daytime schedule (BLS). Supershift: 1M+ installs, 4.8★, but it is a shift calendar | S |
| 25 | **Plan your week** | In 5 minutes: pick what is left over, say how full the week should be, see the plan, Apply | The Replan engine with a "spread over the week" mode | "Sunday reset" is a well-known routine in the US | S |
| 26 | **Switching from another app** | Bring tasks from a file, a pasted list or the share menu. Old dates are cleared, so nothing starts out late | CSV, JSON, ICS and text parsers in pure Kotlin | Microsoft To Do closes on June 30, 2027 | S, then M |
| 27 | **Life admin lists** | Ready-made lists such as moving or tax time. Set the date and each task gets its own due date | JSON file in the app, days before the date for each task | My idea, demand not measured | S |

## 3. Server features, without a server

The owner does not want to drop any feature, and does not want heavy setup. So:

| Feature | Heavy version (no) | Our version |
|---|---|---|
| Cloud sync | Account + server | Android Auto Backup (in the user's Google account, up to 25 MB, restored on a new phone) + a backup file in any folder. Two phones will **not** sync live |
| AI planner | Paid API | Type "Call mom tomorrow 5pm 15m" and rules understand it. No chat |
| Sharing / team | Accounts + server | Share a day or list as text or an image |
| Location reminders | Background location + Play declaration and video | #10 Get ready + leave time, and a place name on the task |

## 4. Where to start

Order: what comes for free with the Replan engine goes first.

1. With the engine: 6 See the other day, 22 Shift everything, 3 Something came up, 1 Take the day off
2. With the task form: 7 Good until, 4 Runs by itself, 9 Start by date, 5 What gives?
3. With Today: 2 Start with my alarm, 13 Free gap finder, 10 Get ready + leave time
4. With hours and calendar: 24 Rotating hours, 25 Plan your week
5. With Focus: 14 Learns your time, 15 Plan vs real day, 16 Quiet focus
6. Before launch: 26 Switching from another app, 27 Life admin lists
7. The other small ones: 8, 11, 12, 17, 18, 19, 20, 21, 23

**3 worth leading with in the store listing:** Take the day off · Start with my alarm · Something came up. They make sense in one line and show well in a screenshot.

## 5. Keep in mind

- `getNextAlarmClock()` can also return alarms from other apps. So always ask "Start at 8:30 AM?" and never change it by itself.
- Do Not Disturb access is given on a settings screen. If the user says no, the focus timer still works.
- Votes are from the day we read the page (Oct–Dec 2026). Two Structured pages showed slightly different counts.
- These boards may have more iPhone users. Check Android demand after launch.
- In #27, tax forms and dates are for the US. Show that list only in the US, or change it for each country.

## Sources
[Tiimo board](https://tiimo.nolt.io/) · [Tiimo: vacation mode](https://tiimo.nolt.io/5) · [Structured feedback](https://structured.featurebase.app/) · [Structured roadmap](https://feedback.structured.app/roadmap) · [Structured: wake-up time](https://feedback.structured.app/p/set-a-wake-up-time-based-on-an-existing-event) · [Sunsama: vacation mode](https://roadmap.sunsama.com/improvements/p/vacation-holiday-ooo-sick-leave-mode) · [Akiflow: auto delete](https://akiflow.featurebase.app/p/automatically-delete-task-if-not-done-within-a-time-period) · [Akiflow: over-scheduling warning](https://akiflow.featurebase.app/p/warning-during-morning-ritual-of-over-scheduling) · [TimeLoop: running late](https://trytimeloop.com/features/running-late-replan) · [TimeLoop: pricing](https://trytimeloop.com/pricing) · [Leva](https://getleva.app/) · [Story Plan](https://play.google.com/store/apps/details?id=com.storyplan.app&hl=en_US) · [Estimeter](https://play.google.com/store/apps/details?id=com.estimeter.app) · [Any.do action icons](https://support.any.do/en/articles/8637125-action-icons-in-any-do) · [Task Batch](https://apps.apple.com/py/app/task-batch/id6751677671) · [MyFreeTime](https://apps.apple.com/us/app/id6448658964)

**For §2b:** [BLS, work schedules](https://www.bls.gov/news.release/flex2.t07.htm) · [Supershift](https://play.google.com/store/apps/details?id=app.supershift&hl=en_US) · [Microsoft To Do closing](https://thetechhacker.com/2026/11/23/microsoft-to-do-shutting-down-export-alternatives/)

**Android:** [AlarmManager](https://developer.android.com/reference/android/app/AlarmManager) · [AutomaticZenRule](https://developer.android.com/reference/android/app/AutomaticZenRule) · [Android 15 DND change](https://developer.android.com/about/versions/15/behavior-changes-15?hl=en) · [Auto Backup](https://developer.android.com/identity/data/autobackup) · [ML Kit text recognition](https://developers.google.com/ml-kit/vision/text-recognition/v2/android) · [Lock screen widgets](https://android-developers.googleblog.com/2025/03/widgets-on-lock-screen-faq.html) · [Background location policy](https://support.google.com/googleplay/android-developer/answer/9799150?hl=en)
