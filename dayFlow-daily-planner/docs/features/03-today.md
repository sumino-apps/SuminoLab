# 03 · Today: "The day is the screen"

**In one line:** the day as a column of blocks, with one line on top that says if it fits.
**Question it answers:** "Does my day work, and what now?"

This is the heart of the app. Read `../LOGIC.md` §4 to §14 first: gaps, headline, Replan, shift, parts, small jobs, Up next. This file says how it looks and behaves.

## 1. Where it starts and ends
| Opens from | |
|---|---|
| Every start after the first | First tab, always at the bottom of the back stack |
| Morning page, evening page, reminders, widgets | See `../INTERACTIONS.md` §6 |

| Leads to | From |
|---|---|
| Focus (05) | The Up next card, ⋮ > Focus |
| Habits (06) | ⋮ > Habits |
| Task editor (11) | Edit, More details |
| Hours (09) | Break > Breaks on other days |
| Settings (17) | ⋮ > Settings. The only way there |

## 2. Screens
| Screen | Board | State |
|---|---|---|
| Day fits | `DayHome.dc.html` | the component itself |
| Too full | `DayHome-Full.dc.html` | `full` of `DayHome` |
| New plan | `DayHome-Plan.dc.html` | `plan` of `DayHome` |
| Replanned | `DayHome-Applied.dc.html` | `applied` of `DayHome` |
| More options | `DayHome-Menu.dc.html` | `menu` of `DayHome` |
| Something came up | `DayHome-CameUp.dc.html` | `came` of `DayHome` |
| Take the day off | `DayHome-DayOff.dc.html` | `off` of `DayHome` |
| Day off | `DayHome-DayOff-On.dc.html` | `offon` of `DayHome` |
| New task | `DayHome-Add.dc.html` | `add` of `DayHome` |
| Task options | `DayHome-Task.dc.html` | `task` of `DayHome` |
| Tap a done task | `DayHome-DoneTask.dc.html` | `did` of `DayHome` |
| Tap a break | `DayHome-Break.dc.html` | `brk` of `DayHome` |
| Move a break, today only | `DayHome-BreakTime.dc.html` | `brkT` of `DayHome` |
| Pick a time | `DayHome-PickTime.dc.html` | `pick` of `DayHome` |
| Task running | `DayHome-Running.dc.html` | `run` of `DayHome` |
| Focus is running | `DayHome-FocusOn.dc.html` | `focus` of `DayHome` |
| Energy | `DayHome-Energy.dc.html` | `energy` of `DayHome` |
| Nothing planned | `DayHome-Empty.dc.html` | `empty` of `DayHome` |
| All done | `DayHome-Done.dc.html` | `done` of `DayHome` |
| Change my day | `DayHome-Change.dc.html` | `change` of `DayHome` |
| Shift the rest | `DayHome-Shift.dc.html` | `shift` of `DayHome` |
| Everything 15 m later | `DayHome-Shifted.dc.html` | `shifted` of `DayHome` |
| Lighter day | `DayHome-Light.dc.html` | `light` of `DayHome` |
| Lighter day, new plan | `DayHome-Lighter.dc.html` | `lighter` of `DayHome` |
| Event options | `DayHome-Event.dc.html` | `event` of `DayHome` |
| Get ready and travel | `DayHome-GetReady.dc.html` | `ready` of `DayHome` |
| When to leave | `DayHome-Leave.dc.html` | `leave` of `DayHome` |
| Running late | `DayHome-Late.dc.html` | `late` of `DayHome` |
| What fits a free gap | `DayHome-Gap.dc.html` | `gap` of `DayHome` |
| No room today | `DayHome-Tight.dc.html` | `tight` of `DayHome` |
| What gives? | `DayHome-Gives.dc.html` | `gives` of `DayHome` |
| Split into parts | `DayHome-Split.dc.html` | `split` of `DayHome` |
| A long task in two parts | `DayHome-Parts.dc.html` | `parts` of `DayHome` |
| Small jobs together | `DayHome-SmallJobs.dc.html` | `jobs` of `DayHome` |
| Small jobs, one by one | `DayHome-JobList.dc.html` | `jobList` of `DayHome` |
| Moved 3 times | `DayHome-Moved.dc.html` | `moved` of `DayHome` |
| Share this day | `DayHome-Share.dc.html` | `share` of `DayHome` |

