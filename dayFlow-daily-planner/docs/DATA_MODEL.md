# DATA_MODEL.md: what the app stores

> Every thing the app saves, with its fields, defaults and rules. No code: the names are suggestions for the Room entities and the DataStore keys.
> **◆** = set while writing this file, not visible on any screen.

## 1. Rules for all data
- Everything is on the phone. No account, no server.
- **Room** holds the content, **DataStore** holds settings and small flags.
- A date is a local date. A start is a minute of the day (0 to 1800, above 1440 only for night shifts). Lengths are minutes. Only things that really are a moment (created, done, session started) are timestamps in UTC.
- Every change that the user sees as one step is one transaction: Apply, Add 93 tasks, Move 2 tasks, Restore.
- The screen never keeps its own copy. It observes the database.
- Migrations are written and tested for every version. Never "destroy and create again".
- Texts of the user are never logged and never sent anywhere.

## 2. Tasks

### Task
| Field | Type | Default | Notes |
|---|---|---|---|
| id | number | | |
| title | text | | 1 to 200 characters ◆ |
| notes | text | empty | Up to 5,000 characters ◆ |
| length | minutes | 30 (Settings) | 5 to 480 |
| placement | FIND, SET, WAIT | FIND | FIND: the app may move it. SET: the user chose the time, fixed. WAIT: no time |
| date | date or none | none | With `start`: both or neither |
| start | minute or none | none | None = "Waiting" |
| locked | yes/no | no | "Lock this time" |
| status | OPEN, DONE, ARCHIVED | OPEN | |
| doneAt | time or none | | For the Done tab and Insights |
| actualLength | minutes or none | | Real time from Focus |
| dueDate | date or none | none | |
| priority | HIGH, MEDIUM, LOW | MEDIUM | |
| energy | LOW, NORMAL, HIGH | NORMAL | |
| hoursKind | WORK, PERSONAL | WORK | Where it may be planned |
| projectId | link or none | none | Deleting a project clears it |
| reminderKind | STANDARD, OWN, OFF | OFF, STANDARD after the first reminder was turned on | STANDARD follows the setting, see `features/15-reminders-and-permissions.md` §6 |
| reminderBefore | minutes | | Only for OWN. 0 = at the start |
| reminderSpoken | yes/no | no | "Say it out loud" |
| handsOn | minutes or none | none | "Runs by itself": only these minutes block the day. Always less than `length` |
| goodUntil | date or none | none | After it the task goes to the Archive |
| repeatId | link or none | none | See Repeat rule |
| partGroup, partIndex, partCount | | none | "Part 1 of 2" |
| jobsGroup | link or none | none | Member of a "small jobs" block |
| moves | number | 0 | Moves by Replan, see `LOGIC.md` §7 |
| importId, listName | | none | Where it came from. For Undo |
| createdAt, updatedAt | time | | |

One table for all tasks. Waiting is `start` = none, not a table of its own.

