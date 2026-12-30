# Screen reference 10: Tasks

> Made by a script from the finished boards. Behavior, logic and rules: `../features/10-tasks.md`. How to read these lines: `README.md` in this folder.

## Waiting
Board `TaskList.dc.html`

```text
text · "Tasks" titleLarge onSurface · 24,43 58×25
button · icon search onSurfaceVariant · says "Search" · 286,32 48×48
button · icon more_vert onSurfaceVariant · says "More options" · 338,32 48×48
tab [on] · "Waiting 6" labelLarge primary · 0,88 130×48
tab · "Planned" labelLarge onSurfaceVariant · 130,88 130×48
tab · "Done" labelLarge onSurfaceVariant · 260,88 130×48
heading · "6 h 30 m waiting" headlineMedium onSurface · 24,158 205×33
text · "6 tasks have no time yet." bodyLarge onSurfaceVariant · 24,199 176×19
box · border 1 outline, r12 · 24,245 342×56
  button · "Renew car insurance" labelLarge onSurface | "30 m · Due Thu · Home" bodySmall onSurface · says "Renew car insurance, 30 m" · 25,246 292×54
  checkbox · icon radio_button_unchecked onSurface · says "Mark done: Renew car insurance" · 317,246 48×54
box · border 1 outline, r12 · 24,309 342×56
  button · "Prepare the Q1 budget" labelLarge onSurface | "2 h · Due Fri · Work" bodySmall onSurface · says "Prepare the Q1 budget, 2 h" · 25,310 292×54
  checkbox · icon radio_button_unchecked onSurface · says "Mark done: Prepare the Q1 budget" · 317,310 48×54
box · border 1 outline, r12 · 24,373 342×56
  button · "Book flights to Denver" labelLarge onSurface | "45 m · Due Fri" bodySmall onSurface · says "Book flights to Denver, 45 m" · 25,374 292×54
  checkbox · icon radio_button_unchecked onSurface · says "Mark done: Book flights to Denver" · 317,374 48×54
box · border 1 outline, r12 · 24,437 342×56
  button · "Read chapter 3" labelLarge onSurface | "1 h · Study" bodySmall onSurface · says "Read chapter 3, 1 h" · 25,438 292×54
  checkbox · icon radio_button_unchecked onSurface · says "Mark done: Read chapter 3" · 317,438 48×54
box · border 1 outline, r12 · 24,501 342×56
  button · "Fix the bike" labelLarge onSurface | "45 m · Home · #weekend" bodySmall onSurface · says "Fix the bike, 45 m" · 25,502 292×54
  checkbox · icon radio_button_unchecked onSurface · says "Mark done: Fix the bike" · 317,502 48×54
box · border 1 outline, r12 · 24,565 342×56
  button · "Clean the garage" labelLarge onSurface | "1 h 30 m · Home · #weekend" bodySmall onSurface · says "Clean the garage, 1 h 30 m" · 25,566 292×54
  checkbox · icon radio_button_unchecked onSurface · says "Mark done: Clean the garage" · 317,566 48×54
button · "Find times" labelLarge white · icon event_available white · fill primary, r24 · 24,672 270×48
button · icon add onPrimaryContainer · says "Add a task" · fill primaryContainer, r16 · 310,668 56×56
box · says "Main" · fill surfaceContainer · 0,740 390×80
  button · "Today" labelMedium onSurfaceVariant · icon today onSurfaceVariant · 8,740 94×80
  button · "Calendar" labelMedium onSurfaceVariant · icon calendar_month onSurfaceVariant · 102,740 94×80
  button · "Tasks" labelMedium onSurface · icon checklist(filled) onSurface · 195,740 94×80
  button · "Insights" labelMedium onSurfaceVariant · icon bar_chart onSurfaceVariant · 288,740 94×80
```

## New plan
Board `TaskList-Plan.dc.html`, state `plan` of `TaskList`

```text
text · "New plan" titleLarge onSurface · 24,43 91×25
heading · "6 tasks placed" headlineMedium onSurface · 24,89 180×33
text · "Across 3 days. Nothing is saved yet." bodyLarge onSurfaceVariant · 24,130 256×19
heading · "Today" titleMedium onSurface · 24,178 43×19
text · "1 h 20 m free" bodyMedium onSurfaceVariant · 284,180 82×16
text · "5:00 PM" bodySmall onSurfaceVariant · 24,226 51×14
box · fill primaryContainer, r12 · 92,212 274×56
  button · "Renew car insurance" labelLarge onPrimaryContainer | "30 m · Due Thu · Home" bodySmall onPrimaryContainer · says "Renew car insurance, 30 m, 5:00 PM" · 93,213 224×54
  icon · icon schedule onPrimaryContainer · 331,230 20×20
heading · "Wed, Dec 30" titleMedium onSurface · 24,290 89×19
text · "1 h 30 m free" bodyMedium onSurfaceVariant · 284,292 82×16
text · "11:30 AM" bodySmall onSurfaceVariant · 24,338 58×14
box · fill primaryContainer, r12 · 92,324 274×62
  button · "Book flights to Denver" labelLarge onPrimaryContainer | "45 m · Due Fri" bodySmall onPrimaryContainer · says "Book flights to Denver, 45 m, 11:30 AM" · 93,325 224×60
  icon · icon schedule onPrimaryContainer · 331,342 20×20
text · "12:15 PM" bodySmall onSurfaceVariant · 24,404 58×14
box · fill primaryContainer, r12 · 92,390 274×62
  button · "Fix the bike" labelLarge onPrimaryContainer | "45 m · Home · #weekend" bodySmall onPrimaryContainer · says "Fix the bike, 45 m, 12:15 PM" · 93,391 224×60
  icon · icon schedule onPrimaryContainer · 331,408 20×20
text · "2:00 PM" bodySmall onSurfaceVariant · 24,470 51×14
box · fill primaryContainer, r12 · 92,456 274×92
  button · "Prepare the Q1 budget" labelLarge onPrimaryContainer | "2 h · Due Fri · Work" bodySmall onPrimaryContainer · says "Prepare the Q1 budget, 2 h, 2:00 PM" · 93,457 224×90
  icon · icon schedule onPrimaryContainer · 331,474 20×20
text · "4:00 PM" bodySmall onSurfaceVariant · 24,566 51×14
box · fill primaryContainer, r12 · 92,552 274×68
  button · "Read chapter 3" labelLarge onPrimaryContainer | "1 h · Study" bodySmall onPrimaryContainer · says "Read chapter 3, 1 h, 4:00 PM" · 93,553 224×66
  icon · icon schedule onPrimaryContainer · 331,570 20×20
heading · "Thu, Dec 31" titleMedium onSurface · 24,642 85×19
text · "6 h free" bodyMedium onSurfaceVariant · 319,644 47×16
text · "10:00 AM" bodySmall onSurfaceVariant · 24,690 58×14
box · fill primaryContainer, r12 · 92,676 274×80
  button · "Clean the garage" labelLarge onPrimaryContainer | "1 h 30 m · Home · #weekend" bodySmall onPrimaryContainer · says "Clean the garage, 1 h 30 m, 10:00 AM" · 93,677 224×78
  icon · icon schedule onPrimaryContainer · 331,694 20×20
button · "Cancel" labelLarge primary · border 1 outline, r24 · 24,676 164×48
button · "Apply" labelLarge white · fill primary, r24 · 204,676 162×48
box · says "Main" · fill surfaceContainer · 0,740 390×80
  button · "Today" labelMedium onSurfaceVariant · icon today onSurfaceVariant · 8,740 94×80
  button · "Calendar" labelMedium onSurfaceVariant · icon calendar_month onSurfaceVariant · 102,740 94×80
  button · "Tasks" labelMedium onSurface · icon checklist(filled) onSurface · 195,740 94×80
  button · "Insights" labelMedium onSurfaceVariant · icon bar_chart onSurfaceVariant · 288,740 94×80
```

