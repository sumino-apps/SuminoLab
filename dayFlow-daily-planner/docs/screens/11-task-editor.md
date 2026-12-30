# Screen reference 11: Task editor

> Made by a script from the finished boards. Behavior, logic and rules: `../features/11-task-editor.md`. How to read these lines: `README.md` in this folder.

## New task
Board `TaskEdit.dc.html`

```text
button · icon close onSurface · says "Close" · 4,32 48×48
text · "New task" titleLarge onSurface · 56,43 91×25
button · icon mic onSurfaceVariant · says "Say the task" · 338,32 48×48
text field · hint "What do you need to do?" · says "Task name" · 24,88 342×36
box · border 1 outline, r20 · 24,140 342×40
  radio [on] · "Find a time" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer · 25,141 113×38
  radio · "Set time" labelLarge onSurface · 138,141 114×38
  radio · "Wait" labelLarge onSurface · 251,141 114×38
box · border 1 outlineVariant, r16 · 24,196 342×186
  heading · "Today" titleMedium onSurface · 41,215 43×19
  text · "1 h 20 m free after" bodyMedium onSurfaceVariant · 234,217 115×16
  text · "4:00 PM" bodySmall onSurfaceVariant · 41,263 51×14
  box · fill primaryContainer, r12 · 109,249 240×56
    text · "Gym" labelLarge onPrimaryContainer · 125,261 29×16
    text · "1 h" bodySmall onPrimaryContainer · 125,280 16×14
  text · "5:00 PM" bodySmall primary · 41,323 51×14
  box · fill primary, r12 · 109,309 240×56
    text · "Your task" labelLarge white · 125,321 59×16
    text · "30 m" bodySmall white · 125,340 27×14
text · "Length" labelLarge onSurfaceVariant · 24,404 43×16
button · "15 m" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 66×32 · 24,422 66×48
button [on] · "30 m" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 84×32 · 98,422 84×48
button · "1 h" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 53×32 · 189,422 53×48
button · "Other" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 69×32 · 250,422 69×48
button · "Due date" bodyLarge onSurface | "None" bodyMedium onSurfaceVariant · icon flag onSurfaceVariant · 0,478 390×56
button · "Repeat" bodyLarge onSurface | "Never" bodyMedium onSurfaceVariant · icon repeat onSurfaceVariant · 0,534 390×56
button · "Reminder" bodyLarge onSurface | "Off" bodyMedium onSurfaceVariant · icon notifications onSurfaceVariant · 0,590 390×56
button · "More details" labelLarge primary · icon expand_more primary · 12,646 130×48
button [disabled] · "Add" labelLarge onSurface 38% · fill onSurface 12%, r24 · 24,748 342×48
```

## Time from text
Board `TaskEdit-Typed.dc.html`, state `typed` of `TaskEdit`