**With the task:** `TaskStep` (text, done, position) · `Attachment` (kind, file in the app's folder, name, size) · `TaskTag` (task, tag).

| Also | Fields | Rules |
|---|---|---|
| **Project** | name (up to 30), position, archivedAt | Name is unique, capital letters do not count. Start set: Work, Home, Study |
| **Tag** | name | Small letters, spaces become a hyphen, unique. Start set: phone, weekend |
| **SmallJobs** | date, start, title "3 small jobs" | Its length is the sum of its tasks |
| **Repeat rule** | kind: DAILY, WEEKLY, MONTHLY, AFTER_DONE · weekdays · every (1 or 2 weeks) · days after done (1 to 365) · endDate or none | See `features/11-task-editor.md` |
| **TaskMove** | task, fromDate, fromStart, toDate, toStart, at, cause (REPLAN, SHIFT, LIGHTER, DAY_OFF, EVENING, BY_HAND, HOURS) | Written at every move to another date. Insights counts from it |

## 3. The day

| Entity | Fields | Rules |
|---|---|---|
| **WorkSchedule** (one) | mode: SAME, BY_DAY, ROTATING · same start and end · weekdays · start and end for each weekday · pattern as text (`DDNNOOOO`) · pattern start date · start and end of the day and night shift · keep sleep free | `features/09-hours.md` |
| **ScheduleChange** | date, kind DAY, NIGHT, OFF | One day only. Cleared when the pattern changes |
| **BreakRule** | name, start, length, mid-shift yes/no | Default: Lunch, 780, 60 |
| **BreakChange** | date, break, skipped or new start and length | One day only |
| **DayOff** | date, plan before (snapshot) | For "Back to my plan" |
| **LeadBlock** | event, date, get ready, travel, minutes taken from a break | The "Leave at" block |
| **PlaceMemory** | place text, get ready, travel | Filled in next time |
| **CameUp** | date, start, length, name (default "Something came up") | Fixed block, counted in Insights |
| **EventChoice** | event id, plan around yes/no | Default yes |
| **CalendarChoice** | calendar id, shown yes/no | From the phone's calendars |
| **DayTemplate** and items | name; item: title, length, position | Two built in: Work day, Study day. The built-in ones cannot be deleted |
| **DayEnergy** | date, LOW, NORMAL, HIGH | |

**Calendar events are not stored.** They are read from Android for the dates that are visible or planned, and observed for changes. Fields used: title, begin, end, all day, place, room, calendar, color, id.

## 4. Focus, habits, routines

| Entity | Fields | Rules |
|---|---|---|
| **FocusSession** | id · kind TASK, TIMER, ROUTINE · task or routine · state RUNNING, PAUSED, BREAK, BREAK_OVER, DONE, STOPPED · startedAt · pausedAt, pausedTotal · planned · target length (planned + added minutes) · break every, break length, breaks counted from · finishedAt · worked minutes | At most one that is not finished. All times on screen are worked out from these fields |
| **LearnedLength** | title (normalized), minutes, answer KEPT or USED, date | So the question comes only once |
| **Habit** | name · moment MORNING, LUNCH, EVENING, ANY · weekdays · times a day 1 to 20 · reminder yes/no · position · validFrom | Changing the weekdays counts from that day on |
| **HabitLog** | habit, date, count | Unique for habit and date |
| **HabitSkip** | habit, date | Not counted at all |
| **Routine** | name, start, weekdays, reminder | |
| **RoutineStep** | routine, name, length 1 to 120, in short version yes/no, position | |
| **RoutineRun** and steps | routine, date, startedAt, finishedAt; step: planned, real, skipped | |

## 5. The rest

| Entity | Fields |
|---|---|
| **ReminderChange** | what (task, event, habit, routine), id, date, minutes before or off |
| **OwnList** | name, text with one task per line |
| **ImportBatch** | id, file name, time, number of tasks |
| **WeekPlanDraft** ◆ | picked tasks, first three, how full, open days. Only until the app is closed, so `SavedStateHandle` is enough |
| **RecentSearch** ◆ | text, time. The last 5 |
| **DailySummary** | date, minutes done, minutes timed, minutes moved, minutes came up, tasks done, tasks moved, sessions, off or rest. A cache for Insights, can be rebuilt at any time |

## 6. Settings (DataStore)

| Setting | Default | Choices |
|---|---|---|
| Accepted version of the terms | none | Number |
| Onboarding finished | no | |
| Length of new tasks | 30 m | 15, 30, 45 m, 1 h |
| Space after each task | 10 m | None, 5, 10, 15 m |
| Long tasks | In the morning | Morning, afternoon, any time |
| Reminder before a task | 10 m | At the start, 5, 10, 30 m, 1 h |
| Reminder before an event ◆ | 1 h | Not a setting on a screen. Can be changed for each event |
| Snooze | 10 m | 5, 10, 15, 30 m |
| Quiet hours | On, 10:00 PM to 7:00 AM | Steps of 30 m |
| Morning check | On, 8:00 AM | 4:00 to 11:00 AM, steps of 15 m |
| Evening check | On, 8:30 PM | 4:00 to 11:45 PM, steps of 15 m |
| Morning with my alarm | Off | |
| Sunday reminder | On, 6:00 PM | 9:00 AM, 6:00 PM, 8:00 PM |
| Focus goal | No goal ◆ (the screens show 2 h) | 0 to 8 h, steps of 15 m |
| Breaks in Focus | None | None, every 25 m, every 50 m; 5, 10, 15 m long |
| Quiet phone, sound at the end, keep the screen on | Off, on, off | |
| Show my tasks in other calendars | Off | Needs `WRITE_CALENDAR` |
| Tasks view | List, by due date | List, Board, Grid; due date, priority, project, tag, length |
| Calendar view | Day | Day, 3 days, Week, Month |
| Backup | Every day on, no folder | Folder, last success, last 7 files |
| Theme | Same as the phone | Same as the phone, light, dark. "Dark" is hidden until it exists |
| Permission counters | 0 | How often notifications and calendar were asked, exact time asked yes/no |
| Fixes in Insights that were hidden | none | Kind and week |

## 7. Undo
- The use case that changes data returns what it needs to change it back. The `ViewModel` keeps it while the snackbar is there.
- Data is written at once, Undo writes it back. So nothing is lost if the app is closed.
- Undo brings back everything: date, start, project, tags, steps, reminders, moves.
- One level is enough. A new change replaces the old Undo.

## 8. Backup file
- One ZIP: a JSON file with a `schema_version` and all entities above except caches and recent searches, and the attachments.
- Settings are in it, permission counters and the folder are not.
- Restore replaces everything. The old data is kept as a file until the next day for Undo.
- A file from a newer version is refused: "Update the app first". A broken file: "This file can't be read".

## 9. What must never happen
- A task with a date but no start, or the other way round.
- Two open sessions.
- A blank title, a length of 0.
- A deleted project, tag, habit or routine that leaves data without an owner.
- A repeating task with two open copies.