## All planned
Board `TaskList-Applied.dc.html`, state `applied` of `TaskList`

```text
text · "Tasks" titleLarge onSurface · 24,43 58×25
button · icon search onSurfaceVariant · says "Search" · 286,32 48×48
button · icon more_vert onSurfaceVariant · says "More options" · 338,32 48×48
tab [on] · "Waiting" labelLarge primary · 0,88 130×48
tab · "Planned" labelLarge onSurfaceVariant · 130,88 130×48
tab · "Done" labelLarge onSurfaceVariant · 260,88 130×48
heading · "All planned" headlineMedium onSurface · 24,158 138×33
text · "Every task has a time." bodyLarge onSurfaceVariant · 24,199 155×19
button · "Add a task" labelLarge white · icon add white · fill primary, r24 · 24,676 342×48
status · fill inverseSurface, r4 · 24,600 342×48
  text · "6 tasks planned" bodyMedium inverseOnSurface · 40,616 98×16
  button · "Undo" labelLarge inversePrimary · 309,600 49×48
box · says "Main" · fill surfaceContainer · 0,740 390×80
  button · "Today" labelMedium onSurfaceVariant · icon today onSurfaceVariant · 8,740 94×80
  button · "Calendar" labelMedium onSurfaceVariant · icon calendar_month onSurfaceVariant · 102,740 94×80
  button · "Tasks" labelMedium onSurface · icon checklist(filled) onSurface · 195,740 94×80
  button · "Insights" labelMedium onSurfaceVariant · icon bar_chart onSurfaceVariant · 288,740 94×80
```

## Planned
Board `TaskList-Planned.dc.html`, state `planned` of `TaskList`

```text
text · "Tasks" titleLarge onSurface · 24,43 58×25
button · icon search onSurfaceVariant · says "Search" · 286,32 48×48
button · icon more_vert onSurfaceVariant · says "More options" · 338,32 48×48
tab · "Waiting 6" labelLarge onSurfaceVariant · 0,88 130×48
tab [on] · "Planned" labelLarge primary · 130,88 130×48
tab · "Done" labelLarge onSurfaceVariant · 260,88 130×48
heading · "6 tasks planned" headlineMedium onSurface · 24,158 196×33
text · "Today to Thu, Dec 31." bodyLarge onSurfaceVariant · 24,199 153×19
heading · "Today" titleMedium onSurface · 24,247 43×19
text · "1 h 50 m free" bodyMedium onSurfaceVariant · 284,249 82×16
text · "11:00 AM" bodySmall onSurfaceVariant · 24,295 58×14
box · fill primaryContainer, r12 · 92,281 274×56
  button · "Call the bank" labelLarge onPrimaryContainer | "15 m · Due today · #phone" bodySmall onPrimaryContainer · says "Call the bank, 15 m, 11:00 AM" · 93,282 224×54
  checkbox · icon radio_button_unchecked onPrimaryContainer · says "Mark done: Call the bank" · 317,282 48×54
text · "11:15 AM" bodySmall onSurfaceVariant · 24,355 58×14
box · fill primaryContainer, r12 · 92,341 274×80
  button · "Write project report" labelLarge onPrimaryContainer | "1 h 30 m · Due today · Work" bodySmall onPrimaryContainer · says "Write project report, 1 h 30 m, 11:15 AM" · 93,342 224×78
  checkbox · icon radio_button_unchecked onPrimaryContainer · says "Mark done: Write project report" · 317,342 48×54
text · "3:00 PM" bodySmall onSurfaceVariant · 24,439 51×14
box · fill primaryContainer, r12 · 92,425 274×62
  button · "Buy groceries" labelLarge onPrimaryContainer | "45 m · Home" bodySmall onPrimaryContainer · says "Buy groceries, 45 m, 3:00 PM" · 93,426 224×60
  checkbox · icon radio_button_unchecked onPrimaryContainer · says "Mark done: Buy groceries" · 317,426 48×54
text · "4:00 PM" bodySmall onSurfaceVariant · 24,505 51×14
box · fill primaryContainer, r12 · 92,491 274×68
  button · "Gym" labelLarge onPrimaryContainer | "1 h" bodySmall onPrimaryContainer · says "Gym, 1 h, 4:00 PM" · 93,492 224×66
  checkbox · icon radio_button_unchecked onPrimaryContainer · says "Mark done: Gym" · 317,492 48×54
heading · "Wed, Dec 30" titleMedium onSurface · 24,581 89×19
text · "6 h free" bodyMedium onSurfaceVariant · 319,583 47×16
text · "10:00 AM" bodySmall onSurfaceVariant · 24,629 58×14
box · fill primaryContainer, r12 · 92,615 274×80
  button · "Finish slides" labelLarge onPrimaryContainer | "1 h 30 m · Work" bodySmall onPrimaryContainer · says "Finish slides, 1 h 30 m, 10:00 AM" · 93,616 224×78
  checkbox · icon radio_button_unchecked onPrimaryContainer · says "Mark done: Finish slides" · 317,616 48×54
heading · "Thu, Dec 31" titleMedium onSurface · 24,717 85×19
text · "7 h 30 m free" bodyMedium onSurfaceVariant · 284,719 82×16
text · "9:30 AM" bodySmall onSurfaceVariant · 24,765 51×14
box · fill primaryContainer, r12 · 92,751 274×56
  button · "Order a gift for Mom" labelLarge onPrimaryContainer | "30 m · Due Fri · Home" bodySmall onPrimaryContainer · says "Order a gift for Mom, 30 m, 9:30 AM" · 93,752 224×54
  checkbox · icon radio_button_unchecked onPrimaryContainer · says "Mark done: Order a gift for Mom" · 317,752 48×54
button · icon add onPrimaryContainer · says "Add a task" · fill primaryContainer, r16 · 310,668 56×56
box · says "Main" · fill surfaceContainer · 0,740 390×80
  button · "Today" labelMedium onSurfaceVariant · icon today onSurfaceVariant · 8,740 94×80
  button · "Calendar" labelMedium onSurfaceVariant · icon calendar_month onSurfaceVariant · 102,740 94×80
  button · "Tasks" labelMedium onSurface · icon checklist(filled) onSurface · 195,740 94×80
  button · "Insights" labelMedium onSurfaceVariant · icon bar_chart onSurfaceVariant · 288,740 94×80
```

## After Add in the task editor
Board `TaskList-Added.dc.html`, state `added` of `TaskList`

```text
Like "Planned", with these changes
+ heading · "7 tasks planned" headlineMedium onSurface · 24,158 196×33
+ text · "5 h 45 m free" bodyMedium onSurfaceVariant · 284,583 82×16
+ text · "5:00 PM" bodySmall onSurfaceVariant · 24,713 51×14
+   button · "Call mom" labelLarge onPrimaryContainer | "15 m" bodySmall onPrimaryContainer · says "Call mom, 15 m, 5:00 PM" · 93,700 224×54
+   checkbox · icon radio_button_unchecked onPrimaryContainer · says "Mark done: Call mom" · 317,700 48×54
+ status · fill inverseSurface, r4 · 24,600 342×48
+   text · "Planned tomorrow at 5:00 PM" bodyMedium inverseOnSurface · 40,616 185×16
+   button · "Undo" labelLarge inversePrimary · 309,600 49×48
- heading · "6 tasks planned"
- text · "6 h free"
```

