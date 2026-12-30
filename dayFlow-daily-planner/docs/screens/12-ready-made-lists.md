# Screen reference 12: Ready-made lists

> Made by a script from the finished boards. Behavior, logic and rules: `../features/12-ready-made-lists.md`. How to read these lines: `README.md` in this folder.

## All lists
Board `ReadyLists.dc.html`

```text
button · icon arrow_back onSurface · says "Back" · 4,32 48×48
text · "Ready-made lists" titleLarge onSurface · 56,42 322×28
heading · "Big things, ready to plan" headlineMedium onSurface · 24,96 342×36
text · "Pick one and set a date. Every task gets its own due date." bodyLarge onSurfaceVariant · 24,136 342×48
button · "Moving" titleMedium onPrimaryContainer | "14 tasks" bodySmall onPrimaryContainer · icon local_shipping primary · says "Moving, 14 tasks" · fill primaryContainer, r16 · 24,208 167×120
button · "Tax time" titleMedium onSurface | "9 tasks" bodySmall onSurface · icon receipt_long onTertiaryContainer · says "Tax time, 9 tasks" · fill surfaceContainer, r16 · 199,208 167×120
button · "Trip" titleMedium onSurface | "8 tasks" bodySmall onSurface · icon flight onTertiaryContainer · says "Trip, 8 tasks" · fill surfaceContainer, r16 · 24,336 167×120
button · "Back to school" titleMedium onPrimaryContainer | "7 tasks" bodySmall onPrimaryContainer · icon school primary · says "Back to school, 7 tasks" · fill primaryContainer, r16 · 199,336 167×120
button · "New job" titleMedium onPrimaryContainer | "6 tasks" bodySmall onPrimaryContainer · icon badge primary · says "New job, 6 tasks" · fill primaryContainer, r16 · 24,464 167×120
button · "Holiday hosting" titleMedium onSurface | "7 tasks" bodySmall onSurface · icon celebration onTertiaryContainer · says "Holiday hosting, 7 tasks" · fill surfaceContainer, r16 · 199,464 167×120
button · "Spring cleaning" titleMedium onSurface | "6 tasks" bodySmall onSurface · icon cleaning_services onTertiaryContainer · says "Spring cleaning, 6 tasks" · fill surfaceContainer, r16 · 24,592 167×120
button · "Birthday party" titleMedium onPrimaryContainer | "6 tasks" bodySmall onPrimaryContainer · icon cake primary · says "Birthday party, 6 tasks" · fill primaryContainer, r16 · 199,592 167×120
heading · "Your lists" titleMedium onSurface · 24,736 342×24
button · "Make your own list" bodyLarge onSurface · icon add onSurfaceVariant · 0,764 390×56
```

## One list
Board `ReadyLists-Moving.dc.html`, state `one` of `ReadyLists`

