# LOGIC.md: how the planner thinks

> The engine that Today, Calendar, Tasks, the task editor, Focus, the widgets and the notifications share. Plain rules, no code.
> Logic that belongs to one feature only is in that feature's file in `features/`.
> The rules are those of the working prototype on the canvas. **◆** marks a default that no screen shows. It was set while writing this file, it does not contradict any screen, and the owner may change it.

**The one idea:** the day is a column of blocks. Flexible tasks can move, everything else cannot. When the day changes, the app works out a new plan, shows it on the same screen, and saves nothing before the user taps Apply.

## 1. Words used here

| Word | Meaning |
|---|---|
| **Window** | The part of a date that can be planned: from the start to the end of the work hours of that date |
| **Block** | Anything with a start and a length on a date: task, event, break, sleep, "Leave at", "Something came up" |
| **Fixed block** | Never moved by the app: events, breaks, sleep, "Leave at", "Something came up", locked tasks, tasks with "Set time", the task that is running |
| **Flexible task** | A task the app may move: "Find a time", not locked, not running, not done |
| **Waiting** | An open task without a date and time. It is in Tasks > Waiting |
| **Gap** | Free time between two blocks inside the window |
| **Preview** | A plan that is only in memory. Screens call it "New plan" |

## 2. Time

- All sizes are whole minutes. A start is a minute of the day: 9:00 AM = 540, 6:00 PM = 1080.
- A task belongs to a **local date** plus a start minute. It is never stored as a moment in UTC. If the user flies to another time zone, "Gym at 4:00 PM" stays 4:00 PM.
- Calendar events are the opposite: they are moments. They are turned into local dates and minutes when they are read, and read again when the time zone changes.
- "Now" used for planning is rounded **up** to the next 5 minutes. At 12:31 PM the first possible start is 12:35 PM.
- A window can pass midnight (night shift 10:00 PM to 6:00 AM = 1320 to 1800). Minutes above 1440 belong to the date the shift started on. ◆ "Today" is then the date whose window contains now. If no window contains now, it is the calendar date.
- Count days with calendar days, never by dividing milliseconds, or the day the clocks change breaks everything.

## 3. Fixed numbers

| Name | Value |
|---|---|
| Default hours | 9:00 AM to 6:00 PM, Monday to Friday |
| Default break | Lunch, 1:00 PM, 1 h |
| Default length of a task | 30 m |
| Task length | 5 m to 8 h, in steps of 5 m |
| Late after | 5 m past its start, not started and not done |
| Smallest free row that is shown | 30 m |
| Small job | 10 m or less |
| Long task | 1 h or more |
| Can be split | 1 h or more, parts of at least 25 m |
| Distance between parts | 30 m or more on the same day |
| Range of Replan, Find times, Move to a later day | ◆ Today and the next 6 calendar days, only dates with a window |
| Range of the task editor (due dates, "Find a time") | 60 days |
| Range after the hours changed | 21 days |
| Space after each task (Settings) | 10 m, choices none, 5, 10, 15 m |
| Asks "too much?" | After the 3rd move |
| Undo | One step, as long as the snackbar is there |

## 4. The window of a date

One pure function gives, for any date: work or day off, start, end, breaks, sleep. Everything else asks it. It looks at these in order, the first match wins:

1. "Take the day off" for that date → no window.
2. A one-day change from Hours ("Change one day") → that shift, or off.
3. The mode in Hours: **Same** (one start and end, chosen weekdays), **By day** (each weekday has its own), **Rotating** (a pattern counted from a start date).
4. Breaks of that date: the breaks from Hours, minus what was skipped or moved only on that date. With rotating hours, one break of 30 m in the middle of the shift.
5. Sleep after a night shift: from 1 h after the shift ends, 7 h long. It blocks tasks, but it is not work.

A date without a window is a rest day. The app never plans there by itself. The user can still put a task there by hand.

**Work hours or Personal hours.** Each task says where it may be planned. *Work hours*: inside the window. *Personal hours*: ◆ 8:00 AM to 10:00 PM, outside the window and outside sleep, also on rest days. The free time in the headline counts the window only.

## 5. Free time

**First gap** for a length on a date: start at the beginning of the window (today: now, rounded up). Walk through the blocks in order of their start. If the distance to the next block is long enough, that is the place. If not, go on from the end of that block. At the end, check the time until the window ends.