## After Delete in the task editor
Board `TaskList-Deleted.dc.html`, state `deleted` of `TaskList`

```text
Like "Planned", with these changes
+ heading · "5 tasks planned" headlineMedium onSurface · 24,158 196×33
+ text · "3 h 20 m free" bodyMedium onSurfaceVariant · 284,249 82×16
+ status · fill inverseSurface, r4 · 24,600 342×48
+   text · "Task deleted" bodyMedium inverseOnSurface · 40,616 79×16
+   button · "Undo" labelLarge inversePrimary · 309,600 49×48
- heading · "6 tasks planned"
- text · "1 h 50 m free"
- text · "11:15 AM"
- button · "Write project report" | "1 h 30 m · Due today · Work" · says "Write project report, 1 h 30 m, 11:15 AM"
- checkbox · icon radio_button_unchecked · says "Mark done: Write project report"
```

## Done
Board `TaskList-Done.dc.html`, state `done` of `TaskList`

```text
text · "Tasks" titleLarge onSurface · 24,43 58×25
button · icon search onSurfaceVariant · says "Search" · 286,32 48×48
button · icon more_vert onSurfaceVariant · says "More options" · 338,32 48×48
tab · "Waiting 6" labelLarge onSurfaceVariant · 0,88 130×48
tab · "Planned" labelLarge onSurfaceVariant · 130,88 130×48
tab [on] · "Done" labelLarge primary · 260,88 130×48
heading · "5 done" headlineMedium onSurface · 24,158 85×33
text · "2 h 30 m of tasks this week." bodyLarge onSurfaceVariant · 24,199 198×19
heading · "Today" titleMedium onSurface · 24,247 43×19
box · border 1 outlineVariant, r12 · 24,281 342×56
  button · "Reply to emails" labelLarge onSurfaceVariant | "30 m · Work" bodySmall onSurfaceVariant · says "Reply to emails, 30 m" · 25,282 292×54
  checkbox [on] · icon check_circle onSurfaceVariant · says "Mark not done: Reply to emails" · 317,282 48×54
box · border 1 outlineVariant, r12 · 24,345 342×56
  button · "Plan the week" labelLarge onSurfaceVariant | "30 m" bodySmall onSurfaceVariant · says "Plan the week, 30 m" · 25,346 292×54
  checkbox [on] · icon check_circle onSurfaceVariant · says "Mark not done: Plan the week" · 317,346 48×54
heading · "Yesterday" titleMedium onSurface · 24,423 71×19
box · border 1 outlineVariant, r12 · 24,457 342×56
  button · "Pay the phone bill" labelLarge onSurfaceVariant | "15 m · Home" bodySmall onSurfaceVariant · says "Pay the phone bill, 15 m" · 25,458 292×54
  checkbox [on] · icon check_circle onSurfaceVariant · says "Mark not done: Pay the phone bill" · 317,458 48×54
box · border 1 outlineVariant, r12 · 24,521 342×56
  button · "Tidy lecture notes" labelLarge onSurfaceVariant | "45 m · Study" bodySmall onSurfaceVariant · says "Tidy lecture notes, 45 m" · 25,522 292×54
  checkbox [on] · icon check_circle onSurfaceVariant · says "Mark not done: Tidy lecture notes" · 317,522 48×54
box · border 1 outlineVariant, r12 · 24,585 342×56
  button · "Send the December invoice" labelLarge onSurfaceVariant | "30 m · Work" bodySmall onSurfaceVariant · says "Send the December invoice, 30 m" · 25,586 292×54
  checkbox [on] · icon check_circle onSurfaceVariant · says "Mark not done: Send the December invoice" · 317,586 48×54
button · icon add onPrimaryContainer · says "Add a task" · fill primaryContainer, r16 · 310,668 56×56
box · says "Main" · fill surfaceContainer · 0,740 390×80
  button · "Today" labelMedium onSurfaceVariant · icon today onSurfaceVariant · 8,740 94×80
  button · "Calendar" labelMedium onSurfaceVariant · icon calendar_month onSurfaceVariant · 102,740 94×80
  button · "Tasks" labelMedium onSurface · icon checklist(filled) onSurface · 195,740 94×80
  button · "Insights" labelMedium onSurfaceVariant · icon bar_chart onSurfaceVariant · 288,740 94×80
```

## Tap a done task
Board `TaskList-DoneTask.dc.html`, state `did` of `TaskList` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,516 390×328
  heading · "Reply to emails" headlineSmall onSurface · 24,554 162×28
  text · "Done · 30 m · Work" bodyMedium onSurfaceVariant · 24,590 117×16
  menuitem · "Not done" bodyLarge onSurface · icon undo onSurfaceVariant · 0,624 390×56
  menuitem · "Do it again" bodyLarge onSurface | "A new task with the same details" bodyMedium onSurfaceVariant · icon content_copy onSurfaceVariant · 0,680 390×60
  menuitem · "Delete" bodyLarge onSurface · icon delete onSurfaceVariant · 0,740 390×56
  box · fill onSurface, r2 · 141,830 108×4
```

## Nothing waiting
Board `TaskList-Empty.dc.html`, state `empty` of `TaskList`

```text
Like "All planned", with these changes
+ heading · "Nothing waiting" headlineMedium onSurface · 24,158 196×33
+ text · "Tasks without a time wait here." bodyLarge onSurfaceVariant · 24,199 220×19
- heading · "All planned"
- text · "Every task has a time."
- status
- text · "6 tasks planned"
- button · "Undo"
```

## Task options
Board `TaskList-Task.dc.html`, state `task` of `TaskList` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,288 390×556
  heading · "Prepare the Q1 budget" headlineSmall onSurface · 24,326 239×28
  text · "Waiting · 2 h · Due Fri" bodyMedium onSurfaceVariant · 24,362 131×16
  button · "Edit" bodyLarge onSurface · icon edit onSurfaceVariant · 0,396 390×56
  menuitem · "Find a time" bodyLarge onSurface | "Fits tomorrow at 2:00 PM" bodyMedium onSurfaceVariant · icon event_available onSurfaceVariant · 0,452 390×60
  menuitem · "Pick a time" bodyLarge onSurface · icon schedule onSurfaceVariant · 0,512 390×56
  menuitem · "Project" bodyLarge onSurface | "Work" bodyMedium onSurfaceVariant · icon folder onSurfaceVariant · 0,568 390×60
  menuitem · "Duplicate" bodyLarge onSurface · icon content_copy onSurfaceVariant · 0,628 390×56
  menuitem · "Archive" bodyLarge onSurface · icon archive onSurfaceVariant · 0,684 390×56
  menuitem · "Delete" bodyLarge onSurface · icon delete onSurfaceVariant · 0,740 390×56
  box · fill onSurface, r2 · 141,830 108×4
```