```text
button · icon arrow_back onSurface · says "Back" · 4,32 48×48
text · "Moving" titleLarge onSurface · 56,43 72×25
button · "Clear all" labelLarge primary · 303,32 75×48
text · "Moving day" labelLarge onSurfaceVariant · 24,98 72×16
heading · "Sat, Jan 30, 2027" headlineMedium onSurface · 24,117 213×33
button · "Change" labelLarge onTertiaryContainer · icon edit_calendar onTertiaryContainer · fill tertiaryContainer, r20 · 258,112 108×40
text · "14 tasks, 9 h 30 m. 3 should start now." bodyLarge onSurfaceVariant · 24,158 273×19
box · fill tertiary, r12 · 24,204 48×24
  text · "Now" labelMedium white · 36,208 24×16
heading · "Start now, these take time" bodyMedium onSurfaceVariant · 92,208 161×16
checkbox [on] · "Compare moving companies" labelLarge onSurface | "1 h" bodySmall onSurface · icon check_box(filled) primary · border 1 outlineVariant, r12 · 92,234 274×56
checkbox [on] · "Book the movers" labelLarge onSurface | "30 m" bodySmall onSurface · icon check_box(filled) primary · border 1 outlineVariant, r12 · 92,294 274×56
checkbox [on] · "Book internet for the new place" labelLarge onSurface | "20 m" bodySmall onSurface · icon check_box(filled) primary · border 1 outlineVariant, r12 · 92,354 274×56
text · "Dec 31" labelMedium onSurface · 24,434 37×16
text · "Thu" bodySmall onSurfaceVariant · 24,455 20×14
heading · "30 days before" bodyMedium onSurfaceVariant · 92,434 92×16
checkbox [on] · "Give notice on your current place" labelLarge onSurface | "30 m" bodySmall onSurface · icon check_box(filled) primary · border 1 outlineVariant, r12 · 92,460 274×56
text · "Jan 2" labelMedium onSurface · 24,540 30×16
text · "Sat" bodySmall onSurfaceVariant · 24,561 18×14
heading · "4 weeks before" bodyMedium onSurfaceVariant · 92,540 95×16
checkbox [on] · "Order boxes and tape" labelLarge onSurface | "15 m" bodySmall onSurface · icon check_box(filled) primary · border 1 outlineVariant, r12 · 92,566 274×56
checkbox [on] · "Set up mail forwarding" labelLarge onSurface | "15 m" bodySmall onSurface · icon check_box(filled) primary · border 1 outlineVariant, r12 · 92,626 274×56
text · "Jan 9" labelMedium onSurface · 24,706 30×16
text · "Sat" bodySmall onSurfaceVariant · 24,727 18×14
heading · "3 weeks before" bodyMedium onSurfaceVariant · 92,706 95×16
checkbox [on] · "Move power, gas and water" labelLarge onSurface | "45 m" bodySmall onSurface · icon check_box(filled) primary · border 1 outlineVariant, r12 · 92,732 274×56
checkbox [on] · "Tell your bank and employer" labelLarge onSurface | "30 m" bodySmall onSurface · icon check_box(filled) primary · border 1 outlineVariant, r12 · 92,792 274×56
text · "Jan 16" labelMedium onSurface · 24,872 36×16
text · "Sat" bodySmall onSurfaceVariant · 24,893 18×14
heading · "2 weeks before" bodyMedium onSurfaceVariant · 92,872 95×16
checkbox [on] · "Pack things you rarely use" labelLarge onSurface | "2 h" bodySmall onSurface · icon check_box(filled) primary · border 1 outlineVariant, r12 · 92,898 274×56
text · "Jan 23" labelMedium onSurface · 24,978 36×16
text · "Sat" bodySmall onSurfaceVariant · 24,999 18×14
heading · "1 week before" bodyMedium onSurfaceVariant · 92,978 87×16
checkbox [on] · "Confirm the movers" labelLarge onSurface | "10 m" bodySmall onSurface · icon check_box(filled) primary · border 1 outlineVariant, r12 · 92,1004 274×56
checkbox [on] · "Refill medicine" labelLarge onSurface | "15 m" bodySmall onSurface · icon check_box(filled) primary · border 1 outlineVariant, r12 · 92,1064 274×56
text · "Jan 25" labelMedium onSurface · 24,1144 36×16
text · "Mon" bodySmall onSurfaceVariant · 24,1165 24×14
heading · "5 days before" bodyMedium onSurfaceVariant · 92,1144 84×16
checkbox [on] · "Pack a first-night bag" labelLarge onSurface | "30 m" bodySmall onSurface · icon check_box(filled) primary · border 1 outlineVariant, r12 · 92,1170 274×56
text · "Jan 27" labelMedium onSurface · 24,1250 36×16
text · "Wed" bodySmall onSurfaceVariant · 24,1271 24×14
heading · "3 days before" bodyMedium onSurfaceVariant · 92,1250 84×16
checkbox [on] · "Pack the kitchen" labelLarge onSurface | "2 h" bodySmall onSurface · icon check_box(filled) primary · border 1 outlineVariant, r12 · 92,1276 274×56
text · "Jan 28" labelMedium onSurface · 24,1356 36×16
text · "Thu" bodySmall onSurfaceVariant · 24,1377 20×14
heading · "2 days before" bodyMedium onSurfaceVariant · 92,1356 84×16
checkbox [on] · "Empty and defrost the freezer" labelLarge onSurface | "30 m" bodySmall onSurface · icon check_box(filled) primary · border 1 outlineVariant, r12 · 92,1382 274×56
button · "Add 14 tasks" labelLarge white · fill primary, r24 · 24,756 342×48
```