```text
button · icon close onSurface · says "Close" · 4,32 48×48
text · "New task" titleLarge onSurface · 56,43 91×25
button · icon mic onSurfaceVariant · says "Say the task" · 338,32 48×48
text field · "Call mom tomorrow 5pm 15m" headlineMedium onSurface · value "Call mom tomorrow 5pm 15m" · hint "What do you need to do?" · says "Task name" · 24,88 342×72
text · "From your text:" bodyMedium onSurfaceVariant | "Tomorrow · 5:00 PM · 15 m" labelLarge primary · 24,182 266×20
button · "Undo" labelLarge primary · 321,168 57×48
box · border 1 outline, r20 · 24,224 342×40
  radio · "Find a time" labelLarge onSurface · 25,225 113×38
  radio [on] · "Set time" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer · 138,225 114×38
  radio · "Wait" labelLarge onSurface · 251,225 114×38
box · border 1 outlineVariant, r16 · 24,280 342×234
  heading · "Tomorrow" titleMedium onSurface · 41,299 73×19
  text · "5 h 45 m free after" bodyMedium onSurfaceVariant · 234,301 115×16
  text · "1:00 PM" bodySmall onSurfaceVariant · 41,347 51×14
  box · fill surfaceContainerHighest, r12 · 109,333 240×56
    text · "Lunch" labelLarge onSurface · 125,345 38×16
    text · "1 h" bodySmall onSurface · 125,364 16×14
  text · "5:00 PM" bodySmall primary · 41,407 51×14
  box · fill primary, r12 · 109,393 240×56
    text · "Call mom" labelLarge white · 125,405 60×16
    text · "15 m" bodySmall white · 125,424 27×14
  button · "Change day" labelLarge primary · 33,457 97×48
  button · "Change time" labelLarge primary · 130,457 103×48
text · "Length" labelLarge onSurfaceVariant · 24,536 43×16
button [on] · "15 m" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 84×32 · 24,554 84×48
button · "30 m" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 66×32 · 116,554 66×48
button · "1 h" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 53×32 · 189,554 53×48
button · "Other" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 69×32 · 250,554 69×48
button · "Due date" bodyLarge onSurface | "None" bodyMedium onSurfaceVariant · icon flag onSurfaceVariant · 0,610 390×56
button · "Repeat" bodyLarge onSurface | "Never" bodyMedium onSurfaceVariant · icon repeat onSurfaceVariant · 0,666 390×56
button · "Reminder" bodyLarge onSurface | "Off" bodyMedium onSurfaceVariant · icon notifications onSurfaceVariant · 0,722 390×56
button · "More details" labelLarge primary · icon expand_more primary · 12,778 130×48
button · "Add" labelLarge white · fill primary, r24 · 24,748 342×48
```

## Set time, overlap
Board `TaskEdit-Clash.dc.html`, state `clash` of `TaskEdit`

```text
Like "Time from text", with these changes
+ text field · "Pick up the cake" headlineMedium onSurface · value "Pick up the cake" · hint "What do you need to do?" · says "Task name" · 24,88 342×36
+   heading · "Today" titleMedium onSurface · 41,215 43×19
+   text · "1 h 50 m free after" bodyMedium onSurfaceVariant · 234,217 115×16
+   text · "11:15 AM" bodySmall onSurfaceVariant · 41,263 58×14
+   box · fill primaryContainer, r12 · 109,249 240×56
+     text · "Write project report" labelLarge onPrimaryContainer · 125,261 121×16
+     text · "1 h 30 m" bodySmall onPrimaryContainer · 125,280 46×14
+   text · "1:30 PM" bodySmall primary · 41,383 51×14
+     text · "Pick up the cake" labelLarge white · 125,381 103×16
+     text · "30 m" bodySmall white · 125,400 27×14
+   status · border 1 outlineVariant · 41,481 308×57
+     icon · icon info onSurfaceVariant · 41,504 20×20
+     text · "Over Lunch." bodyMedium onSurface · 73,506 73×16
+     button · "Use 5:00 PM" labelLarge primary · 245,490 104×48
+ button · "15 m" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 66×32 · 24,595 66×48
+ button [on] · "30 m" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 84×32 · 98,595 84×48
- text field · "Call mom tomorrow 5pm 15m" · value "Call mom tomorrow 5pm 15m" · hint "What do you need to do?" · says "Task name"
- text · "From your text:" | "Tomorrow · 5:00 PM · 15 m"
- button · "Undo"
- heading · "Tomorrow"
- text · "5 h 45 m free after"
- text · "5:00 PM"
- text · "Call mom"
- text · "15 m"
- button [on] · "15 m" · icon check
- button · "30 m"
```

## Waits for a time
Board `TaskEdit-Wait.dc.html`, state `wait` of `TaskEdit`