## Pick a time
Board `TaskList-Pick.dc.html`, state `pick` of `TaskList` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,448 390×396
  heading · "Pick a time" headlineSmall onSurface · 24,486 118×28
  text · "Prepare the Q1 budget · 2 h" bodyMedium onSurfaceVariant · 24,522 169×16
  radio · "Tomorrow, 2:00 PM" bodyLarge onSurface | "Until 4:00 PM" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,556 390×60
  radio · "Thu, Dec 31, 10:00 AM" bodyLarge onSurface | "Until 12:00 PM" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,616 390×60
  radio · "Fri, Jan 1, 9:00 AM" bodyLarge onSurface | "Until 11:00 AM" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,676 390×60
  radio · "Mon, Jan 4, 9:00 AM" bodyLarge onSurface | "After its due date" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,736 390×60
  box · fill onSurface, r2 · 141,830 108×4
```

## New task
Board `TaskList-Add.dc.html`, state `add` of `TaskList` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,328 390×516
  heading · "New task" headlineSmall onSurface · 24,366 99×28
  label · "Name" bodySmall onSurfaceVariant · border 1 outline, r4, drawn 342×56 · 24,420 342×56
    text field · value "Return the parcel" · border 1 outline, r4 · 24,420 342×56
  text · "Length" labelLarge onSurfaceVariant · 24,492 342×20
  button · "15 m" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 66×32 · 24,512 66×48
  button [on] · "30 m" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 84×32 · 98,512 84×48
  button · "1 h" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 53×32 · 189,512 53×48
  button · "1 h 30 m" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 88×32 · 250,512 88×48
  text · "Due" labelLarge onSurfaceVariant · 24,568 342×20
  button · "None" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 67×32 · 24,588 67×48
  button · "Today" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 72×32 · 99,588 72×48
  button [on] · "Tomorrow" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 116×32 · 179,588 116×48
  button · "Fri" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 50×32 · 303,588 50×48
  icon · icon hourglass_empty primary · 24,652 24×24
  text · "Waits here until you give it a time" bodyMedium onSurface · 60,654 204×20
  button · "Add" labelLarge white · fill primary, r24 · 24,692 342×48
  button · "More details" labelLarge primary · 24,748 342×48
  box · fill onSurface, r2 · 141,830 108×4
```

## Paste a list
Board `TaskList-Paste.dc.html`, state `paste` of `TaskList` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,392 390×452
  heading · "Paste a list" headlineSmall onSurface · 24,430 118×28
  text · "One task per line. Add 15m or 1h at the end to set the length." bodyMedium onSurfaceVariant · 24,466 330×36
  text field · "Water the plants - Call the landlord 15m - Sort receipts 1h Return library books" bodyLarge onSurface · value "Water the plants ⏎ - Call the landlord 15m ⏎ - Sort receipts 1h ⏎ Return library books" · hint "One task per line" · says "Your list" · border 1 outline, r4 · 24,520 342×168
  icon · icon checklist primary · 24,708 24×24
  text · "4 tasks found, 2 set to 30 m" bodyMedium onSurface · 60,710 172×20
  button · "Add 4 tasks" labelLarge white · fill primary, r24 · 24,748 342×48
  box · fill onSurface, r2 · 141,830 108×4
```

## Select tasks
Board `TaskList-Select.dc.html`, state `select` of `TaskList`

```text
button · icon close onSurface · says "Close" · 4,32 48×48
text · "3 selected" titleLarge onSurface · 56,43 101×25
button · icon folder onSurfaceVariant · says "Move to project" · 286,32 48×48
button · icon delete onSurfaceVariant · says "Delete" · 338,32 48×48
box · fill secondaryContainer, r12 · 24,88 342×56
  button [on] · "Renew car insurance" labelLarge onSecondaryContainer | "30 m · Due Thu · Home" bodySmall onSecondaryContainer · says "Renew car insurance, 30 m" · 25,89 292×54
  checkbox [on] · icon check_circle(filled) primary · says "Select Renew car insurance" · 317,89 48×54
box · border 1 outline, r12 · 24,152 342×56
  button · "Prepare the Q1 budget" labelLarge onSurface | "2 h · Due Fri · Work" bodySmall onSurface · says "Prepare the Q1 budget, 2 h" · 25,153 292×54
  checkbox · icon radio_button_unchecked onSurface · says "Select Prepare the Q1 budget" · 317,153 48×54
box · fill secondaryContainer, r12 · 24,216 342×56
  button [on] · "Book flights to Denver" labelLarge onSecondaryContainer | "45 m · Due Fri" bodySmall onSecondaryContainer · says "Book flights to Denver, 45 m" · 25,217 292×54
  checkbox [on] · icon check_circle(filled) primary · says "Select Book flights to Denver" · 317,217 48×54
box · border 1 outline, r12 · 24,280 342×56
  button · "Read chapter 3" labelLarge onSurface | "1 h · Study" bodySmall onSurface · says "Read chapter 3, 1 h" · 25,281 292×54
  checkbox · icon radio_button_unchecked onSurface · says "Select Read chapter 3" · 317,281 48×54
box · fill secondaryContainer, r12 · 24,344 342×56
  button [on] · "Fix the bike" labelLarge onSecondaryContainer | "45 m · Home · #weekend" bodySmall onSecondaryContainer · says "Fix the bike, 45 m" · 25,345 292×54
  checkbox [on] · icon check_circle(filled) primary · says "Select Fix the bike" · 317,345 48×54
box · border 1 outline, r12 · 24,408 342×56
  button · "Clean the garage" labelLarge onSurface | "1 h 30 m · Home · #weekend" bodySmall onSurface · says "Clean the garage, 1 h 30 m" · 25,409 292×54
  checkbox · icon radio_button_unchecked onSurface · says "Select Clean the garage" · 317,409 48×54
button · "Find times" labelLarge white · icon event_available white · fill primary, r24 · 24,676 342×48
box · says "Main" · fill surfaceContainer · 0,740 390×80
  button · "Today" labelMedium onSurfaceVariant · icon today onSurfaceVariant · 8,740 94×80
  button · "Calendar" labelMedium onSurfaceVariant · icon calendar_month onSurfaceVariant · 102,740 94×80
  button · "Tasks" labelMedium onSurface · icon checklist(filled) onSurface · 195,740 94×80
  button · "Insights" labelMedium onSurfaceVariant · icon bar_chart onSurfaceVariant · 288,740 94×80
```

## More options
Board `TaskList-Menu.dc.html`, state `menu` of `TaskList` · only the menu, the page behind it is unchanged

```text
menu · fill surfaceContainer, r4 · 150,76 232×304
  menuitem · "Select" bodyLarge onSurface · icon checklist onSurfaceVariant · 150,84 232×48
  menuitem · "View" bodyLarge onSurface · icon view_agenda onSurfaceVariant · 150,132 232×48
  menuitem · "Projects and tags" bodyLarge onSurface · icon folder onSurfaceVariant · 150,180 232×48
  menuitem · "Add many tasks" bodyLarge onSurface · icon playlist_add onSurfaceVariant · 150,228 232×48
  menuitem · "Share this list" bodyLarge onSurface · icon share onSurfaceVariant · 150,276 232×48
  menuitem · "Archive" bodyLarge onSurface · icon archive onSurfaceVariant · 150,324 232×48
```

## Search
Board `TaskList-Recent.dc.html`, state `recent` of `TaskList`

```text
box · fill surfaceContainerHigh, r28 · 16,32 358×56
  button · icon arrow_back onSurface · says "Back" · 20,36 48×48
  text field · hint "Search tasks" · says "Search tasks" · 68,35 302×50