- Done tasks do not block time. Events with "Plan around it" switched off do not block time.
- A task that "Runs by itself" blocks only its hands-on minutes.
- **Space between tasks** (Settings, default 10 m): ◆ kept only between two tasks that the app placed itself. Not next to an event or a break, not for a time the user picked, not inside a group of small jobs. If a task fits only without the space, it is placed without it. The sample days on the canvas are drawn without space.
- **First free place** across days: the first gap today, then the first gap of each next date in the range.
- **Free time of a day**: all gaps added up, breaks and sleep not counted.

## 6. Does the day fit?

These lines are the headline of Today, the morning page, the notification and the widget.

| State | Headline | Line below |
|---|---|---|
| All tasks have a place | "1 h 50 m free" | "4 tasks left today." |
| Tasks need a new time and today has too little room | "1 h too much" | "4 tasks need a new time." |
| Tasks need a new time and there is room | "2 tasks to place" | "2 tasks need a new time." |
| Nothing planned | "9 h free" | "Nothing planned yet." |
| Everything done | "All done" | "1 h 5 m left for you." |
| Day off | "Day off" | "Doctor visit at 2:00 PM is still on." or "Nothing planned. Enjoy it." |

**Too much** = minutes of the tasks that need a new time − free minutes from now to the end of the window (counted without those tasks).

**A task needs a new time when** it is open, flexible, planned for today and one of these is true:
- its start is more than 5 minutes ago and it was not started,
- it overlaps an event, a break, a "Leave at" block or a locked task,
- it came over from an earlier date (§16).

Such a task moves to the top of Today as an outlined card with "was 11:00 AM". The words "late", "overdue" and "missed" are never used, and never a red color.

## 7. Replan

**Input:** the open blocks of the range, now, the windows, times picked by the user in this preview. **Output:** a new list and the difference to the old one. No side effects.

1. Take the tasks that need a new time (§6). **All other tasks stay where they are.** Replan repairs the day, it does not shuffle it.
2. Put small jobs together (§8).
3. Sort: due date first (no due date last), then ◆ priority High, Medium, Low, then the longer task.
4. For each task: first free place that holds the whole task. Today first, then the next dates. Never before now, never outside the window, never on top of a fixed block, never on a task that stays.
5. **Long tasks** (Settings: In the morning, In the afternoon, Any time; default morning): a task of 1 h or more takes the first gap in that half of the day, if there is one on the same date. If not, any gap on that date. Never a later date because of this wish, and never past the due date. ◆ A task with Energy High is treated like a long task here.
6. If no date has a gap for a task of 1 h or more, cut it in two (§9).
7. If that does not work either, it stays without a time. It is not hidden: "1 still without a time."

**Never moves:** events, breaks, sleep, "Leave at", "Something came up", locked tasks, tasks with Set time, the running task, done tasks.

### Worked example (board "Too full" → "New plan")
Now 12:30 PM, hours 9 to 6. Lunch 1:00 to 2:00, Doctor visit 2:00 to 3:00, a new event Client review 3:30 to 4:30.

| Task | Length | Was | Why it needs a new time | New time |
|---|---|---|---|---|
| Write project report | 1 h 30 m, due today | 11:15 AM | Its start has passed | Today, 4:30 PM |
| Call the bank | 15 m, due today | 11:00 AM | Its start has passed | Today, 12:30 PM |
| Gym | 1 h | 4:00 PM | Client review is on top of it | Tomorrow, 11:30 AM |
| Buy groceries | 45 m | 3:00 PM | Client review is on top of it | Tomorrow, 2:00 PM |

They need 3 h 30 m. Free are 12:30 to 1:00, 3:00 to 3:30 and 4:30 to 6:00, together 2 h 30 m. So the headline says "1 h too much". The two tasks due today go first, the longer one before the shorter one. Then the 1 h task, then the 45 m task. Preview: "4 tasks move", "2 tasks go to a later day. Nothing is saved yet."

### The preview
- It is Today itself: the title is "New plan", moved blocks say "was 11:00 AM", and below today comes every later date that gets something, with its full plan and its free time. So nothing disappears out of sight.
- **Tap a moved block:** "Pick a time". The chosen time is held, and everything else is worked out again around it.
- **Cancel or Back:** the preview is dropped. Nothing was written.
- **Apply:** one database transaction. Then "Day replanned" with Undo. Alarms, widgets and notifications are updated from the saved data.
- If the clock or the data changes while a preview is open, it is worked out again. Times the user picked are kept if they are still free.
- Nothing to move: "Nothing to move", and Apply does nothing.

