# APP_FLOW.md: the map of the app

> Every page, in the order the user meets it, with its one idea and its ways in and out. How a page works in detail: `features/`. What Back does, and all ways in from outside: `INTERACTIONS.md` §3 and §6.

## 1. The flow

```text
First start    Splash > Privacy > Onboarding > Today
Later starts   Splash > Today
Every day      Morning notification > Today > Focus > Evening notification
Every week     Sunday reminder > Insights > Plan your week
Tabs           Today | Calendar | Tasks | Insights
```

```text
Today      > Focus, Habits, Task editor, Hours, Settings
Calendar   > Task editor, Plan your week, Hours, the phone's calendar
Tasks      > Task editor, Ready-made lists, From another app
Insights   > Calendar (that day), Plan your week
Settings   > Hours, Reminders, Your data > From another app, Send feedback, About
Focus      > Insights
```

## 2. The pages

| # | Page | The idea | Opens from | Kind |
|---|---|---|---|---|
| 1 | Splash and privacy | Three blocks fall into line | The app icon. Privacy only on the first start | Page |
| 2 | Onboarding | Your first day | Continue on the privacy page | One page, 6 steps |
| 3 | Today | The day is the screen | First tab. Every later start | Tab |
| 4 | Morning and evening | One look, one tap | Its notification | Page |
| 5 | Focus | The task is the timer | Today: Up next, or ⋮ | Page |
| 6 | Habits and routines | One block a day | Today: ⋮ | Page, with a page for each routine |
| 7 | Calendar | Which day is free | Second tab | Tab |
| 8 | Plan your week | Put 3 things first | Calendar: ⋮, Insights: ⋮ | 2 steps and an end |
| 9 | Hours | Your shifts are blocks | Settings, Calendar: ⋮, any break | Page |
| 10 | Tasks | Waiting for a time | Third tab | Tab, with pages for projects, archive, scan |
| 11 | Task editor | See where it lands | Edit and More details in Today, Calendar and Tasks | Page |
| 12 | Ready-made lists | A countdown to the big day | Tasks: ⋮ > Add many tasks | Page, with a page for each list |
| 13 | From another app | See your first task before you bring the rest | Tasks: ⋮ > Add many tasks, Settings > Your data | Up to 5 steps |
| 14 | Insights | What to change next | Fourth tab | Tab |
| 15 | Reminders and permissions | Proof, not a promise | Settings, and after saving a reminder | Page and questions |
| 16 | Widgets | The day on the home screen | Outside the app | Widgets, tile, shortcuts |
| 17 | Settings | Value under the name, nothing else | Today: ⋮ | Page, with Your data, Send feedback, About |

## 3. Decision at the start

| Terms accepted | Onboarding finished | Opened from | Goes to |
|---|---|---|---|
| No | | anything | Privacy, then onboarding, then Today |
| Yes | No | anything | Onboarding, at the step where it was left |
| Yes | Yes | the icon | Today |
| Yes | Yes | notification, widget, shortcut, tile, share | That page, with Today below it |

## 4. The big states of the app

| State | Effect everywhere |
|---|---|
| No calendar permission | No events. Today, Calendar and all plans use tasks and breaks. One card in Calendar offers it |
| No notification permission | Reminders are saved and cannot ring. The Reminders page and the row in Settings say so |
| Exact time off | All times of reminders say "about" |
| Day off | Today shows only events. No reminders except for events. Habits are skipped |
| Rest day | Nothing is planned by the app. The user can |
| Focus or a routine is running | A blue block in Today or Habits, a notification, "Now" on the Up next card |
| A preview is open | Nothing is saved. A tap on a tab keeps it open |

## 5. Order of work on the canvas
One canvas page for each feature, in the order above. The old design is on hold and is not part of the app: `screens/README.md`.