heading · "Recent" labelLarge onSurfaceVariant · 0,104 390×36
menuitem · "report" bodyLarge onSurface · icon history onSurfaceVariant · 0,140 390×56
menuitem · "home" bodyLarge onSurface · icon history onSurfaceVariant · 0,196 390×56
menuitem · "invoice" bodyLarge onSurface · icon history onSurfaceVariant · 0,252 390×56
```

## Search results
Board `TaskList-Search.dc.html`, state `search` of `TaskList`

```text
box · fill surfaceContainerHigh, r28 · 16,32 358×56
  button · icon arrow_back onSurface · says "Back" · 20,36 48×48
  text field · value "re" · hint "Search tasks" · says "Search tasks" · 68,35 254×50
  button · icon close onSurfaceVariant · says "Clear" · 322,36 48×48
box · border 1 outline, r12 · 24,104 342×56
  button · "Renew car insurance" labelLarge onSurface | "Waiting · 30 m · Home" bodySmall onSurface · says "Renew car insurance, 30 m" · 25,105 292×54
  checkbox · icon radio_button_unchecked onSurface · says "Mark done: Renew car insurance" · 317,105 48×54
box · border 1 outline, r12 · 24,168 342×56
  button · "Prepare the Q1 budget" labelLarge onSurface | "Waiting · 2 h · Work" bodySmall onSurface · says "Prepare the Q1 budget, 2 h" · 25,169 292×54
  checkbox · icon radio_button_unchecked onSurface · says "Mark done: Prepare the Q1 budget" · 317,169 48×54
box · border 1 outline, r12 · 24,232 342×56
  button · "Read chapter 3" labelLarge onSurface | "Waiting · 1 h · Study" bodySmall onSurface · says "Read chapter 3, 1 h" · 25,233 292×54
  checkbox · icon radio_button_unchecked onSurface · says "Mark done: Read chapter 3" · 317,233 48×54
box · border 1 outline, r12 · 24,296 342×56
  button · "Write project report" labelLarge onSurface | "Today, 11:15 AM · 1 h 30 m · Work" bodySmall onSurface · says "Write project report, 1 h 30 m" · 25,297 292×54
  checkbox · icon radio_button_unchecked onSurface · says "Mark done: Write project report" · 317,297 48×54
box · border 1 outlineVariant, r12 · 24,360 342×56
  button · "Reply to emails" labelLarge onSurfaceVariant | "Done · 30 m · Work" bodySmall onSurfaceVariant · says "Reply to emails, 30 m" · 25,361 292×54
  checkbox [on] · icon check_circle onSurfaceVariant · says "Mark not done: Reply to emails" · 317,361 48×54
box · border 1 outlineVariant, r12 · 24,424 342×56
  button · "Tidy lecture notes" labelLarge onSurfaceVariant | "Done · 45 m · Study" bodySmall onSurfaceVariant · says "Tidy lecture notes, 45 m" · 25,425 292×54
  checkbox [on] · icon check_circle onSurfaceVariant · says "Mark not done: Tidy lecture notes" · 317,425 48×54
```

## No match
Board `TaskList-NoMatch.dc.html`, state `nohit` of `TaskList`

```text
box · fill surfaceContainerHigh, r28 · 16,32 358×56
  button · icon arrow_back onSurface · says "Back" · 20,36 48×48
  text field · value "dentist" · hint "Search tasks" · says "Search tasks" · 68,35 254×50
  button · icon close onSurfaceVariant · says "Clear" · 322,36 48×48
heading · "No match" headlineMedium onSurface · 24,105 122×33
text · "Nothing called “dentist”." bodyLarge onSurfaceVariant · 24,146 171×19
button · "Add as a task" labelLarge white · icon add white · fill primary, r24 · 24,192 161×48
```

## View
Board `TaskList-GroupBy.dc.html`, state `group` of `TaskList` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,328 390×516
  heading · "View" headlineSmall onSurface · 24,366 52×28
  text · "Show as" labelLarge onSurfaceVariant · 24,414 53×16
  radiogroup · says "Show as" · border 1 outline, r20 · 24,440 342×40
    radio [on] · "List" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer · 25,441 113×38
    radio · "Board" labelLarge onSurface · 138,441 114×38
    radio · "Grid" labelLarge onSurface · 251,441 114×38
  text · "Group by" labelLarge onSurfaceVariant · 0,488 390×28
  radio [on] · "Due date" bodyLarge onSurface · icon radio_button_checked primary · 0,516 390×56
  radio · "Priority" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant · 0,572 390×56
  radio · "Project" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant · 0,628 390×56
  radio · "Tag" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant · 0,684 390×56
  radio · "Length" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant · 0,740 390×56
  box · fill onSurface, r2 · 141,830 108×4
```

## Grouped by priority
Board `TaskList-Grouped.dc.html`, state `grouped` of `TaskList`

```text
Like "Waiting", with these changes
+ heading · "High" titleMedium onSurface · 24,247 33×19
+ text · "2 h 30 m" bodyMedium onSurfaceVariant · 312,249 54×16
+ heading · "Medium" titleMedium onSurface · 24,423 58×19
+ text · "1 h 45 m" bodyMedium onSurfaceVariant · 312,425 54×16
+ heading · "Low" titleMedium onSurface · 24,599 30×19
+ text · "2 h 15 m" bodyMedium onSurfaceVariant · 312,601 54×16
```

## One project
Board `TaskList-Project.dc.html`, state `project` of `TaskList`

```text
Like "Waiting", with these changes
+ heading · "2 h 45 m waiting" headlineMedium onSurface · 24,158 205×33
+ text · "3 tasks have no time yet." bodyLarge onSurfaceVariant · 24,199 176×19
+ button · "Home" labelLarge onSecondaryContainer · icon close onSecondaryContainer · says "Stop showing only Home" · fill secondaryContainer, r8, drawn 88×32 · 24,229 88×48
- heading · "6 h 30 m waiting"
- text · "6 tasks have no time yet."
- button · "Prepare the Q1 budget" | "2 h · Due Fri · Work" · says "Prepare the Q1 budget, 2 h"
- checkbox · icon radio_button_unchecked · says "Mark done: Prepare the Q1 budget"
- button · "Book flights to Denver" | "45 m · Due Fri" · says "Book flights to Denver, 45 m"
- checkbox · icon radio_button_unchecked · says "Mark done: Book flights to Denver"
- button · "Read chapter 3" | "1 h · Study" · says "Read chapter 3, 1 h"
- checkbox · icon radio_button_unchecked · says "Mark done: Read chapter 3"
```

## Board
Board `TaskList-Board.dc.html`, state `board` of `TaskList`