Every text, icon, color and size on them: `../screens/03-today.md`.

## 3. Layout, top to bottom
1. **TopBar** "Today", ⋮.
2. **Headline** and line below. Texts: `../LOGIC.md` §6.
3. **Needs a new time:** WaitingCards at full width, only if there are any. Second line "15 m · was 11:00 AM".
4. **"2 done"**, a text button with a chevron, closed by default. Open: the past part of the day in the same rows, done tasks struck through. Over events and breaks count as past. If only events are past, it says "Earlier".
5. **The column** from now on: NowLine, DayBlocks, FreeRows. A block that is running now stands above the NowLine. Before the work hours start, there is no NowLine.
6. **Bottom,** above the bottom bar, one of these:

| State | What is there |
|---|---|
| The day fits | "Up next" card (270 × 64) with ▶, and + |
| Something needs a new time | Button "Replan" with `event_repeat`, and + |
| A preview is open | Cancel (outlined) and Apply, or "Take it off" for a day off. No + |
| Day off | "Back to my plan" |
| Nothing planned, or all done | Button "Add a task" |

The Up next card and + are two separate containers in one row in the `bottomBar` slot. They are not the FAB slot of the Scaffold.

## 4. Step by step

**A normal day.** Open the app → read the headline → ▶ on Up next, or tap the circle when something is done. A done task leaves the column and is counted in "3 done". The headline and Up next change at once.

**The day went wrong.** An event was added in the calendar, or tasks were not started → the headline says "1 h too much", the affected tasks are on top → Replan → the same screen shows the new plan → tap a block to choose another time → Apply → "Day replanned", Undo.

**Something came up.** ⋮ > Change my day > Something came up → length → "2 tasks need a new time" → Make room → preview → Apply. If nothing is hit, the preview says "Nothing to move" and Apply keeps the block.

**Running late.** ⋮ > Change my day > Shift the rest → 15 m → "4 tasks move. Lunch and Doctor visit stay." → See new plan → Apply.

**A new task.** + → name, length → the hint says where it will land → Add. No room today: "Fit it in today" > What gives?

**Leave on time.** Tap the event > Get ready and travel → two lengths → "Leave at 1:40 PM. Lunch gets 30 m shorter." → Done → a new block before the event.

**A day off.** ⋮ > Change my day > Take the day off → "Take today off?" with the coming days → Take it off → the page shows only events and "Back to my plan".

## 5. Every tap
| Tap | Result |
|---|---|
| ⋮ | Menu: Focus, Habits, Change my day, Energy, Share this day, Settings. On a day off: Focus, Habits, Settings |
| 2 done | Opens and closes what is done |
| Task | Sheet: Call, Directions or Open the link (if there is one), Edit, Start, Change time, Move to tomorrow, Lock, Split (1 h or more), Duplicate, Delete |
| Change time | Sheet: free times today and tomorrow, or Waiting |
| Break | Sheet: Change time (says which times push a task out), Skip it today, Breaks on other days |
| Event | Sheet: Directions, Get ready and travel, I'm running late, Open in Calendar. When it is over: only Open in Calendar |
| "Leave at 1:40 PM" | Sheet: Get ready and travel, to change or remove it |
| Free time | Sheet: what is waiting and fits, and New task. If nothing fits: New task |
| Up next: the card | Focus. If something is running: its timer |
| Up next: ▶ / ⏸ | Starts or pauses right here, without leaving Today |
| + | Sheet: New task. "Fit it in today" when there is no room: What gives? |
| Replan | The new plan. Tap a moved block for another time. Cancel or Apply, then Undo |
| Change my day | Sheet: Something came up, Shift the rest, Lighter day, Take the day off. Each ends in the new plan |
| Energy | Sheet, one tap |
| Share this day | Sheet: Text or Image, Show names, Share. Then Android's share sheet |
| 3 small jobs | Sheet: a circle for each, Take them apart |
| Day off: Back to my plan | The plan from before |
| All done, or nothing planned: Add a task | Sheet: New task |

