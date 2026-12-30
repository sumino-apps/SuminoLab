# START_HERE.md

> The one file to read first, for people and for any AI (Claude, Gemini, ChatGPT or another one). After it you know what the app is, how it works, and where every detail is written. Nothing has to be explained again.
> Status: Dec 29, 2026. The UI is finished on the canvas, all 17 features. No app code exists yet.

## 1. The app in one minute
**Dayshift** (working name) is a daily planner for Android phones. Most planners are lists: they tell you what you did not do. This one shows the day as a column of blocks and answers one question at the top: **does it fit?** "1 h 50 m free" or "1 h too much".

When the day changes, because a call came in or a task took longer, the user taps **Replan**. The blocks move to new places on the same screen. Nothing is saved before Apply, and Undo brings everything back. There is never a red list of things that are overdue.

Everything else is built around this loop:

```text
Plan the day  →  See if it fits  →  Focus on one block  →  The day changes  →  Replan  →  back to the day
```

**For whom:** people in the US and other Tier 1 countries whose day changes while it runs: office and shift workers, students, freelancers, people who think in pictures.
**Price:** every feature is free. Version 1 has no ads, no paywall, no account, no server. Version 2 adds ads and one payment that removes them. There is nothing to prepare for that now.
**Device:** Android phone, portrait, light theme, from Android 7 (minSdk 24).

## 2. The whole app on one page

| # | Feature | What the user gets | File |
|---|---|---|---|
| 1 | Splash and privacy | Three true facts and one checkbox | `features/01-splash-and-privacy.md` |
| 2 | Onboarding | Builds the real first day, sees Replan work once | `features/02-onboarding.md` |
| 3 | **Today** | The day as blocks, Replan, Change my day, Up next | `features/03-today.md` |
| 4 | Morning and evening | One look in the morning, one tap in the evening | `features/04-morning-and-evening.md` |
| 5 | Focus | The block of the task is the timer | `features/05-focus.md` |
| 6 | Habits and routines | Seven small blocks a week, routines step by step | `features/06-habits-and-routines.md` |
| 7 | Calendar | How full each day is, phone calendar, drag to move | `features/07-calendar.md` |
| 8 | Plan your week | Three things first, the week builds itself | `features/08-plan-your-week.md` |
| 9 | Hours | Work hours, breaks, rotating day and night shifts | `features/09-hours.md` |
| 10 | Tasks | Waiting, Planned, Done. Find times, projects, search | `features/10-tasks.md` |
| 11 | Task editor | Type "Call mom tomorrow 5pm 15m", see where it lands | `features/11-task-editor.md` |
| 12 | Ready-made lists | Moving, tax time, trip: tasks counted back from a date | `features/12-ready-made-lists.md` |
| 13 | From another app | Import a file or a list | `features/13-from-another-app.md` |
| 14 | Insights | How the week went, and at most two suggestions | `features/14-insights.md` |
| 15 | Reminders and permissions | Proof that reminders ring, honest questions | `features/15-reminders-and-permissions.md` |
| 16 | Widgets, shortcuts, tile | The day on the home screen | `features/16-widgets.md` |
| 17 | Settings, Your data, Feedback, About | Values at a glance, backup and restore | `features/17-settings.md` |

**Four tabs:** Today, Calendar, Tasks, Insights. Focus, Habits and Settings open from Today > ⋮. The map with all ways in and out: `APP_FLOW.md`.

## 3. A day with the app
1. **8:00 AM** A notification: "Today fits, 2 h free". The user looks at the day in small and taps Start the day.
2. **10:40** Today says "1 h 50 m free. 4 tasks left today." The card at the bottom says "Up next: Call the bank, fits before 1:00 PM". One tap on ▶ starts it.
3. **11:15** The report runs in Focus. The block gets emptier. "Ends 12:45 PM, 15 m before Lunch."
4. **12:30 PM** The boss puts "Client review" into the calendar for 3:30. Now Today says "1 h too much. 4 tasks need a new time." Replan shows the new plan: two tasks today, two tomorrow. Apply.
5. **1:40 PM** "Leave at 1:40 PM" stands before the doctor visit, with travel time.
6. **8:30 PM** "2 tasks are left. There is room for both tomorrow." One tap in the notification, done.
7. **Sunday** Insights: "You finished 11 of 12 tasks. Emails take longer than planned." One tap plans 45 m for them from now on. Then Plan your week.

## 4. Words with a fixed meaning