```text
text · "Tasks" titleLarge onSurface · 24,43 58×25
button · icon search onSurfaceVariant · says "Search" · 286,32 48×48
button · icon more_vert onSurfaceVariant · says "More options" · 338,32 48×48
tab [on] · "Waiting 6" labelLarge primary · 0,88 130×48
tab · "Planned" labelLarge onSurfaceVariant · 130,88 130×48
tab · "Done" labelLarge onSurfaceVariant · 260,88 130×48
heading · "6 h 30 m waiting" headlineMedium onSurface · 24,158 205×33
text · "6 tasks have no time yet." bodyLarge onSurfaceVariant · 24,199 176×19
box · fill surfaceContainer, r16 · 24,245 248×180
  heading · "High" titleMedium onSurface · 40,259 33×19
  text · "2" 400 14/24 onSurfaceVariant · 248,261 8×16
  button · "Renew car insurance" labelLarge onSurface | "30 m · Due Thu · Home" bodySmall onSurfaceVariant · says "Renew car insurance, 30 m" · fill surface, border 1 outlineVariant, r12 · 32,293 232×56
  button · "Prepare the Q1 budget" labelLarge onSurface | "2 h · Due Fri · Work" bodySmall onSurfaceVariant · says "Prepare the Q1 budget, 2 h" · fill surface, border 1 outlineVariant, r12 · 32,357 232×56
box · fill surfaceContainer, r16 · 280,245 248×180
  heading · "Medium" titleMedium onSurface · 296,259 58×19
  text · "2" 400 14/24 onSurfaceVariant · 504,261 8×16
  button · "Book flights to Denver" labelLarge onSurface | "45 m · Due Fri" bodySmall onSurfaceVariant · says "Book flights to Denver, 45 m" · fill surface, border 1 outlineVariant, r12 · 288,293 232×56
  button · "Read chapter 3" labelLarge onSurface | "1 h · Study" bodySmall onSurfaceVariant · says "Read chapter 3, 1 h" · fill surface, border 1 outlineVariant, r12 · 288,357 232×56
box · fill surfaceContainer, r16 · 536,245 248×180
  heading · "Low" titleMedium onSurface · 552,259 30×19
  text · "2" 400 14/24 onSurfaceVariant · 760,261 8×16
  button · "Fix the bike" labelLarge onSurface | "45 m · Home · #weekend" bodySmall onSurfaceVariant · says "Fix the bike, 45 m" · fill surface, border 1 outlineVariant, r12 · 544,293 232×56
  button · "Clean the garage" labelLarge onSurface | "1 h 30 m · Home · #weekend" bodySmall onSurfaceVariant · says "Clean the garage, 1 h 30 m" · fill surface, border 1 outlineVariant, r12 · 544,357 232×56
button · "Find times" labelLarge white · icon event_available white · fill primary, r24 · 24,672 270×48
button · icon add onPrimaryContainer · says "Add a task" · fill primaryContainer, r16 · 310,668 56×56
box · says "Main" · fill surfaceContainer · 0,740 390×80
  button · "Today" labelMedium onSurfaceVariant · icon today onSurfaceVariant · 8,740 94×80
  button · "Calendar" labelMedium onSurfaceVariant · icon calendar_month onSurfaceVariant · 102,740 94×80
  button · "Tasks" labelMedium onSurface · icon checklist(filled) onSurface · 195,740 94×80
  button · "Insights" labelMedium onSurfaceVariant · icon bar_chart onSurfaceVariant · 288,740 94×80
```

## Priority grid
Board `TaskList-Grid.dc.html`, state `grid` of `TaskList`

```text
text · "Tasks" titleLarge onSurface · 24,43 58×25
button · icon search onSurfaceVariant · says "Search" · 286,32 48×48
button · icon more_vert onSurfaceVariant · says "More options" · 338,32 48×48
tab [on] · "Waiting 6" labelLarge primary · 0,88 130×48
tab · "Planned" labelLarge onSurfaceVariant · 130,88 130×48
tab · "Done" labelLarge onSurfaceVariant · 260,88 130×48
heading · "6 h 30 m waiting" headlineMedium onSurface · 24,158 205×33
text · "6 tasks have no time yet." bodyLarge onSurfaceVariant · 24,199 176×19
box · fill primaryContainer, r16 · 24,245 167×188
  heading · "Important, soon" labelLarge onPrimaryContainer · 36,259 99×16
  text · "2 h 30 m" bodySmall onPrimaryContainer · 36,278 46×14
  button · "Renew car insurance" bodyMedium onPrimaryContainer · says "Renew car insurance, 30 m" · 36,297 143×48
  button · "Prepare the Q1 budget" bodyMedium onPrimaryContainer · says "Prepare the Q1 budget, 2 h" · 36,345 143×48
box · fill surfaceContainer, r16 · 199,245 167×188
  heading · "Important, later" labelLarge onSurface · 211,259 97×16
  text · "Nothing" bodySmall onSurface · 211,278 42×14
box · fill surfaceContainer, r16 · 24,441 167×208
  heading · "Soon" labelLarge onSurface · 36,455 32×16
  text · "45 m" bodySmall onSurface · 36,474 27×14
  button · "Book flights to Denver" bodyMedium onSurface · says "Book flights to Denver, 45 m" · 36,493 143×48
box · fill surfaceContainer, r16 · 199,441 167×208
  heading · "Later" labelLarge onSurface · 211,455 32×16
  text · "3 h 15 m" bodySmall onSurface · 211,474 46×14
  button · "Read chapter 3" bodyMedium onSurface · says "Read chapter 3, 1 h" · 211,493 143×48
  button · "Fix the bike" bodyMedium onSurface · says "Fix the bike, 45 m" · 211,541 143×48
  button · "Clean the garage" bodyMedium onSurface · says "Clean the garage, 1 h 30 m" · 211,589 143×48
button · "Find times" labelLarge white · icon event_available white · fill primary, r24 · 24,672 270×48
button · icon add onPrimaryContainer · says "Add a task" · fill primaryContainer, r16 · 310,668 56×56
box · says "Main" · fill surfaceContainer · 0,740 390×80
  button · "Today" labelMedium onSurfaceVariant · icon today onSurfaceVariant · 8,740 94×80
  button · "Calendar" labelMedium onSurfaceVariant · icon calendar_month onSurfaceVariant · 102,740 94×80
  button · "Tasks" labelMedium onSurface · icon checklist(filled) onSurface · 195,740 94×80
  button · "Insights" labelMedium onSurfaceVariant · icon bar_chart onSurfaceVariant · 288,740 94×80
```

## Projects and tags
Board `TaskList-Projects.dc.html`, state `projects` of `TaskList`

```text
button · icon arrow_back onSurface · says "Back" · 4,32 48×48
text · "Projects and tags" titleLarge onSurface · 56,43 171×25
heading · "Projects" labelLarge primary · 24,98 52×20
button · "Work" bodyLarge onSurface | "1 waiting, 2 planned" bodyMedium onSurfaceVariant · icon folder onSurfaceVariant · 24,128 302×64
button · icon more_vert onSurfaceVariant · says "Options for Work" · 330,136 48×48
button · "Home" bodyLarge onSurface | "3 waiting, 2 planned" bodyMedium onSurfaceVariant · icon folder onSurfaceVariant · 24,192 302×64
button · icon more_vert onSurfaceVariant · says "Options for Home" · 330,200 48×48
button · "Study" bodyLarge onSurface | "1 waiting" bodyMedium onSurfaceVariant · icon folder onSurfaceVariant · 24,256 302×64
button · icon more_vert onSurfaceVariant · says "Options for Study" · 330,264 48×48
heading · "Tags" labelLarge primary · 24,346 30×20
button · "#phone" bodyLarge onSurface | "1 planned" bodyMedium onSurfaceVariant · icon sell onSurfaceVariant · 24,376 302×64
button · icon more_vert onSurfaceVariant · says "Options for #phone" · 330,384 48×48
button · "#weekend" bodyLarge onSurface | "2 waiting" bodyMedium onSurfaceVariant · icon sell onSurfaceVariant · 24,440 302×64
button · icon more_vert onSurfaceVariant · says "Options for #weekend" · 330,448 48×48
button · "New project" labelLarge white · fill primary, r24 · 24,676 342×48
box · says "Main" · fill surfaceContainer · 0,740 390×80
  button · "Today" labelMedium onSurfaceVariant · icon today onSurfaceVariant · 8,740 94×80
  button · "Calendar" labelMedium onSurfaceVariant · icon calendar_month onSurfaceVariant · 102,740 94×80
  button · "Tasks" labelMedium onSurface · icon checklist(filled) onSurface · 195,740 94×80
  button · "Insights" labelMedium onSurfaceVariant · icon bar_chart onSurfaceVariant · 288,740 94×80
```