## Pick the date
Board `ReadyLists-Date.dc.html`, state `date` of `ReadyLists` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,284 390×560
  heading · "Moving day" headlineSmall onSurface · 24,322 122×28
  text · "Sat, Jan 30, in 5 weeks" bodyMedium onSurfaceVariant · 24,358 141×16
  text · "January 2027" labelLarge onSurface · 32,404 86×16
  button · icon chevron_left onSurfaceVariant · says "Earlier month" · 274,388 48×48
  button · icon chevron_right onSurfaceVariant · says "Later month" · 322,388 48×48
  text · "S" bodyMedium onSurfaceVariant · 41,442 8×20
  text · "M" bodyMedium onSurfaceVariant · 89,442 12×20
  text · "T" bodyMedium onSurfaceVariant · 141,442 8×20
  text · "W" bodyMedium onSurfaceVariant · 189,442 12×20
  text · "T" bodyMedium onSurfaceVariant · 241,442 8×20
  text · "F" bodyMedium onSurfaceVariant · 291,442 8×20
  text · "S" bodyMedium onSurfaceVariant · 341,442 8×20
  5 × button 50×44, r0 · fills empty ×5 · from 20,468 to 220,468
  button · "1" bodyLarge onSurface · says "Fri, Jan 1" · 270,468 50×44
  button · "2" bodyLarge onSurface · says "Sat, Jan 2" · 320,468 50×44
  button · "3" bodyLarge onSurface · says "Sun, Jan 3" · 20,512 50×44
  button · "4" bodyLarge onSurface · says "Mon, Jan 4" · 70,512 50×44
  button · "5" bodyLarge onSurface · says "Tue, Jan 5" · 120,512 50×44
  button · "6" bodyLarge onSurface · says "Wed, Jan 6" · 170,512 50×44
  button · "7" bodyLarge onSurface · says "Thu, Jan 7" · 220,512 50×44
  button · "8" bodyLarge onSurface · says "Fri, Jan 8" · 270,512 50×44
  button · "9" bodyLarge onSurface · says "Sat, Jan 9" · 320,512 50×44
  button · "10" bodyLarge onSurface · says "Sun, Jan 10" · 20,556 50×44
  button · "11" bodyLarge onSurface · says "Mon, Jan 11" · 70,556 50×44
  button · "12" bodyLarge onSurface · says "Tue, Jan 12" · 120,556 50×44
  button · "13" bodyLarge onSurface · says "Wed, Jan 13" · 170,556 50×44
  button · "14" bodyLarge onSurface · says "Thu, Jan 14" · 220,556 50×44
  button · "15" bodyLarge onSurface · says "Fri, Jan 15" · 270,556 50×44
  button · "16" bodyLarge onSurface · says "Sat, Jan 16" · 320,556 50×44
  button · "17" bodyLarge onSurface · says "Sun, Jan 17" · 20,600 50×44
  button · "18" bodyLarge onSurface · says "Mon, Jan 18" · 70,600 50×44
  button · "19" bodyLarge onSurface · says "Tue, Jan 19" · 120,600 50×44
  button · "20" bodyLarge onSurface · says "Wed, Jan 20" · 170,600 50×44
  button · "21" bodyLarge onSurface · says "Thu, Jan 21" · 220,600 50×44
  button · "22" bodyLarge onSurface · says "Fri, Jan 22" · 270,600 50×44
  button · "23" bodyLarge onSurface · says "Sat, Jan 23" · 320,600 50×44
  button · "24" bodyLarge onSurface · says "Sun, Jan 24" · 20,644 50×44
  button · "25" bodyLarge onSurface · says "Mon, Jan 25" · 70,644 50×44
  button · "26" bodyLarge onSurface · says "Tue, Jan 26" · 120,644 50×44
  button · "27" bodyLarge onSurface · says "Wed, Jan 27" · 170,644 50×44
  button · "28" bodyLarge onSurface · says "Thu, Jan 28" · 220,644 50×44
  button · "29" bodyLarge onSurface · says "Fri, Jan 29" · 270,644 50×44
  button · "30" bodyLarge white · says "Sat, Jan 30" · fill primary, r20, drawn 40×40 · 320,644 50×44
  button · "31" bodyLarge onSurface · says "Sun, Jan 31" · 20,688 50×44
  button · "Done" labelLarge white · fill primary, r24 · 24,748 342×48
  box · fill onSurface, r2 · 141,830 108×4
