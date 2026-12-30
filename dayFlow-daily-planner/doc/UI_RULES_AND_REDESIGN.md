# UI rules and redesign plan: Dayshift (DayFlow)

Date: 28 Dec 2026. Rules taken from the Dual Camera, ScriptTake, Water Reminder and InkPad canvases (`docs/CLAUDE.md` in each).
Canvas: one page, "App UI", holds every app screen. The new Today and Replan boards sit at the bottom under "New idea".

## Decisions (28 Dec 2026)

- One canvas page for the whole app UI. A separate page comes later, only for exploring other UI ideas.
- No paywall for now. Paywall and "free Replan used" screens removed, with every Pro label in Settings, Repeat, Space between tasks, Terms, Privacy and Done. This overrides the day-0 paywall in `MVP_PLAN.md` and `REVENUE_MODEL.md` for the UI.

## 1. What did not match

| Area | Other Sumino projects | Old Dayshift screens |
|---|---|---|
| Color and type | Stock Material 3 light, `#0B57D0`, Roboto, Roboto Mono for times | Teal `#006A6A`, Poppins, 12dp buttons |
| Main screen | One hero visual (Water Reminder: progress ring) | Stacked grey cards, no hero |
| System bars | Status bar 24dp and gesture bar 24dp drawn on every screen | Blank space at the top, no bars |
| Canvas build | One component per screen, state boards import it | Separate static file per state |
| Behavior | Sheets, dialogs, undo work in place | Links only |
| Market | US / Tier 1 copy and dates (Mon, Dec 28) | "Mon, 28 Dec", "Holidays in India", India price line |
| Rating | No question before the review card | "Enjoying Dayshift?" with stars |

## 2. UI rules for this project

- Stock Material 3 components only. Light scheme. Primary `#0B57D0`, container `#D3E3FD`, surface `#F8F9FF`, nav `#ECEEF5`.
- Buttons 40dp full shape, chips 32dp / 8dp, sheets and dialogs 28dp, snackbar 4dp, top bar 64dp, nav bar 80dp.
- Screen frames 390 x 844 with square corners. Status and gesture bars on every screen. Real app uses `WindowInsets`.
- Touch targets 48dp. Amounts and times never cut off. Layouts must survive long text and 200% font.
- Undo for every move, complete and delete. Destructive action is never the main button.
- No brand words, no promises ("works offline"), no rating question.

Day arc colors: task `#0B57D0`, event `#4C5E7D`, break `#B3C8EB`, free `#E1E2EA`, past `#C3C6CF`, over `#F2B63C`, done `#146C2E`.
Over is the only new color; red stays for errors and delete.

## 3. Replan rules (used by the new screens)

1. Place tasks only inside working hours and only after the current time.
2. Never place over calendar events, breaks, fixed-time or locked tasks.
3. Order: locked, times the user picked, then due date (earliest first; no date last).
4. Each task takes the first gap that holds its full length. No gap today: first gap on the next day.
5. A task needs a new time when its slot has passed or an event now overlaps it.
6. Nothing moves before Apply. Each move shows old time, new time and the reason. Undo after Apply.
7. Low energy only changes "Up next". A lighter day opens the same preview.

These differ from `FULL_FEATURE_LIST.md` section 7: priority is not used yet (due date only), and energy is used only in the lighter-day preview.

## 4. Open decisions

- Name: DayFlow is taken. Dayshift is used on the canvas but its availability is not checked.
- Working days are treated as every day in the prototype. Weekend rule for Replan still needed.
- Personal tasks (Gym 7 AM) need their own time window if they may go outside working hours.
- Splitting long tasks across gaps: not done now.

## 5. Order of work

1. Whole app UI on one page (done)
2. Separate page to explore UI ideas, then pick a direction
3. Apply the picked direction: Today and Replan, Calendar, Tasks, task editor
4. Focus, Insights
5. Startup, permissions by Android version, reminders, widget
6. Settings
7. Remove the old screens after approval
