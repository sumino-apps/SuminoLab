# 14 · Insights: "What to change next"

**In one line:** one line says how the week went, a chart proves it, and at most two suggestions can be applied with one tap.
**Question it answers:** "What should I change?" Not: "How good was I?"

## 1. Where it starts and ends
Fourth tab, the Insights link in Focus, and the Sunday reminder. Leads to Calendar (a day) and Plan your week.

## 2. Screens
| Screen | Board | State |
|---|---|---|
| Week | `LookBack.dc.html` | the component itself |
| A day picked | `LookBack-Picked.dc.html` | `picked` of `LookBack` |
| Fix applied | `LookBack-Fixed.dc.html` | `applied` of `LookBack` |
| Month | `LookBack-Month.dc.html` | `month` of `LookBack` |
| Year | `LookBack-Year.dc.html` | `year` of `LookBack` |
| Plan and real day | `LookBack-Day.dc.html` | `day` of `LookBack` |
| How long a task takes | `LookBack-Time.dc.html` | `time` of `LookBack` |
| One project | `LookBack-Project.dc.html` | `project` of `LookBack` |
| One habit | `LookBack-Habit.dc.html` | `habit` of `LookBack` |
| This week so far | `LookBack-Now.dc.html` | `now` of `LookBack` |
| Nothing to change | `LookBack-Clean.dc.html` | `clean` of `LookBack` |
| Week off | `LookBack-Away.dc.html` | `away` of `LookBack` |
| First days | `LookBack-New.dc.html` | `new` of `LookBack` |
| More options | `LookBack-Menu.dc.html` | `more` of `LookBack` |
| Share | `LookBack-Share.dc.html` | `share` of `LookBack` |
| Sunday reminder | `LookBack-Reminder.dc.html` | `reminder` of `LookBack` |
| How this is counted | `LookBack-Counted.dc.html` | `how` of `LookBack` |
| Week, full page | `LookBack-WeekAll.dc.html` | `weekAll` of `LookBack` |
| Month, full page | `LookBack-MonthAll.dc.html` | `monthAll` of `LookBack` |
| Year, full page | `LookBack-YearAll.dc.html` | `yearAll` of `LookBack` |

Every text, icon, color and size on them: `../screens/14-insights.md`.

## 3. Layout, top to bottom
| Part | What it does |
|---|---|
| Week, Month, Year | Opens on last week, because this week is not finished yet. Arrows go back and forward |
| Headline | "You finished 11 of 12 tasks", total time, what moved, days off |
| Chart | Time done, with moved time on top. Tap a column, then "See the day", "See the week" or "See the month" |
| Focus timer, Came up | Time from Focus, and time lost to things that came up |
| Worth changing | At most two fixes, each with Undo |
| Every day (Year) | One square per day. Tap one to see that day |
| Where your time went | By project, longest first. Tap for the tasks |
| How long things take | Your plan against the real time. Tap for the last 6 runs |
| Habits | A dot per day in Week, a count in Month and Year. Tap for the last 13 weeks |
| Plan and real day | Two columns next to each other: what you planned, what happened |

**The chart:** 144 high. Week: 7 columns, month: one column for each week ("6–12"), year: 12 columns. Column at most 24 wide, corner 4 at the top. Done time in primary, moved time on top of it in the light blue `#A8C7FA` with a gap of 2. Up to 4 lines with round hours on the left. A tap highlights a column and dims the others to 38%, and its value appears below: "Mon, Dec 21 · 2 h 5 m done" with "See the day".

**Colors of the squares (year):** nothing: grey · under 2 h: primary 30% · under 3 h 30 m: 60% · more: primary.

## 4. Texts

| Case | Headline | Line |
|---|---|---|
| Normal | You finished 11 of 12 tasks | 9 h 40 m done. 1 task moved to another day. Friday was a day off. |
| All done | You finished all 6 tasks | 4 h 25 m done. |
| Running period | … so far | |
| A week off | You took this week off | Nothing to catch up on. |
| First days | Your first look back is on Sunday | Plan 3 days and you will see: What got done, day by day · How long tasks really take · What keeps moving, and a way to fix it. "1 of 3 days planned", Plan today |

**Plan and real day** (sheet): two columns next to each other. Left the plan, right what happened. Differences at the block: "+15 m", "−5 m", "Moved". Bottom: Open in Calendar.

## 5. Every tap
| Tap | Result |
|---|---|
| Week, Month, Year, ‹ › | Changes the period. An arrow is off when there is nothing there |
| A column or square | Its value below the chart, and "See the day", "See the week" or "See the month" |
| See the day | Sheet: plan and real day, Open in Calendar |
| A suggestion: Not now / the fix | Both with Undo |
| A project, a task, a habit | Sheet with the details |
| ⋮ | Menu: Share, Sunday reminder, Save as a file, How this is counted, Plan your week |