Back, sheets and dialogs follow `../INTERACTIONS.md` §2 and §3 unless it is written here.

## 6. The sheets of this page

| Sheet | Title and line | Rows |
|---|---|---|
| Task | Name · "11:15 AM – 12:45 PM · 1 h 30 m" or "Needs a new time · 15 m" | Call / Directions / Open the link (if found in the text) · Edit · Start · Change time · Move to tomorrow · Lock this time "Replan won't move it" (or Unlock) · Split into parts (1 h or more, not already a part) · Duplicate · Delete |
| Done task | Name · "Done · 30 m" | Not done · Do it again "A new task with the same details" · Delete |
| Break | Name · "1:00 PM – 2:00 PM · Only today changes" | Change time · Skip it today · Breaks on other days "In Hours" |
| Event | Name · "2:00 PM – 3:00 PM · Calendar" | Directions (if it has a place) · Get ready and travel · I'm running late · Open in Calendar "Change it or its reminder there". When it is over only the last one |
| Free time | "1 h free" · "At 5:00 PM. These are waiting and fit." | Up to 4 waiting tasks, due ones first, then longer ones · New task |
| Small jobs | "3 small jobs" · "5:00 PM · 25 m · 1 done" | A circle for each · Take them apart |
| Change my day | "Change my day" | The four choices of `../LOGIC.md` §10 |
| I'm running late | Name and time of the event | 5, 10, 15, 30 m · Message, can be edited: "Hi, I'm running about 15 minutes late. See you at 2:15 PM." · Share |
| Share this day | | Text or Image · a preview card · Show names. Off: every block says "Busy" · Share |

**Messages after an action (all with Undo):** Day replanned · Call the bank done · Back in your day · Moved to tomorrow, 11:30 AM · Moved to Waiting · Copied to today at 5:00 PM · Added at 5:00 PM · Added to tomorrow · Added to Waiting · Task deleted · Split into 2 parts · Now separate tasks · No lunch today · Lunch at 12:30 PM · Leave at 1:40 PM · Now 20 m, today at 3:00 PM.

## 7. Conditions
| When | What happens |
|---|---|
| A task's time has passed, or an event landed on it | The task goes to the top as an outlined block, "was 11:00 AM" |
| How much is too much | Total of the tasks that need a time, minus today's free time |
| There is room, but no time was picked | "2 tasks to place" |
| Replan | Due date first, then the longer task. First gap it fits in completely. If not today, then the next day |
| Never moves | Events, breaks, locked tasks, the running task, anything already in the right place |
| The next day | The preview shows that day's full plan and how much stays free |
| Tap a block in the preview | "Pick a time": the chosen time is fixed, the rest is arranged again |
| Something came up | A block of that length from now. It says how many tasks will move. Then the same preview |
| Take the day off | Tasks go to the next days, breaks are removed, events stay. "Back to my plan" brings it back |
| Up next | Something that fits before the next event or break. Low: short ones first. High: long ones first |
| New task | Before saving: "Fits today at 5:00 PM" |
| Undo | Replan, move, delete, done, add: a snackbar for all of them |
| Tap a break | Change time, skip it today, or go to Hours for other days. A time on top of a task is allowed, and says so: "1 task needs a new time". Never on top of an event |
| Tap a done task | Not done, Do it again, Delete |
| Change time > Waiting | The task goes to Tasks > Waiting, without a time |
| No free gap this week | A new task goes to Waiting |
| Focus is running | The block is blue, and the Up next card says "Now". A tap on it opens the timer |

### When the day changes
Concept: `../SCREEN_CONCEPTS.md` §4. All of these end in the same preview with Apply and Undo.