```text
button · icon close onSurface · says "Close" · 4,32 48×48
text · "New task" titleLarge onSurface · 56,43 91×25
button · icon mic onSurfaceVariant · says "Say the task" · 338,32 48×48
text field · "Learn to bake bread" headlineMedium onSurface · value "Learn to bake bread" · hint "What do you need to do?" · says "Task name" · 24,88 342×36
box · border 1 outline, r20 · 24,140 342×40
  radio · "Find a time" labelLarge onSurface · 25,141 113×38
  radio · "Set time" labelLarge onSurface · 138,141 114×38
  radio [on] · "Wait" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer · 251,141 114×38
box · border 1 outlineVariant, r16 · 24,196 342×102
  icon · icon hourglass_empty onSurfaceVariant · 41,213 24×68
  text · "Waits for a time" titleMedium onSurface · 81,215 113×19
  text · "You will find it in Tasks. Find times can place it later." bodyMedium onSurfaceVariant · 81,243 239×36
text · "Length" labelLarge onSurfaceVariant · 24,320 43×16
button · "15 m" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 66×32 · 24,338 66×48
button · "30 m" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 66×32 · 98,338 66×48
button [on] · "1 h" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 71×32 · 171,338 71×48
button · "Other" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 69×32 · 250,338 69×48
button · "Due date" bodyLarge onSurface | "None" bodyMedium onSurfaceVariant · icon flag onSurfaceVariant · 0,394 390×56
button · "Repeat" bodyLarge onSurface | "Never" bodyMedium onSurfaceVariant · icon repeat onSurfaceVariant · 0,450 390×56
button · "Reminder" bodyLarge onSurface | "Off" bodyMedium onSurfaceVariant · icon notifications onSurfaceVariant · 0,506 390×56
button · "More details" labelLarge primary · icon expand_more primary · 12,562 130×48
button · "Add" labelLarge white · fill primary, r24 · 24,748 342×48
```

## Edit task
Board `TaskEdit-Edit.dc.html`, state `edit` of `TaskEdit`

```text
button · icon close onSurface · says "Close" · 4,32 48×48
text · "Edit task" titleLarge onSurface · 56,43 84×25
button · icon delete onSurfaceVariant · says "Delete" · 338,32 48×48
text field · "Write project report" headlineMedium onSurface · value "Write project report" · hint "What do you need to do?" · says "Task name" · 24,88 342×36
box · border 1 outline, r20 · 24,140 342×40
  radio [on] · "Find a time" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer · 25,141 113×38
  radio · "Set time" labelLarge onSurface · 138,141 114×38
  radio · "Wait" labelLarge onSurface · 251,141 114×38
box · border 1 outlineVariant, r16 · 24,196 342×246
  heading · "Today" titleMedium onSurface · 41,215 43×19
  text · "1 h 50 m free after" bodyMedium onSurfaceVariant · 234,217 115×16
  text · "11:00 AM" bodySmall onSurfaceVariant · 41,263 58×14
  box · fill primaryContainer, r12 · 109,249 240×56
    text · "Call the bank" labelLarge onPrimaryContainer · 125,261 81×16
    text · "15 m" bodySmall onPrimaryContainer · 125,280 27×14
  text · "11:15 AM" bodySmall primary · 41,323 58×14
  box · fill primary, r12 · 109,309 240×56
    text · "Write project report" labelLarge white · 125,321 121×16
    text · "1 h 30 m" bodySmall white · 125,340 46×14
  text · "1:00 PM" bodySmall onSurfaceVariant · 41,383 51×14
  box · fill surfaceContainerHighest, r12 · 109,369 240×56
    text · "Lunch" labelLarge onSurface · 125,381 38×16
    text · "1 h" bodySmall onSurface · 125,400 16×14
text · "Length" labelLarge onSurfaceVariant · 24,464 43×16
button · "15 m" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 66×32 · 24,482 66×48
button · "30 m" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 66×32 · 98,482 66×48
button · "1 h" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 53×32 · 171,482 53×48
button [on] · "1 h 30 m" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 106×32 · 232,482 106×48
button · "Due date" bodyLarge onSurface | "Today" bodyMedium primary · icon flag onSurfaceVariant · 0,538 390×56
button · "Repeat" bodyLarge onSurface | "Never" bodyMedium onSurfaceVariant · icon repeat onSurfaceVariant · 0,594 390×56
button · "Reminder" bodyLarge onSurface | "10 m before" bodyMedium primary · icon notifications onSurfaceVariant · 0,650 390×56
button · "More details" labelLarge primary · icon expand_more primary · 12,706 130×48
button · "Save" labelLarge white · fill primary, r24 · 24,748 342×48
```

