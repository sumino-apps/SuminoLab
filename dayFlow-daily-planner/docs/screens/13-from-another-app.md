# Screen reference 13: Switch apps

> Made by a script from the finished boards. Behavior, logic and rules: `../features/13-from-another-app.md`. How to read these lines: `README.md` in this folder.

## Start
Board `BringTasks.dc.html`

```text
button · icon arrow_back onSurface · says "Back" · 4,32 48×48
text · "From another app" titleLarge onSurface · 56,42 322×28
heading · "Bring your tasks with you" headlineMedium onSurface · 24,96 342×36
text · "Your other app stays as it is." bodyLarge onSurfaceVariant · 24,136 342×24
button · "Choose a file" titleMedium onPrimaryContainer | "A backup or export: .csv, .json, .ics or .txt" bodyMedium onPrimaryContainer · icon upload_file primary, chevron_right onPrimaryContainer · fill primaryContainer, r16 · 24,184 342×96
button · "Share from the other app" titleMedium onSurface | "Select tasks there, tap Share, pick this app" bodyMedium onSurface · icon share onTertiaryContainer, chevron_right onSurface · fill surfaceContainer, r16 · 24,288 342×96
button · "Paste a list" titleMedium onPrimaryContainer | "One task per line" bodyMedium onPrimaryContainer · icon content_paste primary, chevron_right onPrimaryContainer · fill primaryContainer, r16 · 24,392 342×88
button · "How to get a file" labelLarge primary · 12,488 126×48
```

## How to get a file
Board `BringTasks-Help.dc.html`, state `help` of `BringTasks` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,436 390×408
  heading · "How to get a file" headlineSmall onSurface · 24,474 173×28
  box · fill secondaryContainer, r12 · 24,528 24×24
    text · "1" labelMedium onSecondaryContainer · 33,532 7×16
  text · "Open your other app and go to its settings." bodyLarge onSurface · 64,530 301×19
  box · fill secondaryContainer, r12 · 24,576 24×24
    text · "2" labelMedium onSecondaryContainer · 33,580 7×16
  text · "Look for Export, Backup or Download my data." bodyLarge onSurface · 64,578 289×43
  box · fill secondaryContainer, r12 · 24,648 24×24
    text · "3" labelMedium onSecondaryContainer · 33,652 7×16
  text · "Save the file on this phone." bodyLarge onSurface · 64,650 190×19
  box · fill secondaryContainer, r12 · 24,696 24×24
    text · "4" labelMedium onSecondaryContainer · 33,700 7×16
  text · "Come back here and choose it." bodyLarge onSurface · 64,698 219×19
  button · "Got it" labelLarge white · fill primary, r24 · 24,748 342×48
  box · fill onSurface, r2 · 141,830 108×4
```

## Reading
Board `BringTasks-Reading.dc.html`, state `reading` of `BringTasks`

```text
button · icon arrow_back onSurface · says "Back" · 4,32 48×48
text · "From another app" titleLarge onSurface · 56,42 322×28
heading · "Reading your tasks" headlineMedium onSurface · 24,296 342×36
progressbar · says "Reading" · fill surfaceContainerHighest, r2 · 24,348 342×4
  box · fill primary, r2 · 24,348 205×4
text · "tasks-backup.csv" bodyLarge onSurfaceVariant · 24,370 124×19
```

## Check the columns
Board `BringTasks-Match.dc.html`, state `match` of `BringTasks`

```text
button · icon arrow_back onSurface · says "Back" · 4,32 48×48
text · "From another app" titleLarge onSurface · 56,42 322×28
heading · "Is this right?" headlineMedium onSurface · 24,97 152×33
text · "This is your first task. Fix what is missing." bodyLarge onSurfaceVariant · 24,136 342×24
box · border 1 outline, r12 · 24,184 342×72
  text · "Renew passport, both kids" titleMedium onSurface · 41,200 189×19
  text · "30 m" bodyMedium onSurfaceVariant · 41,224 32×16
heading · "Not found" titleMedium onSurface · 24,280 71×24
box · fill tertiaryContainer, r12 · 103,280 52×24
  text · "3 left" labelMedium onTertiaryContainer · 115,284 28×16
button · "Due date" labelLarge onSurface | "Tap to pick it, or leave it out" bodySmall onSurface · icon chevron_right onSurface · fill surfaceContainer, r12 · 24,312 342×56
button · "List" labelLarge onSurface | "Tap to pick it, or leave it out" bodySmall onSurface · icon chevron_right onSurface · fill surfaceContainer, r12 · 24,372 342×56
button · "Notes" labelLarge onSurface | "Tap to pick it, or leave it out" bodySmall onSurface · icon chevron_right onSurface · fill surfaceContainer, r12 · 24,432 342×56
heading · "Found" titleMedium onSurface · 24,512 342×24
button · "Task name" bodyLarge onSurface | "Renew passport, both kids" bodyMedium onSurfaceVariant | "TITLE" labelLarge onSurfaceVariant · icon edit onSurfaceVariant · 24,536 342×72
button · "Finished" bodyLarge onSurface | "open" bodyMedium onSurfaceVariant | "STATE" labelLarge onSurfaceVariant · icon edit onSurfaceVariant · 24,608 342×72
button · "Continue" labelLarge white · fill primary, r24 · 24,756 342×48
```

## Pick a column
Board `BringTasks-Column.dc.html`, state `column` of `BringTasks` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,336 390×508
  heading · "Due date" headlineSmall onSurface · 24,374 95×28
  text · "Which one is it in your file?" bodyMedium onSurfaceVariant · 24,410 164×16
  radio · "TITLE" bodyLarge onSurface | "Renew passport, both kids, Plan the garden" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,440 390×60
  radio · "WHEN" bodyLarge onSurface | "2026-12-28, 2026-12-31" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,500 390×60
  radio · "GROUP" bodyLarge onSurface | "Home, Work" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,560 390×60
  radio · "STATE" bodyLarge onSurface | "open, done" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,620 390×60
  radio · "MEMO" bodyLarge onSurface | "Ask about "early" slots" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,680 390×60
  radio [on] · "Leave it out" bodyLarge onSurface · icon radio_button_checked primary · 0,740 390×56
  box · fill onSurface, r2 · 141,830 108×4
```

