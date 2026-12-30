# 06 · Habits and routines: "One block a day"

**In one line:** a habit is a row of seven small blocks, one for each day of the week. A routine is one block made of steps, and it runs like Focus.
**Question it answers:** "What small things are left today, and am I keeping them up?"

## 1. Where it starts and ends
Opens from Today > ⋮ > Habits, the shortcut, and the reminder of a habit or routine. Habits are **not** blocks in Today. They have their own page and their own reminders.

## 2. Screens
| Screen | Board | State |
|---|---|---|
| Habits | `HabitHome.dc.html` | the component itself |
| All done | `HabitHome-Done.dc.html` | `all` of `HabitHome` |
| New habit | `HabitHome-Add.dc.html` | `add` of `HabitHome` |
| One habit | `HabitHome-One.dc.html` | `one` of `HabitHome` |
| Skipped today | `HabitHome-Skipped.dc.html` | `skipped` of `HabitHome` |
| Routine | `HabitHome-Routine.dc.html` | `routine` of `HabitHome` |
| Short version | `HabitHome-Short.dc.html` | `short` of `HabitHome` |
| Change a step | `HabitHome-Step.dc.html` | `step` of `HabitHome` |
| New routine | `HabitHome-NewRoutine.dc.html` | `newr` of `HabitHome` |
| Nothing yet | `HabitHome-Empty.dc.html` | `empty` of `HabitHome` |
| Routine running | `HabitHome-Run.dc.html` | `run` of `HabitHome` |
| Habits, while a routine runs | `HabitHome-Minimized.dc.html` | `back` of `HabitHome` |
| Running late | `HabitHome-Late.dc.html` | `late` of `HabitHome` |
| Made short | `HabitHome-MadeShort.dc.html` | `tight` of `HabitHome` |
| Routine done | `HabitHome-RunDone.dc.html` | `end` of `HabitHome` |

Every text, icon, color and size on them: `../screens/06-habits-and-routines.md`.

## 3. Layout
**Habits:** headline "3 left today", line "Walk is next, after Lunch." Section "Routines" with Add: one row for each, start time on the left, block with name and "3 steps, 25 m", ▶ in a white circle. Done today: outline, "Done in 36 m". Section "Habits" with Add: the letters of the week, then for each habit name, "After Lunch · 1 of 5 this week", a circle on the right, and seven squares of 45 × 32.

| Square | Look |
|---|---|
| Today, open | Outline 2 in primary |
| Today, partly done (3 of 8) | Filled from the left in primaryContainer |
| Today, done | primary with a white check |
| Past, done | primaryContainer with a check |
| Past, not done | surfaceContainer, empty. No red, no cross |
| Not planned, or skipped | A dash |
| Coming day | Thin outline, not a button |

**Routine:** name, "7:30 AM, every day.", Segments "Full, 40 m" and "Short, 15 m", the steps as blocks, "Add a step", bottom button "Start, 40 m". In Short every step has a checkbox: in the short version or not.

**Routine running:** the screen of Focus with steps as blocks. Name of the step, "3 m left", "Ends 8:11 AM, 49 m before work", button "Make it short". Done steps are outlined with their real time, the current one empties from the top, coming ones are blue. Bottom: Skip and Next. On the last step Next says Done.

**Routine done:** "Morning done", "5 steps in 36 m, 4 m less than planned.", and each step with planned and real time. Bottom: Undo and Done.

## 4. Step by step
- **A habit in the day:** open → tap the circle → the square of today fills → "2 left today".
- **Water:** each tap on + adds one glass. At 8 of 8 it is done.
- **A new habit:** Add (or an idea such as "Walk" on an empty page) → name, when, days, times a day, reminder → Add → "Call Mom added", Undo.
- **A new routine:** Add → name, start, days, reminder → Add steps → its page → Add a step, as often as needed.
- **A morning with a routine:** ▶ → Shower runs → Next → Get dressed → … → Done.
- **Late in the morning:** "6 m into work" → Make it short → "2 steps left out", Undo → it ends in time.

## 5. Every tap
| Tap | Result |
|---|---|
| Circle or today's square | Done, or one more. Tap again to take it back |
| A square in the past | Corrects that day |
| Name of a habit | Sheet: 5 weeks, Skip today, Edit, Delete |
| Add | Sheet: new habit, or new routine and then its steps |
| A routine | Its page: Full or Short, steps, Add a step, pencil for name, time and Delete |
| A step | Sheet: name, length, Move up, Move down, Remove, Save |
| Short: a checkbox | Puts the step in or out of the short version |
| Start, ▶ | It runs |
| Next, Skip, Make it short | At once |
| Chevron | Back to Habits, and it keeps running. The routine is blue there and says the step. A tap goes back in |
| End: Undo / Done | The last step again / Habits |

Back, sheets and dialogs follow `../INTERACTIONS.md` §2 and §3 unless it is written here.

## 6. Logic
**Left today:** habits that are planned for today, not skipped and not yet done. **Next:** the first open one whose moment has not passed, in the order Morning, Lunch, Evening. "Any time" only if nothing else is open.