## More details
Board `TaskEdit-More.dc.html`, state `more` of `TaskEdit`

```text
Like "Edit task", with these changes
+ button · "Priority" bodyLarge onSurface | "High" bodyMedium primary · icon low_priority onSurfaceVariant · 0,332 390×56
+ button · "Energy" bodyLarge onSurface | "High" bodyMedium primary · icon battery_5_bar onSurfaceVariant · 0,388 390×56
+ button · "Project" bodyLarge onSurface | "Work" bodyMedium primary · icon folder onSurfaceVariant · 0,444 390×56
+ button · "Tags" bodyLarge onSurface | "None" bodyMedium onSurfaceVariant · icon sell onSurfaceVariant · 0,500 390×56
+ button · "Hours" bodyLarge onSurface | "Work hours" bodyMedium onSurfaceVariant · icon schedule onSurfaceVariant · 0,556 390×56
+ button · "Runs by itself" bodyLarge onSurface | "No" bodyMedium onSurfaceVariant · icon local_laundry_service onSurfaceVariant · 0,612 390×56
+ button · "Good until" bodyLarge onSurface | "Always" bodyMedium onSurfaceVariant · icon event_busy onSurfaceVariant · 0,668 390×56
+ button · "Photo or file" bodyLarge onSurface | "None" bodyMedium onSurfaceVariant · icon attach_file onSurfaceVariant · 0,724 390×56
+ heading · "Steps" titleMedium onSurface · 24,796 342×24
+ checkbox [on] · icon check_circle onSurfaceVariant · says "Done: Collect the numbers" · 12,824 48×48
+ text · "Collect the numbers" bodyLarge onSurface · 68,838 143×19
+ button · icon close onSurfaceVariant · says "Remove step: Collect the numbers" · 330,824 48×48
+ checkbox · icon radio_button_unchecked onSurfaceVariant · says "Done: Write the summary" · 12,872 48×48
+ text · "Write the summary" bodyLarge onSurface · 68,886 135×19
+ button · icon close onSurfaceVariant · says "Remove step: Write the summary" · 330,872 48×48
+ icon · icon add onSurfaceVariant · 24,932 24×24
+ text field · hint "Add a step" · says "Add a step" · 68,920 298×48
+ heading · "Notes" titleMedium onSurface · 24,984 342×24
+ text field · "Keep it to two pages." bodyLarge onSurface · value "Keep it to two pages." · hint "Anything to remember" · says "Notes" · border 1 outline, r12 · 24,1020 342×98
- button · "More details" · icon expand_more
```

## Steps and notes
Board `TaskEdit-Steps.dc.html`, state `steps` of `TaskEdit`

```text
Like "More details", with these changes
```

## Length
Board `TaskEdit-Length.dc.html`, state `length` of `TaskEdit` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,564 390×280
  heading · "Length" headlineSmall onSurface · 24,602 73×28
  text · "How long it usually takes you." bodyMedium onSurfaceVariant · 24,638 184×16
  button · icon remove onSurface · says "Less" · 59,676 48×48
  text · "1 h 15 m" headlineSmall onSurface · 149,686 93×28
  button · icon add onSurface · says "More" · 283,676 48×48
  button · "Done" labelLarge white · fill primary, r24 · 24,748 342×48
  box · fill onSurface, r2 · 141,830 108×4
```

## Due date
Board `TaskEdit-Due.dc.html`, state `due` of `TaskEdit` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,436 390×408
  heading · "Due date" headlineSmall onSurface · 24,474 95×28
  radio · "None" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant · 0,516 390×56
  radio · "Today" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant · 0,572 390×56
  radio · "Tomorrow" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant · 0,628 390×56
  radio [on] · "Fri, Jan 1" bodyLarge onSurface · icon radio_button_checked primary · 0,684 390×56
  menuitem · "Pick a date" bodyLarge onSurface · icon calendar_month onSurfaceVariant · 0,740 390×56
  box · fill onSurface, r2 · 141,830 108×4
```