### Count the moves
Apply of a Replan adds 1 to `moves` for each task that moved (not for small-job groups and not for parts). When a task reaches 3, one question comes after Apply: "Is Buy groceries too much?" with Make it shorter (half, at least 10 m, in steps of 5), Pick a time, Keep it in Waiting, Let it go. Every answer except "Pick a time" sets the count back to 0. Closing the sheet is fine too. Only one task is asked about at a time. Moving a task by hand does not count.

## 8. Small jobs

Two or more tasks of 10 m or less that need a time become one block: "3 small jobs", with the added length and the earliest due date. It is placed like one task. A tap opens the list with a circle for each job. When all are done, the block is done. "Take them apart" gives each job its own place in a row. In a preview it also means: do not group them again in this preview. A single small task stays a normal task.

## 9. Cut a long task

- **By the app:** only when a task of 1 h or more fits nowhere in one piece. Always in 2 parts. Preview: "2 h 30 m · Part 1 of 2".
- **By the user:** task sheet > Split into parts, 2 or 3 parts, only sizes of 25 m or more. The sheet shows the times before the choice.
- Each part is the length divided by the number of parts, rounded up to 5 m. The last part takes the rest.
- Parts are never back to back: at least 30 m apart on the same day, otherwise the next date.
- If one part has no place, the task is not cut at all.
- Parts belong together. ◆ Deleting or renaming one asks nothing and changes all open parts. The task counts as done when all parts are done.

## 10. Change my day

All four end in the same preview with Apply and Undo.

| Choice | Rule |
|---|---|
| **Something came up** | A fixed block starts now with the chosen length (15 m, 30 m, 1 h, 2 h). The sheet says how many tasks lose their place. Then Replan. The block stays in the day and is counted as "Came up" in Insights. Cancel in the preview removes it again |
| **Shift the rest** | Every flexible task of today starts 10, 15, 30 or 60 m later, in the same order as far as there is room. Fixed blocks stay, tasks jump over them. A task goes to the first gap at or after its old start + the shift, and never before now. What no longer fits today goes to the first free place on a later date |
| **Lighter day** | *About half*: tasks sorted by due date, then start. A task stays while the total is at most half of all minutes + 15 m. *Only what is due today*: only those. *Just one thing*: the earliest due date, then the longest. All others move to a later date. A choice that gives the same result as one above it is not shown |
| **Take the day off** | Every open task of today, also locked ones and Set time, moves to a later date. Breaks of today are removed, events stay. No reminders today except for events. "Back to my plan" brings back the plan from before, as long as it is still today |

Example "Shift the rest, 15 m" at 10:40 AM: 11:00 → 11:15, 11:15 → 11:30, groceries 3:00 → 3:15, gym 4:00 → 4:15. Lunch and Doctor visit stay.

## 11. Add a task that does not fit today

The New task sheet says where the task would land before it is saved: "Fits today at 5:00 PM", "Fits tomorrow at 11:30 AM", or "No free gap this week. It waits in Tasks".

If it does not fit today, "Fit it in today" opens **What gives?**: up to 3 tasks. A task is offered if its place, once empty, makes room for the new one today, and if it has a free place on a later date. The ones with the latest due date come first. One that is due today says so. The last row is "Nothing, do it later". One tap does both moves in one transaction, with Undo.

## 12. Get ready and travel

- The user types two lengths, "Get ready" and "Travel", in steps of 5 m up to 3 h. No map service.
- The app puts one fixed block right before the event: "Leave at 1:40 PM", below it "Get ready 10 m, travel 20 m". Without travel it says "Get ready".
- If the block reaches into a break and at least 15 m of the break are left, the break gets shorter for that day, and the sheet says so: "Lunch gets 30 m shorter." With less than 15 m left the break stays, and tasks around it need a new time.
- If it would have started already, Done is off: "That would start at 10:20 AM. It has passed."
- If it overlaps another event, the sheet says it, and it can still be saved.
- The lengths are remembered for the place of the event and filled in next time.

## 13. Up next

The card at the bottom of Today, the widget and the focus page answer "What now?".

1. If a task is running: that task, with the label "Now".
2. Otherwise look only at open tasks of today that fit completely before the next event or break: the label is "Up next · fits before 1:00 PM".
3. **Energy** picks from these. Normal: the next one in the plan. Low: the shortest first. High: the longest first. ◆ With equal length, the task whose own Energy matches comes first.
4. If nothing fits before the next event or break: the next task in the plan, label "Up next".

Energy never moves a block. It is kept for the day and starts again at Normal the next day ◆.

## 14. Pick a time, drag, and move

