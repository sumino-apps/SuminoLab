# Screen reference

One file for each feature. Every board of the new UI is listed with every element on it: exact text, icon, color, text style, size and position. Made by a script from the finished screens, so it is exact. The feature files say why and how, these files say what is there.

## How to read a line
```text
button [on] · "30 m" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 84×32 · 98,584 84×48
```
| Part | Meaning |
|---|---|
| `button`, `checkbox`, `switch`, `radio`, `tab`, `text field`, `heading`, `text`, `icon`, `box` | What it is. `box` is only a surface or a shape |
| `[on]`, `[open]`, `[disabled]` | State. `[disabled]` on a block means: cannot be tapped here |
| `"30 m" labelLarge onSecondaryContainer` | Text, Material text style, color. Several texts are separated by a bar |
| `icon check` | Name in Material Symbols Outlined. `(filled)` = fill 1 |
| `says "…"` | What TalkBack reads |
| `fill`, `border`, `r8` | Background, border width and color, corner radius |
| `drawn 84×32` | What is visible, when the touch area is larger |
| `98,584 84×48` | x, y, width, height in dp on a canvas of 390 × 844 |

- Two spaces in front: inside the box above it.
- A sheet, dialog or menu is listed alone. The page behind it does not change.
- `Like "Too full", with these changes`: `+` is new or different, `-` is gone.
- `5 × button 45×32`: several of the same size in a row.
- y can be larger than 844: the page scrolls. The bottom bar and buttons stay in place.

## What to take from it, and what not
- **Take:** texts, icons, order, what is grouped, which text style and color role, touch sizes.
- **Do not copy positions as fixed offsets.** Build with `Column`, `LazyColumn`, padding and weights. The numbers are there to check the result.
- **Sample data:** the date is always Tuesday, December 29, 2026, and the time is usually 10:40 AM. Task names, numbers and calendars are examples. Different pages have slightly different samples.
- Lines, chart axes and other drawings without text are not listed. Their rules are in the feature files.

## The boards themselves
The same screens are in the design project as `project/<Board>.dc.html`. They are HTML prototypes, not app code. If you open one:
- A small file with `<dc-import name="DayHome" preset="full">` is one state of the component `DayHome`. The real content is in `DayHome.dc.html`, and `preset` picks a case in its `start()` function.
- `{{ name }}` is a value from the script at the end of the file, `<sc-for>` a list, `<sc-if>` a condition.
- The script holds the demo logic. It is right about rules and texts, but it uses sample data and a fixed clock. Do not translate it line by line.

**Only these components belong to the app:** StartApp, FirstDay, DayHome, DayCheck, DayCheckNote, FocusTime, FocusNote, HabitHome, CalendarHome, WeekPlan, WorkHours, TaskList, TaskEdit, ReadyLists, BringTasks, LookBack, ReminderHome, ReminderAsk, ReminderNote, WidgetHome, SettingsHome, SendFeedback, AboutApp, StatusBar, GestureBar, and DesignSystem for the colors.

**Everything else is the old design and on hold:** all other boards, among them `Today-*`, `V2Today*`, `Tasks-*`, `Task-*`, `Replan-*`, `Calendar-*`, `Focus-*`, `Insights*`, `Onboarding-*`, `Perm-*`, `Set-*`, `Settings*`, `Widget*`, `Reminder-Notification`, `DS-*` and `Main`. Do not read them, do not build them, do not mix them in.