## Pick a date
Board `TaskEdit-Date.dc.html`, state `date` of `TaskEdit` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerHigh, r28 · 23,198 344×448
  text · "January 2027" titleMedium onSurface · 51,228 98×19
  button · icon chevron_left onSurfaceVariant · says "Previous month" · 251,214 48×48
  button · icon chevron_right onSurfaceVariant · says "Next month" · 299,214 48×48
  text · "S" bodySmall onSurfaceVariant · 58,274 7×16
  text · "M" bodySmall onSurfaceVariant · 101,274 10×16
  text · "T" bodySmall onSurfaceVariant · 147,274 7×16
  text · "W" bodySmall onSurfaceVariant · 190,274 11×16
  text · "T" bodySmall onSurfaceVariant · 236,274 7×16
  text · "F" bodySmall onSurfaceVariant · 281,274 7×16
  text · "S" bodySmall onSurfaceVariant · 325,274 7×16
  5 × button 45×44, r0 · fills empty ×5 · from 39,302 to 217,302
  button [on] · "1" bodyMedium white · says "Fri, Jan 1" · fill primary, r20, drawn 40×40 · 262,302 45×44
  button · "2" bodyMedium onSurface · says "Sat, Jan 2" · 306,302 45×44
  button · "3" bodyMedium onSurface · says "Sun, Jan 3" · 39,346 45×44
  button · "4" bodyMedium onSurface · says "Mon, Jan 4" · 84,346 45×44
  button · "5" bodyMedium onSurface · says "Tue, Jan 5" · 128,346 45×44
  button · "6" bodyMedium onSurface · says "Wed, Jan 6" · 173,346 45×44
  button · "7" bodyMedium onSurface · says "Thu, Jan 7" · 217,346 45×44
  button · "8" bodyMedium onSurface · says "Fri, Jan 8" · 262,346 45×44
  button · "9" bodyMedium onSurface · says "Sat, Jan 9" · 306,346 45×44
  button · "10" bodyMedium onSurface · says "Sun, Jan 10" · 39,390 45×44
  button · "11" bodyMedium onSurface · says "Mon, Jan 11" · 84,390 45×44
  button · "12" bodyMedium onSurface · says "Tue, Jan 12" · 128,390 45×44
  button · "13" bodyMedium onSurface · says "Wed, Jan 13" · 173,390 45×44
  button · "14" bodyMedium onSurface · says "Thu, Jan 14" · 217,390 45×44
  button · "15" bodyMedium onSurface · says "Fri, Jan 15" · 262,390 45×44
  button · "16" bodyMedium onSurface · says "Sat, Jan 16" · 306,390 45×44
  button · "17" bodyMedium onSurface · says "Sun, Jan 17" · 39,434 45×44
  button · "18" bodyMedium onSurface · says "Mon, Jan 18" · 84,434 45×44
  button · "19" bodyMedium onSurface · says "Tue, Jan 19" · 128,434 45×44
  button · "20" bodyMedium onSurface · says "Wed, Jan 20" · 173,434 45×44
  button · "21" bodyMedium onSurface · says "Thu, Jan 21" · 217,434 45×44
  button · "22" bodyMedium onSurface · says "Fri, Jan 22" · 262,434 45×44
  button · "23" bodyMedium onSurface · says "Sat, Jan 23" · 306,434 45×44
  button · "24" bodyMedium onSurface · says "Sun, Jan 24" · 39,478 45×44
  button · "25" bodyMedium onSurface · says "Mon, Jan 25" · 84,478 45×44
  button · "26" bodyMedium onSurface · says "Tue, Jan 26" · 128,478 45×44
  button · "27" bodyMedium onSurface · says "Wed, Jan 27" · 173,478 45×44
  button · "28" bodyMedium onSurface · says "Thu, Jan 28" · 217,478 45×44
  button · "29" bodyMedium onSurface · says "Fri, Jan 29" · 262,478 45×44
  button · "30" bodyMedium onSurface · says "Sat, Jan 30" · 306,478 45×44
  button · "31" bodyMedium onSurface · says "Sun, Jan 31" · 39,522 45×44
  button · "Cancel" labelLarge primary · 276,574 67×48