- **Pick a time** offers only free places. In Today: up to 3 for today, each at least 30 m after the one before, then the first place tomorrow, then "Waiting". In Calendar: up to 3 for the open day, then one for each of the next dates with a window, 5 rows in all, then "Waiting". In Tasks: one for each of the next dates with a window, 4 rows.
- A date after the due date is offered and says "After its due date".
- **Move to tomorrow** uses the first free place on the next date that has room, and the row names that day.
- **Drag in the calendar grid:** snaps to 15 m. On drop, the task lands on the closest start that keeps it clear of everything else on that date. "Goes here" shows it while dragging. No room on that date: it goes back, "No room on Thu, Dec 31".
- **Move a break:** Today offers 11:00 AM to 3:00 PM every 30 m, never on an event. A time on top of a task is allowed and says "1 task needs a new time". Calendar offers free times only.
- A time the user sets by hand on top of something is allowed. The app says it, offers the next free time, and does not stop it.

## 15. Find times (Tasks > Waiting)

Places waiting tasks into the coming days. The same engine with this input: the waiting tasks of the current filter or selection. Order: due date, priority, longer first. Tasks that already have a time are not touched. Result: "6 tasks placed", "Across 3 days. Nothing is saved yet." What finds no place stays in Waiting: "2 still waiting."

## 16. When a new day starts

◆ At midnight (or when the window of a night shift ends), and always when the app is opened on a new date:
- Open tasks from earlier dates go to Today as "needs a new time". Their old date is kept for Insights. Nothing is moved or deleted by itself.
- Lock, energy and changes to breaks that were for one day no longer apply.
- Tasks whose "Good until" date has passed go to the Archive. They can be brought back.
- Repeating tasks: see `features/11-task-editor.md`. Missed ones never pile up. There is at most one open copy.
- Alarms, widgets and the daily summary are updated.

If the evening check was used, the tasks were already moved and nothing needs a new time.

## 17. Text the app understands

**Task name** (New task page, voice, text shared from another app): "Call mom tomorrow 5pm 15m" gives tomorrow, 5:00 PM, 15 m and the name "Call mom". Rules and examples: `features/11-task-editor.md`.

**Lists** (Paste a list, Scan a list, your own ready-made list): one task per line.
1. Remove a bullet (`-`, `*`, `•`), a number (`1.`, `1)`) or a checkbox (`[ ]`, `[x]`) at the start.
2. A length at the end sets the length: `15m`, `15 min`, `1h`, `1h 30m`. Valid from 5 m to 8 h. Otherwise 30 m, and the whole line is the name.
3. Empty lines are skipped. A name has at most 60 characters here, a list at most 50 tasks.

**A button from the text:** in the notes first, then in the name, the first match wins: a phone number (US format) → "Call 303-555-0142"; a web address → "Open the link"; a street address → "Directions". An email address makes no button.

## 18. How times and numbers are written

| What | How | Examples |
|---|---|---|
| Time of day | The phone's 12 or 24 hour setting. Screens show 12 h | 9:00 AM, 12:45 PM |
| Length | h and m with a space, no zero part | 15 m, 1 h, 1 h 30 m |
| Range | An en dash. AM or PM once if both are the same | 2:00 – 3:00 PM, 11:30 AM – 1:00 PM |
| Date | Weekday, month, day. The year only when it is not this year | Wed, Dec 30 · Sat, Jan 30, 2027 |
| Near dates | Today, Tomorrow. Inside a sentence in small letters | Moved to tomorrow, 3:45 PM |
| Counting | Real plurals | 1 task, 4 tasks |
| Totals above 100 h | Whole hours | 771 h |
| Week | Starts as in the phone's region. US: Sunday | |

## 19. What the tests must prove

Use random days, not only examples. The prototype passed 1 to 8 and 10 with 8,000 random days, without a failure.

1. No two blocks that the app placed overlap.
2. Nothing is placed before now, outside the window, or on a rest day.
3. Fixed blocks have the same start and length before and after.
4. The minutes of all tasks are the same before and after (a cut task: the sum of its parts).
5. No task is lost or doubled.
6. Tasks that did not need a new time did not move (Replan, Find times).
7. Running Replan twice in a row changes nothing the second time.
8. Shift moves no task earlier, and keeps the order as far as there is room.
9. Undo brings back exactly the old list.
10. Parts of a task are at least 30 m apart.
11. The headline, the widget and the notification show the same number.
12. A plan over the day the clocks change, over New Year and with a night shift.