| Moment | On the row | Counts as | Reminder at |
|---|---|---|---|
| Morning | Morning | 8:00 AM | 8:00 AM |
| Lunch | After Lunch | 2:00 PM | 2:00 PM, or when the break of that day ends ◆ |
| Evening | Evening | 8:00 PM | 8:00 PM |
| Any | Any time | no order | 10:00 AM |

**Kept up for N weeks:** a week counts if at least one planned day was done and at most one planned day was missed. Skipped days and days off are not planned days. Count back from last week, stop at the first week that does not count. The running week adds 1 if it already counts, and never takes anything away. There is no daily streak, and nothing ever goes back to zero because of one day.

**"22 of 27 in the last 4 weeks":** done days of the planned days in the last 28 days. Today counts only when it is done.

**Headline when nothing is left:** "All done today", and the line "Your evening routine is at 9:30 PM." if one is still to come, otherwise "That is it for today." Nothing planned: "Nothing planned today".

**Routine, end time** = now + the rest of this step + all steps to come. **Make it short** removes the coming steps that are not in the short version. The current step stays. **Skip** leaves the step out of the sums, planned and real. A step that takes longer counts on: "1 m over".

**Before work:** only a routine that starts before the work hours of the day compares its end with the start of work.

## 7. Conditions: habits
| When | What happens |
|---|---|
| The round button or today's block is tapped | Done. Tap again to take it back |
| More than once a day (8 glasses) | Each tap adds one, and the block fills up. Done at 8 of 8 |
| A past day is tapped | It is corrected. Days to come cannot be tapped |
| A day was missed | The block is empty. No red, no message |
| A week with at most one missed day | It counts as kept up |
| Two or more missed days in a week | "Kept up for" starts again. The history stays |
| This week | It can only add to "Kept up for", because it is not over yet |
| Skip today | A dash. The day is not counted at all. Undo |
| Not planned on this day | A dash and no button. It can still be filled in |
| When: Morning, Lunch, Evening | The reminder is at 8:00 AM, 2:00 PM or 8:00 PM, and only if it is still open |
| When: Any | The reminder is at 10:00 AM. It is never "next" while another one is |
| A day off in Today | Habits are skipped by themselves, and nothing is missed |
| Everything is done | "All done today", and the next routine if there is one |
| No habits yet | Four ideas and "Your own". A tap opens the filled-in sheet |
| Delete | Undo |

## 8. Conditions: routines
| When | What happens |
|---|---|
| Start | From the block in one tap, or from the routine page |
| Back while it runs | It keeps running. The routine is blue in Habits, "Get dressed, step 2 of 5", and a tap goes back in |
| Next | The real time of the step is saved |
| Skip | The step is left out, and the end time moves |
| The time of a step is up | It counts on: "1 m over". It does not go on by itself |
| It would run into work hours | A small pill: "6 m into work" |
| Make it short | Only the short steps stay, after the one you are on. Undo |
| No step is picked for the short version | "Make it short" is not shown |
| A routine without steps | Start is off |
| Skipped steps at the end | Not in the total, neither planned nor real |

## 9. Data
**Reads and writes:** `Habit`, `HabitLog`, `HabitSkip`, `Routine`, `RoutineStep`, `RoutineRun`, `FocusSession` of kind ROUTINE. Reads the work hours and days off.

**Limits:** name 1 to 60 characters ◆, 1 to 20 times a day, steps of 1 to 120 m (steps of 1 m up to 5, then of 5), at least one weekday.

**Ideas on the empty page:** Walk (after Lunch, once), Drink water (any time, 8 times), Read (evening, once), Stretch (morning, once), Your own. A tap opens the sheet filled in.

## 10. Android and Compose notes
- Tables: `habit`, `habit_log` (habit, day, count), `habit_skip` (habit, day), `routine`, `routine_step` (with `in_short`), `routine_run`.
- "Kept up for" is a pure function over the log. Do not save it. In the demo it was checked with 3,000 random histories, and the end time of routines with 3,000 random ones.
- `day` is a local date, not a timestamp, so a new time zone does not move anything.
- Running a routine uses the same `FocusSession` and the same notification as Focus.
- Reminders use the same alarms as tasks. One per habit and day, never repeated.
- Days off, and changes to the days of a habit, count from that day on. Old weeks are not judged again.
- TalkBack: a row is "Walk, after Lunch, 1 of 5 this week". Each block says its date and state.
- The squares are small to look at. Give them a touch height of 48.

## 11. Done when
- [ ] "Kept up for" is right for random histories, over New Year, with skipped days and after a change of the weekdays.
- [ ] A past day can be corrected, a coming day cannot be tapped.
- [ ] No text mentions a missed day.
- [ ] A running routine survives closing the app, and Habits shows it in blue with the current step.
- [ ] The end time of a routine is right after Next, Skip, Make it short and over time.
- [ ] A reminder does not come for a habit that is already done.

## 12. Not in this version
Habits as blocks in Today, linking a routine step to a habit, voice for the steps, templates.