```

## Repeat weekly
Board `TaskEdit-Repeat.dc.html`, state `repeat` of `TaskEdit` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,192 390×652
  heading · "Repeat" headlineSmall onSurface · 24,230 75×28
  radio · "Never" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant · 0,272 390×56
  radio · "Every day" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant · 0,328 390×56
  radio [on] · "Every week" bodyLarge onSurface · icon radio_button_checked primary · 0,384 390×56
  radio · "Every 2 weeks" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant · 0,440 390×56
  radio · "Every month" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant · 0,496 390×56
  radio · "After I finish it" bodyLarge onSurface | "Counts from the day you check it off" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,552 390×60
  button · "S" labelLarge onSurfaceVariant · says "Sunday" · border 1 outline, r20, drawn 40×40 · 20,620 48×48
  button · "M" labelLarge onSurfaceVariant · says "Monday" · border 1 outline, r20, drawn 40×40 · 70,620 48×48
  button [on] · "T" labelLarge onSecondaryContainer · says "Tuesday" · fill secondaryContainer, border 1 secondaryContainer, r20, drawn 40×40 · 121,620 48×48
  button · "W" labelLarge onSurfaceVariant · says "Wednesday" · border 1 outline, r20, drawn 40×40 · 171,620 48×48
  button · "T" labelLarge onSurfaceVariant · says "Thursday" · border 1 outline, r20, drawn 40×40 · 221,620 48×48
  button [on] · "F" labelLarge onSecondaryContainer · says "Friday" · fill secondaryContainer, border 1 secondaryContainer, r20, drawn 40×40 · 272,620 48×48
  button · "S" labelLarge onSurfaceVariant · says "Saturday" · border 1 outline, r20, drawn 40×40 · 322,620 48×48
  menuitem · "Ends" bodyLarge onSurface | "Never" bodyMedium onSurfaceVariant · icon event onSurfaceVariant · 0,680 390×60
  button · "Done" labelLarge white · fill primary, r24 · 24,748 342×48
  box · fill onSurface, r2 · 141,830 108×4
```

## Repeat after done
Board `TaskEdit-After.dc.html`, state `after` of `TaskEdit` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,188 390×656
  heading · "Repeat" headlineSmall onSurface · 24,226 75×28
  radio · "Never" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant · 0,268 390×56
  radio · "Every day" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant · 0,324 390×56
  radio · "Every week" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant · 0,380 390×56
  radio · "Every 2 weeks" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant · 0,436 390×56
  radio · "Every month" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant · 0,492 390×56
  radio [on] · "After I finish it" bodyLarge onSurface | "Counts from the day you check it off" bodyMedium onSurfaceVariant · icon radio_button_checked primary · 0,548 390×60
  button · icon remove onSurface · says "Less" · 59,616 48×48
  text · "3 days" headlineSmall onSurface · 160,626 70×28
  button · icon add onSurface · says "More" · 283,616 48×48
  menuitem · "Ends" bodyLarge onSurface | "Never" bodyMedium onSurfaceVariant · icon event onSurfaceVariant · 0,680 390×60
  button · "Done" labelLarge white · fill primary, r24 · 24,748 342×48
  box · fill onSurface, r2 · 141,830 108×4
```

## Reminder
Board `TaskEdit-Reminder.dc.html`, state `reminder` of `TaskEdit` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,316 390×528
  heading · "Reminder" headlineSmall onSurface · 24,354 102×28
  radio · "Off" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant · 0,396 390×56
  radio · "At the start" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant · 0,452 390×56
  radio · "5 m before" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant · 0,508 390×56
  radio [on] · "10 m before" bodyLarge onSurface · icon radio_button_checked primary · 0,564 390×56
  radio · "30 m before" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant · 0,620 390×56
  switch [on] · "Say it out loud" bodyLarge onSurface · icon volume_up onSurfaceVariant · 0,684 390×56
  button · "Done" labelLarge white · fill primary, r24 · 24,748 342×48
  box · fill onSurface, r2 · 141,830 108×4
```