```

## Only some tasks
Board `ReadyLists-Some.dc.html`, state `some` of `ReadyLists`

```text
Like "One list", with these changes
+ button · "Select all" labelLarge primary · 297,32 81×48
+ text · "11 tasks, 6 h 55 m. 2 should start now." bodyLarge onSurfaceVariant · 24,158 273×19
+ checkbox · "Book internet for the new place" labelLarge onSurfaceVariant | "20 m" bodySmall onSurfaceVariant · icon check_box_outline_blank onSurfaceVariant · border 1 outlineVariant, r12 · 92,354 274×56
+ checkbox · "Order boxes and tape" labelLarge onSurfaceVariant | "15 m" bodySmall onSurfaceVariant · icon check_box_outline_blank onSurfaceVariant · border 1 outlineVariant, r12 · 92,566 274×56
+ checkbox · "Pack things you rarely use" labelLarge onSurfaceVariant | "2 h" bodySmall onSurfaceVariant · icon check_box_outline_blank onSurfaceVariant · border 1 outlineVariant, r12 · 92,898 274×56
+ button · "Add 11 tasks" labelLarge white · fill primary, r24 · 24,756 342×48
- button · "Clear all"
- text · "14 tasks, 9 h 30 m. 3 should start now."
- checkbox [on] · "Book internet for the new place" | "20 m" · icon check_box(filled)
- checkbox [on] · "Order boxes and tape" | "15 m" · icon check_box(filled)
- checkbox [on] · "Pack things you rarely use" | "2 h" · icon check_box(filled)
- button · "Add 14 tasks"
```

## The date is close
Board `ReadyLists-Soon.dc.html`, state `soon` of `ReadyLists`

```text
Like "One list", with these changes
+ heading · "Sat, Jan 9, 2027" headlineMedium onSurface · 24,117 198×33
+ text · "14 tasks, 9 h 30 m. 9 should start now." bodyLarge onSurfaceVariant · 24,158 273×19
+ text · "Jan 4" labelMedium onSurface · 24,960 30×16
+ text · "Jan 6" labelMedium onSurface · 24,1066 30×16
+ text · "Jan 7" labelMedium onSurface · 24,1172 30×16
- heading · "Sat, Jan 30, 2027"
- text · "14 tasks, 9 h 30 m. 3 should start now."
- text · "Dec 31"
- heading · "30 days before"
- heading · "4 weeks before"
- text · "Jan 9"
- heading · "3 weeks before"
- text · "Jan 16"
- heading · "2 weeks before"
- text · "Jan 23"
- text · "Jan 25"
- text · "Jan 27"
- text · "Jan 28"
```

## Tax time
Board `ReadyLists-Tax.dc.html`, state `tax` of `ReadyLists`

```text
button · icon arrow_back onSurface · says "Back" · 4,32 48×48
text · "Tax time" titleLarge onSurface · 56,43 84×25
button · "Clear all" labelLarge primary · 303,32 75×48
text · "Filing deadline" labelLarge onSurfaceVariant · 24,98 91×16
heading · "Thu, Apr 15, 2027" headlineMedium onSurface · 24,117 217×33
button · "Change" labelLarge onTertiaryContainer · icon edit_calendar onTertiaryContainer · fill tertiaryContainer, r20 · 258,112 108×40
text · "9 tasks, 5 h 20 m. Dates count back from here." bodyLarge onSurfaceVariant · 24,158 329×19
text · "Feb 14" labelMedium onSurface · 24,208 36×16
text · "Sun" bodySmall onSurfaceVariant · 24,229 20×14
heading · "60 days before" bodyMedium onSurfaceVariant · 92,208 92×16
checkbox [on] · "Collect W-2 and 1099 forms" labelLarge onSurface | "30 m" bodySmall onSurface · icon check_box(filled) primary · border 1 outlineVariant, r12 · 92,234 274×56
text · "Mar 1" labelMedium onSurface · 24,314 31×16
text · "Mon" bodySmall onSurfaceVariant · 24,335 24×14
heading · "45 days before" bodyMedium onSurfaceVariant · 92,314 92×16
checkbox [on] · "Gather receipts and donations" labelLarge onSurface | "1 h" bodySmall onSurface · icon check_box(filled) primary · border 1 outlineVariant, r12 · 92,340 274×56
checkbox [on] · "Find last year’s return" labelLarge onSurface | "15 m" bodySmall onSurface · icon check_box(filled) primary · border 1 outlineVariant, r12 · 92,400 274×56
text · "Mar 6" labelMedium onSurface · 24,480 31×16
text · "Sat" bodySmall onSurfaceVariant · 24,501 18×14
heading · "40 days before" bodyMedium onSurfaceVariant · 92,480 92×16
checkbox [on] · "Pick how you will file" labelLarge onSurface | "30 m" bodySmall onSurface · icon check_box(filled) primary · border 1 outlineVariant, r12 · 92,506 274×56
text · "Mar 25" labelMedium onSurface · 24,586 38×16
text · "Thu" bodySmall onSurfaceVariant · 24,607 20×14
heading · "3 weeks before" bodyMedium onSurfaceVariant · 92,586 95×16
checkbox [on] · "Fill in the return" labelLarge onSurface | "2 h" bodySmall onSurface · icon check_box(filled) primary · border 1 outlineVariant, r12 · 92,612 274×56
text · "Apr 1" labelMedium onSurface · 24,692 29×16
text · "Thu" bodySmall onSurfaceVariant · 24,713 20×14
heading · "2 weeks before" bodyMedium onSurfaceVariant · 92,692 95×16
checkbox [on] · "Check bank details for the refund" labelLarge onSurface | "10 m" bodySmall onSurface · icon check_box(filled) primary · border 1 outlineVariant, r12 · 92,718 274×56
text · "Apr 5" labelMedium onSurface · 24,798 29×16
text · "Mon" bodySmall onSurfaceVariant · 24,819 24×14
heading · "10 days before" bodyMedium onSurfaceVariant · 92,798 92×16
checkbox [on] · "File the return" labelLarge onSurface | "30 m" bodySmall onSurface · icon check_box(filled) primary · border 1 outlineVariant, r12 · 92,824 274×56
text · "Apr 12" labelMedium onSurface · 24,904 35×16
text · "Mon" bodySmall onSurfaceVariant · 24,925 24×14
heading · "3 days before" bodyMedium onSurfaceVariant · 92,904 84×16
checkbox [on] · "Pay what you owe" labelLarge onSurface | "15 m" bodySmall onSurface · icon check_box(filled) primary · border 1 outlineVariant, r12 · 92,930 274×56
text · "Apr 15" labelMedium onSurface · 24,1010 35×16
text · "Thu" bodySmall onSurfaceVariant · 24,1031 20×14
heading · "On the day" bodyMedium onSurfaceVariant · 92,1010 66×16
checkbox [on] · "Save a copy" labelLarge onSurface | "10 m" bodySmall onSurface · icon check_box(filled) primary · border 1 outlineVariant, r12 · 92,1036 274×56
button · "Add 9 tasks" labelLarge white · fill primary, r24 · 24,756 342×48
```

## Added
Board `ReadyLists-Added.dc.html`, state `added` of `ReadyLists`

```text
Like "All lists", with these changes
+ status · fill inverseSurface, r4 · 24,756 342×48
+   text · "14 tasks added to Waiting" bodyMedium inverseOnSurface · 40,772 161×16
+   button · "Undo" labelLarge inversePrimary · 309,756 49×48
```

## Your own list
Board `ReadyLists-Own.dc.html`, state `own` of `ReadyLists` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,380 390×464
  heading · "Your own list" headlineSmall onSurface · 24,418 138×28
  text · "Use it again any time. Add 15m or 1h to set the length." bodyMedium onSurfaceVariant · 24,454 336×16
  label · "Name" bodySmall onSurfaceVariant · border 1 outline, r4, drawn 342×56 · 24,492 342×56
    text field · value "Camping weekend" · border 1 outline, r4 · 24,492 342×56
  label · "Tasks" bodySmall onSurfaceVariant · border 1 outline, r4, drawn 342×168 · 24,564 342×168
    text field · "Book the site 20m Check the tent 30m Buy gas for the stove Pack the cooler 45m" bodyLarge onSurface · value "Book the site 20m ⏎ Check the tent 30m ⏎ Buy gas for the stove ⏎ Pack the cooler 45m" · hint "One task per line" · border 1 outline, r4 · 24,564 342×168
  button · "Save 4 tasks" labelLarge white · fill primary, r24 · 24,748 342×48
  box · fill onSurface, r2 · 141,830 108×4
```

## Own list saved
Board `ReadyLists-Mine.dc.html`, state `mine` of `ReadyLists`

```text
Like "All lists", with these changes
+ button · "Camping weekend" bodyLarge onSurface | "4 tasks" bodyMedium onSurfaceVariant · icon list_alt onSurfaceVariant · 0,764 330×56
+ button · icon more_vert onSurfaceVariant · says "Options for Camping weekend" · 330,768 48×48
```

## Your list: edit or delete
Board `ReadyLists-OwnOptions.dc.html`, state `ownOpt` of `ReadyLists` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,576 390×268
  heading · "Camping weekend" headlineSmall onSurface · 24,614 197×28
  text · "4 tasks" bodyMedium onSurfaceVariant · 24,650 45×16
  menuitem · "Edit" bodyLarge onSurface · icon edit onSurfaceVariant · 0,680 390×56
  menuitem · "Delete" bodyLarge onSurface | "Tasks you added stay" bodyMedium onSurfaceVariant · icon delete onSurfaceVariant · 0,736 390×60
  box · fill onSurface, r2 · 141,830 108×4
```
