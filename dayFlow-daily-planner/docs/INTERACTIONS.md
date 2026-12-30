# INTERACTIONS.md: Dayshift

> The rules that hold on every page: which surface, what Back does, how taps behave, ways in from outside. Final audit: Dec 29, 2026.
> What every single tap does: "Every tap" in the file of the feature, in `features/`. Colors: `COLOR_RULES.md`.

**How to read it:** if the code and this file disagree, one of them is wrong. Fix it before moving on.

## 1. Which surface for what

| Surface | Use it for | Never for | Closes with |
|---|---|---|---|
| **Page** | A place with its own content, or a job with more than one step | One choice | Back, or its own last button |
| **Bottom sheet** | Options for the thing that was tapped, a short form, a list to pick from, an explanation before Android's settings | A yes or no question about losing something | Swipe down, a tap outside, Back |
| **Dialog** | A question that has to be answered: something is lost, replaced, or cannot be undone. Also Android's own permission questions | Options, forms | Its buttons, a tap outside, Back. The last two mean "do nothing" |
| **Date and time dialog** | Pick a date, pick a time (stock Material 3) | | Cancel, OK, Back |
| **Menu (⋮)** | Things for the whole page | Options for one task | A choice, a tap outside, Back |
| **Snackbar** | "It happened", with Undo when it can be taken back | Errors the user has to fix | By itself. Longer with TalkBack |
| **Card in the page** | A problem that stays until it is fixed, such as "Notifications are off" | News, tips | Its button, or Not now |

**All dialogs in the app** (there are no others):

| Dialog | Buttons |
|---|---|
| Discard this task? / Discard changes? (task editor, Hours) | Discard, Keep editing |
| Delete a repeating task? | Only this one, This and all later ones, Cancel |
| Restore this backup? | Cancel, Restore |
| Delete everything? | Delete (red), Keep it |
| Pick a date, Pick a time | Cancel, OK |
| Android: notifications, calendar | Allow, Don't allow |

## 2. Rules for every sheet

| When | What happens |
|---|---|
| A list with one choice (radio) | A tap picks it and closes the sheet. There is no Done button |
| More than one setting, a stepper or a calendar | Changes show at once, and Done closes the sheet |
| Closed by swiping, tapping outside or Back | The same as Done for settings. A form is not sent |
| A form with something typed in it | The text stays, and is there again when the sheet is opened next. It is gone when the app is closed. No "Discard?" question for a sheet |
| A sheet opens another sheet | It replaces the first one. Back closes both and goes to the page, not to the first sheet. Only "5 weeks" in Hours comes back after a day was changed |
| The main button cannot work yet | It is off, and it becomes active as soon as it can work. Never an error after the tap |

## 3. Rules for Back
Back is Android's gesture or button. The arrow at the top does the same.

| Where | What Back does |
|---|---|
| A keyboard, menu, sheet or dialog is open | Closes only that, in this order: keyboard, dialog, sheet, menu |
| Today, nothing open | Leaves the app |
| Calendar, Tasks or Insights | Goes to Today |
| A page opened from another page | Goes back to that page, to the same place in the list |
| A plan that is not saved yet (Replan, Find times, day off) | The same as Cancel. Nothing changes |
| A step in a flow (onboarding, Plan your week, From another app) | One step back. What was entered stays |
| Search in Tasks | Closes search. The list is where it was |
| Select in Tasks | Ends the selection |
| Calendar with the month open | Closes the month |
| Focus or a routine is running | Goes back, and the time keeps running |
| The task editor or Hours, with changes that are not saved | "Discard changes?" Without changes it just goes back |
| Send feedback | Goes back. Text and topics stay until the app is closed |
| The last page of a flow ("Your week is set", "Done in 58 m", "93 tasks are here") | Goes to where the flow started, never back into the flow |
| The privacy page, and the first page of onboarding | Leaves the app. The same page comes next time |
| Android's settings, the store, the browser, the email app | Comes back to the page that opened it. Permissions are checked again |
| Opened from a notification, widget, shortcut or tile | Goes to Today, then leaves the app |

**X or arrow?** An arrow on a page you came to. An X on something you can break off: the task editor, a selection, a scan, Plan your week, the evening page. A chevron down for a running timer, because it goes on. **No icon when a button at the bottom does the same**, for example Cancel in a plan.

## 4. Rules for taps