| Where | When | What happens |
|---|---|---|
| ⋮ > Change my day | Something came up | As above |
| | Shift the rest | 10 m to 1 h. Tasks keep their order as far as there is room. Events, breaks and locked tasks stay. What no longer fits today goes to the next free day |
| | Lighter day | About half of the time, only what is due today, or just one thing. Two choices with the same result are shown once |
| | Take the day off | As above |
| New plan | A task fits nowhere this week in one piece | It is cut in two, at least 30 m apart: "Part 1 of 2" |
| | Two or more tasks of 10 m or less need a time | One block, "3 small jobs". Tap it for the list, or "Take them apart" |
| | Something has no place at all | It is not hidden: "1 still without a time" |
| After Apply | A task has moved 3 times | One question: shorter, pick a time, keep it in Waiting, let it go. Closing it is fine too |
| Tap a free gap | Something in Waiting is short enough | Up to 4 tasks, the due ones first, and "New task" |
| | Nothing fits | The New task sheet, as before |
| New task | It does not fit today | "Fits tomorrow at 11:30 AM" and "Fit it in today". That opens "What gives?" with up to 3 tasks that could move |
| Tap a task | 1 h or longer | "Split into parts": 2 or 3, with the times |
| | A number, address or link is in its text | Call, Directions or Open the link comes first |
| | Always | Duplicate |
| Tap an event | It is not over | Directions, Get ready and travel, I'm running late |
| Get ready and travel | A time is set | A block before the event, "Leave at 1:40 PM". Kept for the next event at the same place |
| | It reaches into a break | The break gets shorter, and the sheet says by how much. Less than 15 m of it left: the break stays and Replan moves tasks around it |
| | It would have started already | Done is off, with the reason |
| I'm running late | | A ready message with the new time. It can be edited. Android's share sheet opens |
| ⋮ > Share this day | Names off | Every block says "Busy" |

**Build notes**
- `place()`, `shift()`, `lighter()` and `cut()` are pure functions next to Replan. Tests: no overlap, nothing before now, no minute lost, fixed things never move.
- Image: draw the card with a `GraphicsLayer`, save it in the cache folder, share it through a `FileProvider`.
- Directions and Call open the maps or phone app (`geo:`, `ACTION_DIAL`). The app never calls by itself, so no permission is needed.
- Travel time is typed in by the person. No map service.

## 8. Data
**Reads:** tasks of today and the range, waiting tasks that are short enough for a gap, windows and breaks, events from the phone calendar, the running session, energy of the day, moves.
**Writes:** date, start, lock, status and length of tasks, parts and small jobs, came-up blocks, lead blocks and place memory, break changes, day off, task moves.

**State of the screen:** one `UiState` with headline, line, cards on top, past rows, rows, later days (preview only), bottom type, open sheet, snackbar. The preview is a separate part of the state, so Cancel only drops it.

## 9. Android and Compose notes
- Block height: 56dp, plus 0.4dp for every minute above 30. So a 15 m task can still be tapped. The list is a `LazyColumn` with a stable `key` for each row and `animateItem()`.
- Replan is one pure Kotlin function: `(tasks, now, rules) -> Plan`. Onboarding, Today and the widget all call it. The unit tests are here.
- The preview is only in `ViewModel` state. Room is written on Apply, in one transaction. Keep the old snapshot for Undo.
- The now line updates every minute, only while the screen is visible. Reload when the time zone or date changes.
- On a day off, cancel that day's reminders, and set them again when the user goes back.
- With TalkBack on, keep the snackbar longer.
- The list needs bottom padding of the height of the bottom row, so the last block can scroll above it.
- Recalculate when the app comes to the front, when the minute changes, when the calendar changes, and when the date or time zone changes.
- TalkBack: after Replan announce the headline ("4 tasks move").

## 10. Done when
- [ ] The worked example of `../LOGIC.md` §7 gives exactly the times shown there.
- [ ] Nothing is written before Apply. Kill the app in a preview: the old plan is there.
- [ ] Every action in §6 has its message, and Undo brings back the same state.
- [ ] A task of 15 m can be tapped, its circle too, with 48 dp each.
- [ ] A day with 30 blocks scrolls without dropped frames.
- [ ] The word "overdue" and the color red are nowhere.
- [ ] Without calendar permission the page works with tasks and breaks only.
- [ ] A day with a night shift shows blocks after midnight in the right order.

## 11. Not in this version
Swiping between days (that is Calendar), pinch to zoom, a separate list view, habits as blocks, weather, notes for the day, a day off for several days at once.