## Review
Board `BringTasks-Review.dc.html`, state `review` of `BringTasks`

```text
button · icon arrow_back onSurface · says "Back" · 4,32 48×48
text · "From another app" titleLarge onSurface · 56,42 322×28
heading · "93 tasks to add" headlineMedium onSurface · 24,97 191×33
text · "From tasks-backup.csv. Rows 42, 79 and 121 have no name and stay out." bodyLarge onSurfaceVariant · 24,138 320×43
box · border 1 outline, r12 · 24,208 342×56
  text · "Renew passport, both kids" labelLarge onSurface · 40,220 165×16
  text · "30 m · Home" bodySmall onSurface · 40,239 68×14
box · border 1 outline, r12 · 24,272 342×56
  text · "Plan the garden" labelLarge onSurface · 40,284 98×16
  text · "30 m · Due Thu, Dec 31 · Work" bodySmall onSurface · 40,303 159×14
box · border 1 outline, r12 · 24,336 342×56
  text · "Print return label" labelLarge onSurface · 40,348 104×16
  text · "30 m · Someday" bodySmall onSurface · 40,367 86×14
text · "and 90 more" bodyMedium onSurfaceVariant · 24,402 78×16
switch [on] · "Skip ones you already have" bodyLarge onSurface | "1 task with the same name" bodyMedium onSurfaceVariant · icon content_copy onSurfaceVariant · 0,436 390×60
switch [on] · "Clear dates that have passed" bodyLarge onSurface | "23 tasks" bodyMedium onSurfaceVariant · icon event_busy onSurfaceVariant · 0,496 390×60
switch · "Add finished tasks too" bodyLarge onSurface | "45 tasks, kept in Done" bodyMedium onSurfaceVariant · icon check_circle onSurfaceVariant · 0,556 390×60
switch [on] · "Turn lists into projects" bodyLarge onSurface | "Home, Work, Someday, Errands" bodyMedium onSurfaceVariant · icon folder onSurfaceVariant · 0,616 390×60
button · "Add 93 tasks" labelLarge white · fill primary, r24 · 24,756 342×48
```

## Added
Board `BringTasks-Done.dc.html`, state `done` of `BringTasks`

```text
button · icon arrow_back onSurface · says "Back" · 4,32 48×48
text · "From another app" titleLarge onSurface · 56,42 322×28
heading · "93 tasks are here" headlineMedium onSurface · 24,97 213×33
text · "They are in Waiting. Nothing is late." bodyLarge onSurfaceVariant · 24,138 250×19
box · fill surfaceContainerHighest, r16 · 24,184 342×80
  icon · icon hourglass_empty onSurface · 40,200 24×48
  text · "Each one has a length of 30 m for now. You can change it any time." bodyLarge onSurface · 80,200 270×48
button · "Undo" labelLarge primary · border 1 outline, r24 · 24,756 168×48
button · "Find times" labelLarge white · fill primary, r24 · 200,756 166×48
```

## File not supported
Board `BringTasks-Unread.dc.html`, state `unread` of `BringTasks`

```text
button · icon arrow_back onSurface · says "Back" · 4,32 48×48
text · "From another app" titleLarge onSurface · 56,42 322×28
icon · icon error onSurfaceVariant · 24,252 40×48
heading · "We can’t read this file" headlineMedium onSurface · 24,317 264×33
text · "It has to be a .csv, .json, .ics or .txt file. You can also paste your list." bodyLarge onSurfaceVariant · 24,358 332×43
button · "Paste a list" labelLarge primary · border 1 outline, r24 · 24,756 164×48
button · "Choose another file" labelLarge white · fill primary, r24 · 196,756 170×48
```

## No tasks in the file
Board `BringTasks-NoTasks.dc.html`, state `empty` of `BringTasks`

```text
button · icon arrow_back onSurface · says "Back" · 4,32 48×48
text · "From another app" titleLarge onSurface · 56,42 322×28
icon · icon draft onSurfaceVariant · 24,252 40×48
heading · "No tasks in this file" headlineMedium onSurface · 24,317 236×33
text · "Check that the export finished, then try again." bodyLarge onSurfaceVariant · 24,358 320×19
button · "Paste a list" labelLarge primary · border 1 outline, r24 · 24,756 164×48
button · "Choose another file" labelLarge white · fill primary, r24 · 196,756 170×48
```