| What | Tap | Also |
|---|---|---|
| Block or card of a task | The sheet for that task | Long press: selects it in Tasks, drags it in the grid of Calendar |
| Circle on a task | Done, with Undo. It never opens the sheet | Tap again: not done |
| Done task | A sheet: Not done, Do it again, Delete | |
| Break | A sheet: Change time, Skip it today, Breaks on other days | Only that day changes |
| Calendar event | A sheet. The event itself is changed in the calendar app | Cannot be dragged |
| Free time | New task at that time, or what is waiting and fits | |
| Block in a plan that is not saved | Only what the plan moves can be tapped: another time | The rest is not a button |
| + | The short "New task" sheet, the same in Today, Calendar and Tasks | More details opens the editor |
| Row with a value | A sheet, or a page if it needs more room | |
| Row with ↗ | Leaves the app | |
| Tab that is already open | Scrolls to the top. In Calendar it also goes to today | |
| Days and blocks in the future (habits, Insights) | Not a button | |

**After it happened:** done, moved, deleted, added, planned, archived, skipped: always a snackbar with Undo. A setting needs no message, because its new value is on the row.

## 5. Where things sit

| Part | Position |
|---|---|
| Main button | At the bottom, 48dp, full width. With a second button: the second one on the left, outlined |
| + | Bottom right, above the bottom bar. Beside the main button when there is one |
| Undo | In the snackbar, above the buttons. It never covers the main button |
| ⋮ | Top right, only on the four tabs. Options for one thing are in its sheet |
| Bottom bar | On the four tabs, and while one of their plans is open. Not on other pages |
| Settings | Only in Today > ⋮. One place for everyone to learn |
| Snackbar and + on the same screen | The snackbar is above it |

If a tab is tapped while a plan is open, the plan stays open. When the user comes back it is worked out again, if the time or the tasks have changed.

## 6. How the pages connect

```
Splash > Privacy > Onboarding > Today
Today      > Focus, Habits, Task editor, Hours, Settings
Calendar   > Task editor, Plan your week, Hours
Tasks      > Task editor, Ready-made lists, From another app
Insights   > Calendar (that day), Plan your week
Settings   > Hours, Reminders, Your data, From another app, Send feedback, About
```

| From outside | Opens | Back goes to |
|---|---|---|
| Reminder: the text | Today, with the sheet of that task | Leaves the app |
| Reminder: Start | Focus, running | Today |
| Reminder: Snooze, Done, Skip today | Stays closed. The notification says what happened, with Undo for 10 seconds | |
| Reminder: Find a new time | Today with the new plan | Today |
| Focus notification: the text | Focus | Today |
| Focus notification: Pause, Go on, +5 m, Done | Stays closed, and the notification changes. Done has Undo | |
| Morning: See the day | The morning page | Today |
| Evening: Move them | Stays closed. The notification says "2 tasks moved to tomorrow", with Undo | |
| Evening: Take a look | The evening page | Today |
| Sunday reminder | Insights, last week | Today |
| Widget: headline | Today | Leaves the app |
| Widget: circle | Done, right there | |
| Widget: Up next / ▶ | Focus, "What's next?" / Focus, running | Today |
| Widget: Up next when all is done | Calendar, tomorrow | Today |
| Widget: Replan | Today with the new plan | Today |
| Widget +, shortcut Add a task, tile New task | The task editor. After Add it closes and the user is back where they were | |
| Shortcuts Focus, Habits, Calendar | That page | Today |
| Text shared from another app | One line: the task editor. More lines: Paste a list | The other app |

## 7. Screen by screen
What every tap does is in the feature file, under "Every tap":

[Splash and privacy](features/01-splash-and-privacy.md) · [Onboarding](features/02-onboarding.md) · [Today](features/03-today.md) · [Morning and evening](features/04-morning-and-evening.md) · [Focus](features/05-focus.md) · [Habits and routines](features/06-habits-and-routines.md) · [Calendar](features/07-calendar.md) · [Plan your week](features/08-plan-your-week.md) · [Hours](features/09-hours.md) · [Tasks](features/10-tasks.md) · [Task editor](features/11-task-editor.md) · [Ready-made lists](features/12-ready-made-lists.md) · [From another app](features/13-from-another-app.md) · [Insights](features/14-insights.md) · [Reminders and permissions](features/15-reminders-and-permissions.md) · [Widgets, shortcuts, tile](features/16-widgets.md) · [Settings, feedback, About](features/17-settings.md)

