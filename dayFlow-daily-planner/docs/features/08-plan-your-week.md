# 08 · Plan your week: "Put 3 things first"

**In one line:** the user puts up to 3 tasks first, and the week builds itself around them.
**Question it answers:** "What do I do this week, and does it fit?"

## 1. Where it starts and ends
Calendar > ⋮, Insights > ⋮, and later from the Sunday reminder. X leaves from every step, the choices stay until the app is closed. Done goes to Calendar, to the first day of the new week.

**Which week:** ◆ on Friday, Saturday and Sunday the coming week, on the other days the rest of this week.

## 2. Screens
| Screen | Board | State |
|---|---|---|
| What matters | `WeekPlan.dc.html` | the component itself |
| Only 3 can be first | `WeekPlan-Limit.dc.html` | `limit` of `WeekPlan` |
| New plan | `WeekPlan-Preview.dc.html` | `preview` of `WeekPlan` |
| Light week | `WeekPlan-Light.dc.html` | `light` of `WeekPlan` |
| Move one task | `WeekPlan-Move.dc.html` | `move` of `WeekPlan` |
| Week is set | `WeekPlan-Set.dc.html` | `done` of `WeekPlan` |
| Not enough room | `WeekPlan-Tight.dc.html` | `tight` of `WeekPlan` |
| Nothing left over | `WeekPlan-Nothing.dc.html` | `nothing` of `WeekPlan` |

Every text, icon, color and size on them: `../screens/08-plan-your-week.md`.

## 3. Layout
**Step 1, "1 of 2":** headline "What matters this week?", line "Move up to 3 tasks to the top. They get the best times." One card "First · 2 of 3" in primaryContainer with a numbered list and ↓ on each row. An empty place says "Room for 1 more". Below "Then the rest": outlined rows with a checkbox and ↑. Then "Add something new". Above the button: "4 h 45 m picked", "Room for 24 h 30 m" and a thin bar.

**Step 2, "2 of 2":** headline "Here is your week", line "6 tasks placed. Nothing is saved yet." Segments Light, Normal, Full. The week strip with bars: what was already there, and in a second color what is new. A line that explains the choice, "Tap a day to keep it free." Then each day with its free time and the placed tasks as blue blocks, the first three with their number in a white circle. Bottom: Back and Apply.

**End:** headline "Your week is set", line "6 tasks, 4 h 45 m of new work.", "First this week" with the numbered tasks, and a quiet card "Thursday has the most room: 6 h 45 m. Keep it for surprises." Bottom: Undo and Done.

## 4. Step by step
1. All waiting tasks and all tasks of last week that were not done are listed. ◆ The ones with a due date in the week are checked at the start.
2. ↑ puts a task first. A 4th one is refused: "Only 3 can be first".
3. See your week → the plan is already there.
4. Change Light, Normal or Full, or tap a day to keep it free. The plan changes at once.
5. Tap a task to give it another day. The rest is worked out again around it.
6. Apply → "Your week is set".

## 5. Every tap
| Tap | Result |
|---|---|
| Checkbox | In or out of this week |
| ↑ / ↓ | First, at most 3 / back to the rest |
| Add something new | The task editor, then back here |
| See your week | Step 2 |
| Light, Normal, Full, a day | The plan changes at once |
| A task in the plan | Sheet: another day, or Waiting. One tap |
| Back / Apply | Step 1 / "Your week is set" |
| Undo / Done | Back to the plan / Calendar |
| X | Leaves. The choices stay until the app is closed |

Back, sheets and dialogs follow `../INTERACTIONS.md` §2 and §3 unless it is written here.

## 6. Logic
The same engine as Replan, with a different way to choose the day (mode "Spread").

1. **Capacity of a day** = its free time × 50% (Light), 75% (Normal) or 100% (Full). New tasks may use only that much. What was already planned does not count.
2. **Order of placing:** tasks the user moved to a day by hand, then the first three by number, then by due date, then the longer one.
3. **First tasks** go to the earliest open day with capacity and a gap.
4. **Other tasks** go to the open day with the most free time left, on or before their due date. If two days are equal, the earlier one.
5. On the day: the first gap that is long enough.
6. A task moved by hand ignores the capacity and the due date, but it still needs a gap.
7. No day works: "Still waiting", and the task stays in Waiting.

**"Room for"** = the free time of all open days × the share, rounded to 15 m. **"2 h too much"** = picked − room. The button still works, the rest will wait.

**Lines for the choice:** Light "Keeps about half of each day free." · Normal "Leaves some room for things that come up." · Full "Uses all the free time you have."

## 7. Conditions
| When | What happens |
|---|---|
| Look of the tasks | "First": one blue card with a numbered list. "Then the rest": outlined with a checkbox. In step 2 all are blue blocks, and the first ones keep their number |
| Move up a task that is not picked | It is picked too |
| A 4th one | "Only 3 can be first", nothing changes |
| Leave out a first task | Move it down, then clear its checkbox |
| How full | Light uses up to 50% of each day's free time, Normal 75%, Full 100% |
| First tasks | Placed first, in the order of their numbers, on the earliest open day |
| Other tasks | The emptiest open day before their due date, so the week stays even |
| Order | Tasks you moved by hand, then the first ones by number, then due date, then the longer task |
| More picked than fits | "2 h too much" above the bar. See your week still works |
| Not enough room | "1 still waits", listed under Still waiting |
| Move a task to a day after its due date | Allowed, and the day says "after its due date" |
| A day is kept free after a task was moved there by hand | The task gets a new day |
| Nothing is left over | "Nothing is left over", with Add something new |
| All days are kept free | "Every day is free", and Apply is off |
| After Apply | Undo brings it all back |

## 8. Data
**Reads:** waiting and unfinished tasks, windows, blocks of the week. **Writes on Apply:** date and start of the placed tasks, in one transaction. "First" is not saved as a priority. The order on that page is only for this plan.

## 9. Android and Compose notes
- The same Replan function with `mode = Spread`. No second engine.
- The day strip is the same Composable as in Calendar, with a second color in the bar.
- Nothing is saved before Apply. One Room transaction, and a snapshot for Undo.
- With rotating hours, the free time of each day comes from `hoursFor(date)`.
- Keep the step in `SavedStateHandle`, so a phone call does not lose the plan.

## 10. Done when
- [ ] With random tasks no day goes above its share, except for tasks moved by hand.
- [ ] The first three are never placed later than a day that was free for them.
- [ ] No task is placed after its due date by the app.
- [ ] Undo after Apply gives back exactly the old week.
- [ ] A phone call in step 2 does not lose anything.

## 11. Not in this version
A review of the past week (that is Insights), goals, themes for days, planning a month.