## New project
Board `TaskList-NewProject.dc.html`, state `newProj` of `TaskList` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,544 390×300
  heading · "New project" headlineSmall onSurface · 24,582 128×28
  label · "Name" bodySmall onSurfaceVariant · border 1 outline, r4, drawn 342×56 · 24,636 342×56
    text field · value "Garden" · border 1 outline, r4 · 24,636 342×56
  icon · icon folder primary · 24,708 24×24
  text · "Add tasks to it from any task." bodyMedium onSurface · 60,710 182×20
  button · "Add" labelLarge white · fill primary, r24 · 24,748 342×48
  box · fill onSurface, r2 · 141,830 108×4
```

## Project options
Board `TaskList-ProjectOptions.dc.html`, state `projOpt` of `TaskList` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,456 390×388
  heading · "Home" headlineSmall onSurface · 24,494 65×28
  text · "3 waiting, 2 planned" bodyMedium onSurfaceVariant · 24,530 124×16
  menuitem · "Rename" bodyLarge onSurface · icon edit onSurfaceVariant · 0,564 390×56
  menuitem · "Share this list" bodyLarge onSurface · icon share onSurfaceVariant · 0,620 390×56
  menuitem · "Archive" bodyLarge onSurface | "5 open tasks go with it" bodyMedium onSurfaceVariant · icon archive onSurfaceVariant · 0,676 390×60
  menuitem · "Delete" bodyLarge onSurface | "Its tasks stay" bodyMedium onSurfaceVariant · icon delete onSurfaceVariant · 0,736 390×60
  box · fill onSurface, r2 · 141,830 108×4
```

## Archive
Board `TaskList-Archive.dc.html`, state `archive` of `TaskList`

```text
button · icon arrow_back onSurface · says "Back" · 4,32 48×48
text · "Archive" titleLarge onSurface · 56,43 73×25
heading · "Out of the way" headlineMedium onSurface · 24,89 179×33
text · "Not in your lists, and not deleted." bodyLarge onSurfaceVariant · 24,130 232×19
heading · "Projects" labelLarge primary · 24,186 52×20
button · "Kitchen remodel" bodyLarge onSurface | "6 tasks" bodyMedium onSurfaceVariant · icon folder onSurfaceVariant · 24,216 302×64
button · icon unarchive onSurfaceVariant · says "Bring back Kitchen remodel" · 330,224 48×48
heading · "Tasks" labelLarge primary · 24,306 37×20
button · "Plan the summer trip" bodyLarge onSurface | "1 h" bodyMedium onSurfaceVariant · icon assignment onSurfaceVariant · 24,336 302×64
button · icon unarchive onSurfaceVariant · says "Bring back Plan the summer trip" · 330,344 48×48
button · "Sort old photos" bodyLarge onSurface | "1 h 30 m · Home" bodyMedium onSurfaceVariant · icon assignment onSurfaceVariant · 24,400 302×64
button · icon unarchive onSurfaceVariant · says "Bring back Sort old photos" · 330,408 48×48
box · says "Main" · fill surfaceContainer · 0,740 390×80
  button · "Today" labelMedium onSurfaceVariant · icon today onSurfaceVariant · 8,740 94×80
  button · "Calendar" labelMedium onSurfaceVariant · icon calendar_month onSurfaceVariant · 102,740 94×80
  button · "Tasks" labelMedium onSurface · icon checklist(filled) onSurface · 195,740 94×80
  button · "Insights" labelMedium onSurfaceVariant · icon bar_chart onSurfaceVariant · 288,740 94×80
```

## Tap something in the archive
Board `TaskList-ArchiveOptions.dc.html`, state `archOpt` of `TaskList` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,568 390×276
  heading · "Kitchen remodel" headlineSmall onSurface · 24,606 174×28
  text · "Archived · 6 tasks" bodyMedium onSurfaceVariant · 24,642 110×16
  menuitem · "Bring back" bodyLarge onSurface | "To Waiting" bodyMedium onSurfaceVariant · icon unarchive onSurfaceVariant · 0,676 390×60
  menuitem · "Delete" bodyLarge onSurface | "With its tasks" bodyMedium onSurfaceVariant · icon delete onSurfaceVariant · 0,736 390×60
  box · fill onSurface, r2 · 141,830 108×4
```

## Archive, empty
Board `TaskList-ArchiveEmpty.dc.html`, state `noArch` of `TaskList`

```text
button · icon arrow_back onSurface · says "Back" · 4,32 48×48
text · "Archive" titleLarge onSurface · 56,43 73×25
heading · "Nothing here" headlineMedium onSurface · 24,89 160×33
text · "Archive a task or a project to keep it out of your lists." bodyLarge onSurfaceVariant · 24,130 334×43
box · says "Main" · fill surfaceContainer · 0,740 390×80
  button · "Today" labelMedium onSurfaceVariant · icon today onSurfaceVariant · 8,740 94×80
  button · "Calendar" labelMedium onSurfaceVariant · icon calendar_month onSurfaceVariant · 102,740 94×80
  button · "Tasks" labelMedium onSurface · icon checklist(filled) onSurface · 195,740 94×80
  button · "Insights" labelMedium onSurfaceVariant · icon bar_chart onSurfaceVariant · 288,740 94×80
```

## Add many tasks
Board `TaskList-AddMany.dc.html`, state `many` of `TaskList` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,472 390×372
  heading · "Add many tasks" headlineSmall onSurface · 24,510 171×28
  menuitem · "Paste a list" bodyLarge onSurface | "One task per line" bodyMedium onSurfaceVariant · icon content_paste onSurfaceVariant · 0,556 390×60
  menuitem · "Scan a list" bodyLarge onSurface | "From paper or a screenshot" bodyMedium onSurfaceVariant · icon document_scanner onSurfaceVariant · 0,616 390×60
  button · "Ready-made lists" bodyLarge onSurface | "Moving, tax time and more" bodyMedium onSurfaceVariant · icon checklist_rtl onSurfaceVariant · 0,676 390×60
  button · "From another app" bodyLarge onSurface | "A file or a pasted list" bodyMedium onSurfaceVariant · icon move_to_inbox onSurfaceVariant · 0,736 390×60
  box · fill onSurface, r2 · 141,830 108×4
```

## Scan a list
Board `TaskList-Scan.dc.html`, state `scan` of `TaskList` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,556 390×288
  heading · "Scan a list" headlineSmall onSurface · 24,594 110×28
  text · "Printed text works best. The photo stays on your phone." bodyMedium onSurfaceVariant · 24,630 299×36
  menuitem · "Take a photo" bodyLarge onSurface · icon photo_camera onSurfaceVariant · 0,684 390×56
  menuitem · "Choose a photo" bodyLarge onSurface · icon image onSurfaceVariant · 0,740 390×56
  box · fill onSurface, r2 · 141,830 108×4
