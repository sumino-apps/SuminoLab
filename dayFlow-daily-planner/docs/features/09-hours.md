# 09 · Hours: "Your shifts are blocks"

**In one line:** when the user works, in three ways: the same every day, by weekday, or in a rotating pattern of day and night shifts.
**Question it answers:** "Does the app know when I work?" Every plan in the app depends on this page.

## 1. Where it starts and ends
Settings > Hours, Calendar > ⋮ > Hours, and any break > Breaks on other days. Back returns to the page before. With changes that are not saved: dialog.

## 2. Screens
| Screen | Board | State |
|---|---|---|
| Same every day | `WorkHours.dc.html` | the component itself |
| By day | `WorkHours-ByDay.dc.html` | `byday` of `WorkHours` |
| One weekday | `WorkHours-DayEdit.dc.html` | `dayedit` of `WorkHours` |
| Break | `WorkHours-Break.dc.html` | `brk` of `WorkHours` |
| Rotating | `WorkHours-Rotating.dc.html` | `turn` of `WorkHours` |
| Patterns | `WorkHours-Patterns.dc.html` | `patterns` of `WorkHours` |
| Your own pattern | `WorkHours-Own.dc.html` | `custom` of `WorkHours` |
| Shift times | `WorkHours-Shift.dc.html` | `shift` of `WorkHours` |
| 5 weeks | `WorkHours-Weeks.dc.html` | `month` of `WorkHours` |
| Change one day | `WorkHours-OneDay.dc.html` | `swap` of `WorkHours` |
| Tasks that no longer fit | `WorkHours-Check.dc.html` | `check` of `WorkHours` |
| Saved | `WorkHours-Saved.dc.html` | `saved` of `WorkHours` |
| Back without saving | `WorkHours-Discard.dc.html` | `leave` of `WorkHours` |

Every text, icon, color and size on them: `../screens/09-hours.md`.

## 3. Layout
Headline and line, then Segments **Same · By day · Rotating**, then the content of the mode, "Save" at the bottom.

| Mode | What |
|---|---|
| Same | One start and end, the days you work, breaks, and days that are different |
| By day | One block for each weekday. Tap it to change the hours or turn the day off |
| Rotating | A pattern of day, night and off days that repeats, then the next 7 days as blocks |

| Mode | Headline | Line | Content |
|---|---|---|---|
| Same | 9:00 AM – 6:00 PM | Monday to Friday, 45 h a week | Two cards Start and End · seven round weekday buttons · Breaks · "Days that are different" |
| By day | 41 h a week | 5 work days. Tap a day to change it. | One block for each weekday, "10:00 AM – 6:00 PM · 8 h" or "Off" |
| Rotating | Today is a day shift | Nights from tomorrow. | The pattern as a row of day cells with weekdays, "Wrong? Tap the shift you have today." · Next 7 days as blocks, See 5 weeks · Shift times · Sleep after a night · 30 m break |

The line for Rotating names the next change: "Nights from Thu, Dec 31", "Off from tomorrow", "Days from Mon, Jan 4", or "The same every day."

### Colors
Day shift: primary container with a sun. Night shift: a deeper blue (secondary fixed dim) with a moon. Sleep: surface container highest with a bed. Off: surface container. The only highlight is the pill on the day you are on. Rules: `../COLOR_RULES.md`.

### Patterns
4 on, 4 off · 2 days, 2 nights, 4 off · 2-2-3 · Week of days, week of nights · Make your own (2 to 28 days, tap a day to switch between day, night and off).

## 4. Step by step
- **Same hours:** tap Start → sheet with start, end and chips 4, 8, 9 h → Done → Save.
- **One weekday is shorter:** By day → tap Friday → "Every Friday" → change the end → Done → Save.
- **Shift worker:** Rotating → Change → pick a pattern → the row shows the pattern with weekdays → tap the cell that is today's shift → check the next 7 days → Save.
- **A swap with a colleague:** tap the day in the 7 days or in 5 weeks → Day shift, Night shift or Off → "Only this day".
- **Tasks no longer fit:** Save → "4 tasks need a new time" with old and new time for each → Move them or Leave them → "Hours saved. 4 tasks moved", Undo.

## 5. Every tap
| Tap | Result |
|---|---|
| Same, By day, Rotating | Changes the page |
| Start, End, a weekday, a shift | Sheet with times, Done |
| Pattern: Change | Sheet, one tap. Make your own opens the editor for it |
| Shift you have today | Moves the pattern to fit |
| See 5 weeks, a day | Sheet: only this day, one tap |
| Break, Add a break | Sheet: name, times, Remove, Done |
| Save | "Hours saved". If tasks no longer fit: Sheet with Leave them or Move them |
| Back with changes | Dialog: Discard changes? |