| Word | Meaning |
|---|---|
| Block | Anything with a start and a length in the day |
| Task | Something to do. It can move, unless it is locked or has a set time |
| Event | From the phone's calendar. Read only, never moved |
| Break | Lunch and others. Nothing is planned in it |
| Waiting | A task without a time yet. Older notes call it Inbox |
| Needs a new time | Its time has passed, or something is on top of it. Never "overdue" |
| Replan | The new plan for tasks that need a new time |
| New plan (preview) | A plan that is only shown, not saved |
| Lock | "Replan won't move it" |
| Free gap | Free time between two blocks, shown from 30 m |
| Up next | What fits before the next event or break |
| Came up | Time lost to a surprise. Counted in Insights |
| Kept up | A week of a habit with at most one missed day |

## 5. How the docs work

| Folder or file | What it answers | Read it |
|---|---|---|
| `AGENTS.md` | Short rules for coding agents. Goes into the root of the Android project | Always loaded |
| `features/` (17 files) | What a feature does, step by step, every tap, logic, texts, conditions, tests | Before building it |
| `screens/` (17 files) | What exactly is on each of the 284 boards: text, icon, color, size, position | While building it |
| `LOGIC.md` | The planning engine and shared rules, with a worked example | Before Today, Calendar, Tasks |
| `DATA_MODEL.md` | Entities, fields, defaults, settings, backup | Before the database |
| `UI_KIT.md` | Parts every screen shares, colors, type, texts, motion, TalkBack | Before the first screen |
| `INTERACTIONS.md` | Page, sheet, dialog or menu. Back. Undo. Ways in from outside | Before navigation |
| `BUILD_PLAN.md` | Modules, order, permissions, tests, release | Before the first line of code |
| `APP_FLOW.md` | The map of all pages | To see the connections |
| `FEATURES.md` | The list of all promised features, and where each one is | To check that nothing is missing |
| `COLOR_RULES.md` | Which color for what | When a color is not clear |
| `LIBRARIES.md` | Open source libraries that were checked | Before adding a dependency |
| `CLAUDE.md` | All decisions of the owner with dates | When you wonder why |
| `SCREEN_CONCEPTS.md`, `RESEARCH.md`, `MARKET_GAPS.md`, `NEW_FEATURES.md`, `TIER1_PLAN.md` | Background: research and reasons | Only if needed |

**What wins if two files differ:** behavior and texts: `features/` > `LOGIC.md` > `INTERACTIONS.md` > `screens/`. Design tokens: the code of the owner > `UI_KIT.md`. Decisions of the owner in `CLAUDE.md` win over everything.

**◆** marks a default that no screen shows. It was set while writing these docs so that no question stays open. It never contradicts a screen. The owner may change it.

**Sample data:** screens always show Tuesday, December 29, 2026, mostly 10:40 AM, with the same few tasks. These are examples, not defaults of the app.

**On hold:** the project also holds an older design of the app (board names such as `Today-*`, `V2Today*`, `Old-*`, `Set-*`). It is not part of this app. The exact list is in `screens/README.md`.

## 6. What makes this app what it is
1. **The day is the screen.** One idea, blocks, everywhere: today, focus, habits, shifts, widgets.
2. **Every page answers one question** with its headline, in plain words and real numbers.
3. **Show, then save.** A change of the plan is always a preview first.
4. **Never blame.** Missed, late and overdue do not exist. A task "needs a new time".
5. **The user has the last word.** The app suggests, says what it costs, and does not stop anyone.
6. **One tap for the usual case,** more only for those who look for it.
7. **Ask late, ask honestly.** Permissions only when they are needed, with "no" as a full answer.
8. **Stock Material 3.** Nothing that a user has to learn.

## 7. What the owner does himself
The app name, the support email address, the web addresses of the privacy policy and the terms, the design system in code, the icon files, the store page. Until then the code uses one resource for each of them with a clear placeholder. Do not ask about them.

## 8. Prompts that work
Copy one of these into the AI you use. The folder `docs/` has to be in the project.

**Start the project**
> Read docs/START_HERE.md and docs/BUILD_PLAN.md. Set up the project for phase 0 as described there. Build no feature yet. List what you created and what is left.

**Build one feature**
> Read docs/features/03-today.md, docs/screens/03-today.md, docs/LOGIC.md and docs/UI_KIT.md. Build this feature. First the domain logic with unit tests, then the ViewModel, then the UI in Compose. Use the texts exactly as written. At the end go through "Done when" and tell me what is missing.

**Check one feature**
> Compare the code of this feature with docs/features/05-focus.md. List every tap, condition and text that is missing or different. Do not change anything yet.

**One screen only**
> Build the board "Too full" from docs/screens/03-today.md as a Compose preview, with the parts from docs/UI_KIT.md and sample data.

An AI with a small context window: give it `AGENTS.md`, the one feature file and the one screens file. That is enough for most work.