```

## Tasks found
Board `TaskList-Scanned.dc.html`, state `scanned` of `TaskList`

```text
button · icon close onSurface · says "Close" · 4,32 48×48
text · "Scan a list" titleLarge onSurface · 56,43 101×25
heading · "5 tasks found" headlineMedium onSurface · 24,89 170×33
text · "Take out what you don’t need." bodyLarge onSurfaceVariant · 24,130 211×19
img · says "Your photo" · fill surfaceContainerHighest, r16 · 24,176 342×176
  box · fill white · 76,184 239×208
    text · "SATURDAY" labelLarge onSurface · 96,197 193×31
    box · fill primaryContainer, r4 · 93,223 185×22
      text · "Clean the kitchen 45m" bodyMedium onSurface · 97,223 177×22
    box · fill primaryContainer, r4 · 94,251 68×18
      text · "Laundry" bodyMedium onSurface · 98,251 60×18
    box · fill primaryContainer, r4 · 95,271 177×22
      text · "Call the plumber 10m" bodyMedium onSurface · 99,271 169×22
    box · fill primaryContainer, r4 · 95,297 135×21
      text · "Buy light bulbs" bodyMedium onSurface · 99,297 127×20
    box · fill primaryContainer, r4 · 96,321 135×21
      text · "Mow the lawn 1h" bodyMedium onSurface · 100,321 127×20
box · fill primaryContainer, r12 · 24,376 342×56
  button [on] · "Clean the kitchen" labelLarge onPrimaryContainer | "45 m" bodySmall onPrimaryContainer · says "Clean the kitchen, 45 m" · 25,377 292×54
  checkbox [on] · icon check_circle(filled) primary · says "Add Clean the kitchen" · 317,377 48×54
box · fill primaryContainer, r12 · 24,440 342×56
  button [on] · "Laundry" labelLarge onPrimaryContainer | "30 m" bodySmall onPrimaryContainer · says "Laundry, 30 m" · 25,441 292×54
  checkbox [on] · icon check_circle(filled) primary · says "Add Laundry" · 317,441 48×54
box · fill primaryContainer, r12 · 24,504 342×56
  button [on] · "Call the plumber" labelLarge onPrimaryContainer | "10 m" bodySmall onPrimaryContainer · says "Call the plumber, 10 m" · 25,505 292×54
  checkbox [on] · icon check_circle(filled) primary · says "Add Call the plumber" · 317,505 48×54
box · fill primaryContainer, r12 · 24,568 342×56
  button [on] · "Buy light bulbs" labelLarge onPrimaryContainer | "30 m" bodySmall onPrimaryContainer · says "Buy light bulbs, 30 m" · 25,569 292×54
  checkbox [on] · icon check_circle(filled) primary · says "Add Buy light bulbs" · 317,569 48×54
box · fill primaryContainer, r12 · 24,632 342×56
  button [on] · "Mow the lawn" labelLarge onPrimaryContainer | "1 h" bodySmall onPrimaryContainer · says "Mow the lawn, 1 h" · 25,633 292×54
  checkbox [on] · icon check_circle(filled) primary · says "Add Mow the lawn" · 317,633 48×54
button · "Add 5 tasks" labelLarge white · fill primary, r24 · 24,676 342×48
box · says "Main" · fill surfaceContainer · 0,740 390×80
  button · "Today" labelMedium onSurfaceVariant · icon today onSurfaceVariant · 8,740 94×80
  button · "Calendar" labelMedium onSurfaceVariant · icon calendar_month onSurfaceVariant · 102,740 94×80
  button · "Tasks" labelMedium onSurface · icon checklist(filled) onSurface · 195,740 94×80
  button · "Insights" labelMedium onSurfaceVariant · icon bar_chart onSurfaceVariant · 288,740 94×80
```

## No text found
Board `TaskList-ScanNone.dc.html`, state `scanNone` of `TaskList`

```text
button · icon close onSurface · says "Close" · 4,32 48×48
text · "Scan a list" titleLarge onSurface · 56,43 101×25
heading · "No text found" headlineMedium onSurface · 24,89 169×33
text · "Try again with more light, or from closer." bodyLarge onSurfaceVariant · 24,130 285×19
button · "Try again" labelLarge white · fill primary, r24 · 24,676 342×48
box · says "Main" · fill surfaceContainer · 0,740 390×80
  button · "Today" labelMedium onSurfaceVariant · icon today onSurfaceVariant · 8,740 94×80
  button · "Calendar" labelMedium onSurfaceVariant · icon calendar_month onSurfaceVariant · 102,740 94×80
  button · "Tasks" labelMedium onSurface · icon checklist(filled) onSurface · 195,740 94×80
  button · "Insights" labelMedium onSurfaceVariant · icon bar_chart onSurfaceVariant · 288,740 94×80
```

## Share this list
Board `TaskList-Share.dc.html`, state `share` of `TaskList` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,388 390×456
  heading · "Share this list" headlineSmall onSurface · 24,426 144×28
  text · "Home · 3 tasks" bodyMedium onSurfaceVariant · 24,462 93×16
  button [on] · "Text" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 79×32 · 24,496 79×48
  button · "Image" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 73×32 · 111,496 73×48
  box · fill surface, border 1 outlineVariant, r16 · 24,552 342×132
    text · "Home" labelLarge onSurface · 40,570 38×16
    text · "☐ Renew car insurance, 30 m" 400 14/24 onSurface · 40,600 183×16
    text · "☐ Fix the bike, 45 m" 400 14/24 onSurface · 40,624 124×16
    text · "☐ Clean the garage, 1 h 30 m" 400 14/24 onSurface · 40,648 181×16
  icon · icon person primary · 24,708 24×24
  text · "You choose who gets it." bodyMedium onSurface · 60,710 148×20
  button · "Share" labelLarge white · fill primary, r24 · 24,748 342×48
  box · fill onSurface, r2 · 141,830 108×4
```

## Task with a link
Board `TaskList-Link.dc.html`, state `link` of `TaskList` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,228 390×616
  heading · "Renew car insurance" headlineSmall onSurface · 24,266 221×28
  text · "Waiting · 30 m · Due Thu" bodyMedium onSurfaceVariant · 24,302 151×16
  button · "Edit" bodyLarge onSurface · icon edit onSurfaceVariant · 0,336 390×56
  menuitem · "Open the link" bodyLarge onSurface | "insurance.example.com" bodyMedium onSurfaceVariant · icon open_in_new onSurfaceVariant · 0,392 390×60
  menuitem · "Find a time" bodyLarge onSurface | "Fits today at 5:00 PM" bodyMedium onSurfaceVariant · icon event_available onSurfaceVariant · 0,452 390×60
  menuitem · "Pick a time" bodyLarge onSurface · icon schedule onSurfaceVariant · 0,512 390×56
  menuitem · "Project" bodyLarge onSurface | "Home" bodyMedium onSurfaceVariant · icon folder onSurfaceVariant · 0,568 390×60
  menuitem · "Duplicate" bodyLarge onSurface · icon content_copy onSurfaceVariant · 0,628 390×56
  menuitem · "Archive" bodyLarge onSurface · icon archive onSurfaceVariant · 0,684 390×56
  menuitem · "Delete" bodyLarge onSurface · icon delete onSurfaceVariant · 0,740 390×56
  box · fill onSurface, r2 · 141,830 108×4
```