## 8. The audit of Dec 29, 2026
Every control on every board of the new UI was tapped by a script, and each result was compared with this file.

| Found | Fixed |
|---|---|
| A tap on a break did nothing, in Today and in Calendar | Sheet with Change time, Skip it today, Breaks on other days |
| A tap on a done task did nothing, in three tabs | Sheet with Not done, Do it again, Delete |
| + opened a sheet in Today and Tasks, but the full editor in Calendar | The same short sheet in all three |
| A task in Calendar had no way to change its time | Change time, with Waiting as a choice |
| "Your week is set": Done went back to step 1 | Goes to Calendar |
| Calendars, and Morning and evening, in Settings left the user on another page | Both are sheets in Settings |
| Hours could be left without a question, and changes were lost | Dialog: Discard changes? |
| Leaving a running routine: Habits did not show that it was running | The routine is blue and says the step |
| The Up next card opened "What's next?" while something was running | Opens the running timer |
| Buttons in the Focus and reminder notifications led nowhere | They work in the notification, with Undo |
| Two buttons for the same thing: X and Cancel in a plan, X and Done at the end, arrow and Back in From another app | One of them is gone |
| Some lists closed on a tap, others needed Done | One rule, §2 |
| Restore and Delete everything asked in a sheet, the editor in a dialog | All such questions are dialogs |
| Delete in the editor asked first, everywhere else it had Undo | Undo everywhere. Only a repeating task asks |
| After Add or Delete in the editor there was no message | Snackbar with Undo in Tasks |
| Blocks and days that cannot be tapped looked like buttons to TalkBack | They are not buttons any more |
| Archived things could not be deleted. Own lists could not be changed or deleted. Own templates had no name and could not be deleted | Added |
| A template said "1 task added" and lost the others | "1 task added, 2 wait in Tasks" |
| No free gap this week: a new task came back as late | It goes to Waiting |
| Week in Repeat started on Monday, everywhere else on Sunday | The same order everywhere |
| Energy was asked on a morning without tasks | Only shown when there are tasks |
| The doctor's address was different in two tabs, and one text said "Inbox" | One address, "Waiting" |

## 9. Build notes
- **Navigation Compose**, one `NavHost`. The four tabs are top-level: `popUpTo(startDestination) { saveState = true }`, `launchSingleTop`, `restoreState`. So Back from a tab goes to Today, and each tab keeps its place. Today is always at the bottom of the back stack.
- **Up and Back are the same call** (`popBackStack()`). Never write a fixed target for a back arrow. In the canvas the arrows have one, because a board does not know where it was opened from.
- **From outside:** build the back stack with Today below the page (`NavDeepLinkBuilder`, or `TaskStackBuilder`). Exception: Add from a widget or tile ends with `finish()` after saving.
- **Own Back:** `BackHandler(enabled = …)` only where §3 needs it: a plan that is open, a selection, search, the open month, unsaved changes. Enabled only then, or predictive back stops working everywhere.
- **Sheets:** `ModalBottomSheet`, `skipPartiallyExpanded = true`, one sealed `Sheet` type for each page in its `UiState`. One sheet at a time, never two on top of each other.
- **Dialogs:** `AlertDialog`. `onDismissRequest` always means "do nothing".
- **Typed text in sheets:** in `SavedStateHandle`, so it survives a closed sheet and a process that was killed.
- **Undo:** the use case returns what it changed, the `ViewModel` keeps it until the snackbar is gone. The database is written at once, Undo writes it back. Not the other way round, or a closed app would lose the change.
- **Double taps:** Apply, Add and Save ignore a second tap until the first one is finished.
- **Not a button:** leave out `clickable`, do not use `enabled = false`. TalkBack then reads the block as text.
- **Touch targets:** `minimumInteractiveComponentSize()`. The squares in Habits are 45 × 32dp to look at, and 48dp high to touch.
- **TalkBack:** what needs a long press or a drag is also in the sheet, and as `customActions`.
- **Tests:** one Compose UI test for each row of "Every tap" in the feature files, named after it. Back has its own test for every row in §3.

Sources: [Principles of navigation](https://developer.android.com/guide/navigation/principles), [Predictive back](https://developer.android.com/guide/navigation/custom-back/predictive-back-gesture), [Custom back](https://developer.android.com/guide/navigation/custom-back)