Back, sheets and dialogs follow `../INTERACTIONS.md` §2 and §3 unless it is written here.

## 6. Logic
- **The pattern** is a text of D, N and O, for example `DDNNOOOO`, plus the date of its first day. The shift of a date is the character at (days since the first date) modulo (length of the pattern). It works for dates before the start too.
- **"Tap the shift you have today"** moves the first date so that today is that cell.
- **A night shift** belongs to the date it starts on. 7:00 PM to 7:00 AM is stored as 1140 to 1860.
- **Sleep:** from 1 h after the shift for 7 h, on the next date. 7:00 AM → 8:00 AM to 3:00 PM.
- **Default shift times:** day 7:00 AM to 7:00 PM, night 7:00 PM to 7:00 AM.
- **Save checks the planned tasks** of the next 21 days. A task no longer fits if a work task is outside a shift, or if any task is inside sleep. For each one, look for the nearest free time before or after the old time, in steps of 15 m, never in the past. Work tasks: inside a shift. Other tasks: outside work and sleep, between 8:00 AM and 10:00 PM. Nothing in 21 days: Waiting.
- ◆ A task counts as a work task if its Hours setting is "Work hours". In the prototype it is the project "Work".
- **Leave them:** the hours are saved, the tasks stay. If today is affected, Today shows them as "needs a new time".
- **Same and By day** also check the tasks after Save, with the same sheet ◆.

## 7. Conditions
| When | What happens |
|---|---|
| The pattern does not match today | Each day of the pattern shows its weekday. Tap the shift you have today |
| Change one day (a swap, a sick day) | Tap it in the 7 days or the 5 weeks. Only that day changes. It says "Only this day", and has a pencil in the 5 weeks |
| The pattern or today's position changes | One-day changes are cleared, because they no longer match |
| Back with changes that are not saved | "Discard changes?" with Discard and Keep editing |
| Night shift | Belongs to the day it starts on: "7:00 PM – 7:00 AM, Thu" |
| Sleep after a night | 1 to 8 hours after the shift is kept free, shown as its own block. Can be turned off |
| Change a shift time | Every shift of that kind changes. 8, 10 and 12 hours are one tap |
| Save, and some planned tasks no longer fit | "4 tasks need a new time", with the new and the old time for each. Move them, or Leave them |
| Where they go | Work tasks: the nearest time inside a shift. Other tasks: the nearest free time outside work and sleep, 8 AM to 10 PM. Never in the past |
| No room in 3 weeks | The task goes to Waiting |
| Shift length | 2 to 16 hours, in steps of 30 m |
| Break | 15 m to 3 h. With rotating hours it sits in the middle of the shift, because the clock time changes |
| Last work day is turned off | Not possible, at least one day stays on |
| Break without a name | Done is off |

## 8. Data
**Reads and writes:** `WorkSchedule`, `ScheduleChange`, `BreakRule`. Moves tasks with cause HOURS. After Save, alarms, widgets and all free times are worked out again.

All changes on this page are a draft until Save. Changing the mode does not delete the values of the other modes.

## 9. Android and Compose notes
- Store the pattern as a string (`DDNNOOOO`), a start date and a map of one-day changes. `hoursFor(date)` is a pure function used by Replan, Calendar, Find times and widgets.
- Count positions with `ChronoUnit.DAYS`, never with milliseconds. Otherwise the pattern slips by a day when daylight saving time changes.
- If shifts are shown in Calendar later, use a line of text with the sun or moon. The blocks there are tasks and events.
- Reminders and widgets have to be updated after a save.
- Use the same three-way choice in onboarding later, if the owner wants it there.

## 10. Done when
- [ ] The pattern is right for 5 years, over both changes of the clocks and a leap year.
- [ ] A night shift is one block, and Today still belongs to it at 3:00 AM.
- [ ] Tapping today's shift changes the row, the 7 days and the 5 weeks at once.
- [ ] Back without changes does not ask, Back with changes does.
- [ ] No moved task is in the past, on another task, or in sleep.
- [ ] The last work day cannot be switched off.

## 11. Not in this version
More than two kinds of shifts, two shifts on one day, pay or overtime, sharing the plan of shifts, reading shifts from a photo, holidays of the region.