## Start time
Board `TaskEdit-Time.dc.html`, state `time` of `TaskEdit` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerHigh, r28 · 37,283 316×278
  text · "Start time" labelMedium onSurfaceVariant · 61,307 268×16
  label · "Hour" bodySmall onSurfaceVariant · fill surfaceContainerHighest, r8, drawn 96×72 · 61,343 96×94
    text field · value "2" · says "Hour" · fill surfaceContainerHighest, r8 · 61,343 96×72
  text · ":" displayMedium onSurface · 165,343 11×72
  label · "Minute" bodySmall onSurfaceVariant · fill surfaceContainerHighest, r8, drawn 96×72 · 184,343 96×94
    text field · value "15" · says "Minute" · fill surfaceContainerHighest, r8 · 184,343 96×72
  radiogroup · says "AM or PM" · border 1 outline, r8 · 288,343 41×72
    radio · "AM" labelLarge onSurfaceVariant · 289,344 39×35
    radio [on] · "PM" labelLarge onTertiaryContainer · fill tertiaryContainer · 289,379 39×35
  text · "Over Doctor visit, 2:00 PM – 3:00 PM" bodyMedium onSurfaceVariant · 61,455 228×16
  button · "Cancel" labelLarge primary · 212,489 67×48
  button · "OK" labelLarge primary · 286,489 42×48
status · border 1 outlineVariant · 41,481 308×57
  icon · icon info onSurfaceVariant · 41,504 20×20
  text · "Over Buy groceries." bodyMedium onSurface · 73,506 120×16
  button · "Use 5:00 PM" labelLarge primary · 245,490 104×48
```

## Runs by itself
Board `TaskEdit-RunsItself.dc.html`, state `selfrun` of `TaskEdit` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,436 390×408
  heading · "Runs by itself" headlineSmall onSurface · 24,474 143×28
  text · "Laundry, oven, a download. Other tasks can go in while it runs." bodyMedium onSurfaceVariant · 24,510 338×36
  radio · "No" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant · 0,560 390×56
  radio [on] · "5 m hands-on" bodyLarge onSurface | "Then 55 m on its own" bodyMedium onSurfaceVariant · icon radio_button_checked primary · 0,616 390×60
  radio · "10 m hands-on" bodyLarge onSurface | "Then 50 m on its own" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,676 390×60
  radio · "15 m hands-on" bodyLarge onSurface | "Then 45 m on its own" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,736 390×60
  box · fill onSurface, r2 · 141,830 108×4
```

## Discard
Board `TaskEdit-Discard.dc.html`, state `leave` of `TaskEdit` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerHigh, r28 · 39,328 312×188
  heading · "Discard this task?" headlineSmall onSurface · 63,354 189×28
  text · "What you typed won’t be saved." bodyMedium onSurfaceVariant · 63,400 264×20
  button · "Discard" labelLarge primary · 146,444 71×48
  button · "Keep editing" labelLarge primary · 225,444 102×48
```

## Delete repeating
Board `TaskEdit-Delete.dc.html`, state `remove` of `TaskEdit` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerHigh, r28 · 39,284 312×276
  heading · "Delete a repeating task?" headlineSmall onSurface · 63,310 256×28
  text · "“Water the plants” repeats: Wed, Sat." bodyMedium onSurfaceVariant · 63,358 227×16
  button · "Only this one" labelLarge primary · 222,392 105×48
  button · "This and all later ones" labelLarge primary · 165,440 162×48
  button · "Cancel" labelLarge primary · 260,488 67×48
```