Back, sheets and dialogs follow `../INTERACTIONS.md` §2 and §3 unless it is written here.

## 6. Logic

### How it is counted
- A timed task uses the real time from Focus. Any other task uses its planned length.
- Moved means the task went to another day. It counts for the day it was planned on.
- "How long things take" uses only timed tasks, at least 3 runs, rounded to 5 minutes.

- **"11 of 12"** = tasks done in the period ÷ (tasks done + tasks that were moved to another date in the period).
- **Focus timer** = timed minutes and sessions. **Came up** = minutes and number of "Something came up" blocks. None: "No surprises".
- **Where your time went:** done minutes by project, longest first, "No project" too. A tap lists the tasks with their total.

### Worth changing
Only for last week and the running month. At most one of each kind, at most two in all.

| Kind | When | Card | One tap does |
|---|---|---|---|
| Takes longer | A name with 4 or more timed runs in 4 weeks takes 20% or more longer than planned. The biggest difference wins | "Emails take longer than planned. From 7 timed tasks." with two bars, Plan 30 m and Real 45 m | "Plan 45 m": the length for new tasks with this name. "Emails: 45 m from now on" |
| Late tasks | 3 or more tasks moved in 4 weeks, and 60% or more of them were planned after 3 PM | "Late tasks often move. All 4 moved tasks were planned after 3 PM." | "Keep 30 m free": a break at 4:30 PM on work days. "30 m free at 4:30 PM on work days" |

"Not now" hides the card for this period, with Undo: "Hidden for now". If none is left: "Nothing to change. Your plans match your days."

### How long things take
Tasks with at least 3 timed runs in the last 4 weeks. Average rounded to 5 m, the biggest difference first, 4 rows. Not shown for Year. A tap: the last 6 runs as bars with a line for the plan, "Plan 45 m" or "Keep 30 m".

The length learned here and in Focus is the same value (`LearnedLength`).

### Share and save
- **Share:** "My week, Dec 20 – 26 / 11 of 12 tasks / 9 h 40 m done". Chips "Numbers only" and "With projects". Copy or Share. Never names of tasks.
- **Save as a file:** CSV with one row for each done task: date, name, project, planned minutes, real minutes, moved.

## 7. Conditions
| When | What happens |
|---|---|
| Fewer than 3 planned days | "Your first look back is on Sunday" and "1 of 3 days planned" |
| A task takes 20% longer than planned, over 4 or more timed runs in 4 weeks | Fix: "Plan 45 m" changes the default length for that task |
| 3 or more tasks moved, and 60% of them were planned after 3 PM | Fix: "Keep 30 m free" adds a break at 4:30 PM on work days |
| Not now | The card is hidden. Undo brings it back |
| No fix left | "Nothing to change" |
| Older weeks and months | No fixes, because they are only useful now |
| Day off or rest day | "Off" on the chart. Not counted against the user |
| Whole week off | "You took this week off". No chart |
| Current week or month | "so far" in the headline |
| Before the first day of use, or after today | The arrow is off |
| Total over 100 hours | Whole hours only |
| History | Free and without a limit. The arrows go back to the first day of use |
| ⋮ menu | Share, Sunday reminder, Save as a file, How this is counted, Plan your week |

## 8. Data
**Reads:** `DailySummary`, done tasks, sessions, moves, came-up blocks, habits, days off. **Writes:** learned lengths, one break rule, hidden cards, the setting of the Sunday reminder.

## 9. Android and Compose notes
- Chart: Vico `ColumnCartesianLayer` with `StackKeyProvider.Stacked`, two series (done, moved), `zoomEnabled = false`, `CartesianMarkerController.rememberToggleOnTap()`. Show the picked value below the chart, not in a floating bubble.
- No screen reader text was found in Vico's code. Add a `semantics` description with the values, or a list behind the chart.
- Year and habit squares: `HeatMapCalendar` from kizitonwose. The squares are small, so also support TalkBack by month.
- Progress bars and dots are plain Compose. No library needed.
- Do the sums in Room with `GROUP BY` date and keep a small daily summary table. Do not load a year of tasks into memory.
- Store dates as local dates, so a time zone change does not move old days.
- Fix rules are pure Kotlin with unit tests. No AI and no server.
- Save as a file: CSV through the system file picker (`ACTION_CREATE_DOCUMENT`), no permission needed.
- Sunday reminder: a normal notification through WorkManager. It does not need an exact alarm.

## 10. Done when
- [ ] The numbers of a week are the sum of its days, a month the sum of its days, a year the sum of its months.
- [ ] A day off changes no percentage and is never shown as empty work.
- [ ] A year with 3,000 tasks opens in under half a second.
- [ ] Both suggestions can be undone, and do not come back after "Not now".
- [ ] TalkBack reads every column with its value.
- [ ] A user on the first day sees the "First days" page, not empty charts.

## 11. Not in this version
A score, badges, comparing with other people, goals, advice written by an AI, notes about the week.