## Project
Board `TaskEdit-Project.dc.html`, state `proj` of `TaskEdit` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,420 390×424
  heading · "Project" headlineSmall onSurface · 24,458 76×28
  radio · "None" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant · 0,500 390×56
  radio [on] · "Work" bodyLarge onSurface · icon radio_button_checked primary · 0,556 390×56
  radio · "Home" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant · 0,612 390×56
  radio · "Study" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant · 0,668 390×56
  label · "New project" bodySmall onSurfaceVariant · border 1 outline, r4, drawn 297×56 · 24,732 297×56
    text field · border 1 outline, r4 · 24,732 297×56
  button [disabled] · "Add" labelLarge onSurface 38% · 329,736 49×48
  box · fill onSurface, r2 · 141,830 108×4
```

## Tags
Board `TaskEdit-Tags.dc.html`, state `tags` of `TaskEdit` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,484 390×360
  heading · "Tags" headlineSmall onSurface · 24,522 52×28
  text · "For things that go across projects. You can also type #phone in the name." bodyMedium onSurfaceVariant · 24,558 326×36
  button [on] · "#phone" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 99×32 · 24,608 99×48
  button · "#weekend" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 98×32 · 131,608 98×48
  label · "New tag" bodySmall onSurfaceVariant · border 1 outline, r4, drawn 297×56 · 24,676 297×56
    text field · value "client" · border 1 outline, r4 · 24,676 297×56
  button · "Add" labelLarge primary · 329,680 49×48
  button · "Done" labelLarge white · fill primary, r24 · 24,748 342×48
  box · fill onSurface, r2 · 141,830 108×4
```

## Phone number in the notes
Board `TaskEdit-Call.dc.html`, state `act` of `TaskEdit`

```text
Like "More details", with these changes
+ text field · "Call the bank" headlineMedium onSurface · value "Call the bank" · hint "What do you need to do?" · says "Task name" · 24,-712 342×36
+   text · "3 h 5 m free after" bodyMedium onSurfaceVariant · 242,-583 107×16
+   text · "10:40 AM" bodySmall primary · 41,-537 58×14
+ button [on] · "15 m" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 84×32 · 24,-378 84×48
+ button · "Other" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 69×32 · 250,-378 69×48
+ button · "Reminder" bodyLarge onSurface | "Off" bodyMedium onSurfaceVariant · icon notifications onSurfaceVariant · 0,-210 390×56
+ button · "Energy" bodyLarge onSurface | "Low" bodyMedium primary · icon battery_5_bar onSurfaceVariant · 0,-98 390×56
+ button · "Project" bodyLarge onSurface | "None" bodyMedium onSurfaceVariant · icon folder onSurfaceVariant · 0,-42 390×56
+ button · "Tags" bodyLarge onSurface | "#phone" bodyMedium primary · icon sell onSurfaceVariant · 0,14 390×56
+ text field · "Ask about the new card. 303-555-0142" bodyLarge onSurface · value "Ask about the new card. 303-555-0142" · hint "Anything to remember" · says "Notes" · border 1 outline, r12 · 24,438 342×98
+ icon · icon call primary · 24,546 20×20
+ text · "The task gets a button: Call 303-555-0142" bodyMedium onSurfaceVariant · 56,548 259×16
- text field · "Write project report" · value "Write project report" · hint "What do you need to do?" · says "Task name"
- text · "1 h 50 m free after"
- text · "11:15 AM"
- text · "Write project report"
- text · "1 h 30 m"
- text · "1:00 PM"
- box
- text · "Lunch"
- text · "1 h"
- button · "15 m"
- button [on] · "1 h 30 m" · icon check
- button · "Reminder" | "10 m before" · icon notifications
- button · "Energy" | "High" · icon battery_5_bar
- button · "Project" | "Work" · icon folder
- button · "Tags" | "None" · icon sell
- checkbox [on] · icon check_circle · says "Done: Collect the numbers"
- text · "Collect the numbers"
- button · icon close · says "Remove step: Collect the numbers"
- checkbox · icon radio_button_unchecked · says "Done: Write the summary"
- text · "Write the summary"
- button · icon close · says "Remove step: Write the summary"
- text field · "Keep it to two pages." · value "Keep it to two pages." · hint "Anything to remember" · says "Notes"
```
