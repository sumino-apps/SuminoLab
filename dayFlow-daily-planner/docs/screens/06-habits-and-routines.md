# Screen reference 06: Habits

> Made by a script from the finished boards. Behavior, logic and rules: `../features/06-habits-and-routines.md`. How to read these lines: `README.md` in this folder.

## Habits
Board `HabitHome.dc.html`

```text
button · icon arrow_back onSurface · says "Back to Today" · 4,32 48×48
text · "Habits" titleLarge onSurface · 56,42 322×28
heading · "3 left today" headlineMedium onSurface · 24,97 139×33
text · "Walk is next, after Lunch." bodyLarge onSurfaceVariant · 24,138 177×19
heading · "Routines" titleMedium onSurface · 24,188 305×24
button · "Add" labelLarge primary · 329,176 49×48
text · "7:30 AM" bodySmall onSurfaceVariant · 24,239 51×14
box · border 1 outlineVariant, r12 · 92,224 274×56
  button · "Morning" labelLarge onSurfaceVariant | "Done in 36 m" bodySmall onSurfaceVariant · says "Open Morning" · 93,225 216×54
  icon · icon check_circle onSurfaceVariant · 325,240 24×24
text · "9:30 PM" bodySmall onSurfaceVariant · 24,299 51×14
box · fill primaryContainer, r12 · 92,284 274×56
  button · "Evening" labelLarge onPrimaryContainer | "3 steps, 25 m" bodySmall onPrimaryContainer · says "Open Evening" · 93,285 216×54
  button · icon play_arrow(filled) primary · says "Start Evening" · fill white, r16, drawn 32×32 · 309,285 56×54
heading · "Habits" titleMedium onSurface · 24,368 305×24
button · "Add" labelLarge primary · 329,356 49×48
text · "S" labelMedium onSurfaceVariant · 43,405 7×14
text · "M" labelMedium onSurfaceVariant · 91,405 10×14
text · "T" labelMedium primary · 142,405 7×14
text · "W" labelMedium onSurfaceVariant · 190,405 11×14
text · "T" labelMedium onSurfaceVariant · 241,405 7×14
text · "F" labelMedium onSurfaceVariant · 291,405 7×14
text · "S" labelMedium onSurfaceVariant · 340,405 7×14
button · "Walk" titleMedium onSurface | "After Lunch · 1 of 5 this week" bodyMedium onSurfaceVariant · says "Walk, details" · 24,424 296×56
button · icon radio_button_unchecked onSurface · says "Mark Walk done" · 328,428 48×48
button · says "Sun, Dec 27, not planned" · 24,480 45×32
button [on] · icon check onPrimaryContainer · says "Mon, Dec 28, done" · fill primaryContainer, r8 · 73,480 45×32
5 × button 45×32, r8 · fills border primary ×1, border outlineVariant ×3, empty ×1 · from 123,480 to 321,480
button · "Drink water" titleMedium onSurface | "3 of 8 today · 1 of 7 this week" bodyMedium onSurfaceVariant · says "Drink water, details" · 24,528 296×56
button · icon add_circle onSurface · says "One more, Drink water" · 328,532 48×48
button · says "Sun, Dec 27, 0 of 8" · fill surfaceContainer, r8 · 24,584 45×32
button [on] · icon check onPrimaryContainer · says "Mon, Dec 28, done" · fill primaryContainer, r8 · 73,584 45×32
5 × button 45×32, r8 · fills border primary ×1, border outlineVariant ×4 · from 123,584 to 321,584
button · "Read" titleMedium onSurface | "Evening · 1 of 7 this week" bodyMedium onSurfaceVariant · says "Read, details" · 24,632 296×56
button · icon radio_button_unchecked onSurface · says "Mark Read done" · 328,636 48×48
button [on] · icon check onPrimaryContainer · says "Sun, Dec 27, done" · fill primaryContainer, r8 · 24,688 45×32
6 × button 45×32, r8 · fills surfaceContainer ×1, border primary ×1, border outlineVariant ×4 · from 73,688 to 321,688
button · "Stretch" titleMedium onSurface | "Morning · 1 of 3 this week" bodyMedium onSurfaceVariant · says "Stretch, details" · 24,736 352×56
button · says "Sun, Dec 27, not planned" · 24,792 45×32
button [on] · icon check onPrimaryContainer · says "Mon, Dec 28, done" · fill primaryContainer, r8 · 73,792 45×32
5 × button 45×32, r8 · fills empty ×3, border outlineVariant ×2 · from 123,792 to 321,792
```

## All done
Board `HabitHome-Done.dc.html`, state `all` of `HabitHome`

```text
Like "Habits", with these changes
+ heading · "All done today" headlineMedium onSurface · 24,97 177×33
+ text · "Your evening routine is at 9:30 PM." bodyLarge onSurfaceVariant · 24,138 246×19
+ button · "Walk" titleMedium onSurface | "After Lunch · 2 of 5 this week" bodyMedium onSurfaceVariant · says "Walk, details" · 24,424 296×56
+ button [on] · icon check_circle(filled) primary · says "Mark Walk not done" · 328,428 48×48
+ button [on] · icon check white · says "Tue, Dec 29, done" · fill primary, r8 · 123,480 45×32
+ button · "Drink water" titleMedium onSurface | "8 of 8 today · 2 of 7 this week" bodyMedium onSurfaceVariant · says "Drink water, details" · 24,528 296×56
+ button [on] · icon check_circle(filled) primary · says "Mark Drink water not done" · 328,532 48×48
+ button [on] · icon check white · says "Tue, Dec 29, done" · fill primary, r8 · 123,584 45×32
+ button · "Read" titleMedium onSurface | "Evening · 2 of 7 this week" bodyMedium onSurfaceVariant · says "Read, details" · 24,632 296×56
+ button [on] · icon check_circle(filled) primary · says "Mark Read not done" · 328,636 48×48
+ button [on] · icon check white · says "Tue, Dec 29, done" · fill primary, r8 · 123,688 45×32
- heading · "3 left today"
- text · "Walk is next, after Lunch."
- button · "Walk" | "After Lunch · 1 of 5 this week" · says "Walk, details"
- button · icon radio_button_unchecked · says "Mark Walk done"
- button · says "Tue, Dec 29, open"
- button · "Drink water" | "3 of 8 today · 1 of 7 this week" · says "Drink water, details"
- button · icon add_circle · says "One more, Drink water"
- button · says "Tue, Dec 29, 3 of 8"
- button · "Read" | "Evening · 1 of 7 this week" · says "Read, details"
- button · icon radio_button_unchecked · says "Mark Read done"
- button · says "Tue, Dec 29, open"
```

## New habit
Board `HabitHome-Add.dc.html`, state `add` of `HabitHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,332 390×512
  heading · "New habit" headlineSmall onSurface · 24,370 107×28
  label · "Name" bodySmall onSurfaceVariant · border 1 outline, r4, drawn 342×56 · 24,420 342×56
    text field · value "Call Mom" · hint "Walk, read, drink water" · border 1 outline, r4 · 24,420 342×56
  text · "When" labelLarge onSurfaceVariant · 0,484 390×28
  button · "Morning" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 86×32 · 24,512 86×48
  button · "Lunch" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 72×32 · 118,512 72×48
  button [on] · "Evening" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 101×32 · 198,512 101×48
  button · "Any" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 58×32 · 307,512 58×48
  button [on] · "S" labelLarge onSecondaryContainer · says "Sunday" · fill secondaryContainer, border 1 secondaryContainer, r20, drawn 40×40 · 21,560 48×48
  button · "M" labelLarge onSurfaceVariant · says "Monday" · border 1 outline, r20, drawn 40×40 · 71,560 48×48
  button · "T" labelLarge onSurfaceVariant · says "Tuesday" · border 1 outline, r20, drawn 40×40 · 121,560 48×48
  button · "W" labelLarge onSurfaceVariant · says "Wednesday" · border 1 outline, r20, drawn 40×40 · 171,560 48×48
  button · "T" labelLarge onSurfaceVariant · says "Thursday" · border 1 outline, r20, drawn 40×40 · 221,560 48×48
  button · "F" labelLarge onSurfaceVariant · says "Friday" · border 1 outline, r20, drawn 40×40 · 271,560 48×48
  button · "S" labelLarge onSurfaceVariant · says "Saturday" · border 1 outline, r20, drawn 40×40 · 321,560 48×48
  text · "Times a day" bodyLarge onSurface · 24,628 170×24
  button · icon remove onSurface · says "Times a day earlier or less" · 194,616 48×48
  text · "Once" labelLarge onSurface · 270,632 32×16
  button · icon add onSurface · says "Times a day later or more" · 330,616 48×48
  switch [on] · "Remind me" bodyLarge onSurface | "At 8:00 PM, if it is still open" bodyMedium onSurfaceVariant · icon notifications onSurfaceVariant · 0,672 390×60
  button · "Add" labelLarge white · fill primary, r24 · 24,748 342×48
  box · fill onSurface, r2 · 141,830 108×4
```

## One habit
Board `HabitHome-One.dc.html`, state `one` of `HabitHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,252 390×592
  heading · "Read" headlineSmall onSurface · 24,290 54×28
  text · "Kept up for 4 weeks. 22 of 27 in the last 4 weeks." bodyMedium onSurfaceVariant · 24,326 304×16
  text · "S" labelMedium onSurfaceVariant · 43,357 7×14
  text · "M" labelMedium onSurfaceVariant · 91,357 10×14
  text · "T" labelMedium primary · 142,357 7×14
  text · "W" labelMedium onSurfaceVariant · 190,357 11×14
  text · "T" labelMedium onSurfaceVariant · 241,357 7×14
  text · "F" labelMedium onSurfaceVariant · 291,357 7×14
  text · "S" labelMedium onSurfaceVariant · 340,357 7×14
  button [on] · "29" labelLarge onPrimaryContainer · says "Sun, Nov 29, done" · fill primaryContainer, r8 · 24,376 45×32
  button [on] · "30" labelLarge onPrimaryContainer · says "Mon, Nov 30, done" · fill primaryContainer, r8 · 73,376 45×32
  button [on] · "1" labelLarge onPrimaryContainer · says "Tue, Dec 1, done" · fill primaryContainer, r8 · 123,376 45×32
  button [on] · "2" labelLarge onPrimaryContainer · says "Wed, Dec 2, done" · fill primaryContainer, r8 · 172,376 45×32
  button [on] · "3" labelLarge onPrimaryContainer · says "Thu, Dec 3, done" · fill primaryContainer, r8 · 222,376 45×32
  button · "4" labelLarge onSurfaceVariant · says "Fri, Dec 4, open" · fill surfaceContainer, r8 · 271,376 45×32
  button [on] · "5" labelLarge onPrimaryContainer · says "Sat, Dec 5, done" · fill primaryContainer, r8 · 321,376 45×32
  button [on] · "6" labelLarge onPrimaryContainer · says "Sun, Dec 6, done" · fill primaryContainer, r8 · 24,412 45×32
  button [on] · "7" labelLarge onPrimaryContainer · says "Mon, Dec 7, done" · fill primaryContainer, r8 · 73,412 45×32
  button [on] · "8" labelLarge onPrimaryContainer · says "Tue, Dec 8, done" · fill primaryContainer, r8 · 123,412 45×32
  button [on] · "9" labelLarge onPrimaryContainer · says "Wed, Dec 9, done" · fill primaryContainer, r8 · 172,412 45×32
  button · "10" labelLarge onSurfaceVariant · says "Thu, Dec 10, open" · fill surfaceContainer, r8 · 222,412 45×32
  button [on] · "11" labelLarge onPrimaryContainer · says "Fri, Dec 11, done" · fill primaryContainer, r8 · 271,412 45×32
  button [on] · "12" labelLarge onPrimaryContainer · says "Sat, Dec 12, done" · fill primaryContainer, r8 · 321,412 45×32
  button [on] · "13" labelLarge onPrimaryContainer · says "Sun, Dec 13, done" · fill primaryContainer, r8 · 24,448 45×32
  button [on] · "14" labelLarge onPrimaryContainer · says "Mon, Dec 14, done" · fill primaryContainer, r8 · 73,448 45×32
  button [on] · "15" labelLarge onPrimaryContainer · says "Tue, Dec 15, done" · fill primaryContainer, r8 · 123,448 45×32
  button · "16" labelLarge onSurfaceVariant · says "Wed, Dec 16, open" · fill surfaceContainer, r8 · 172,448 45×32
  button [on] · "17" labelLarge onPrimaryContainer · says "Thu, Dec 17, done" · fill primaryContainer, r8 · 222,448 45×32
  button [on] · "18" labelLarge onPrimaryContainer · says "Fri, Dec 18, done" · fill primaryContainer, r8 · 271,448 45×32
  button [on] · "19" labelLarge onPrimaryContainer · says "Sat, Dec 19, done" · fill primaryContainer, r8 · 321,448 45×32
  button [on] · "20" labelLarge onPrimaryContainer · says "Sun, Dec 20, done" · fill primaryContainer, r8 · 24,484 45×32
  button [on] · "21" labelLarge onPrimaryContainer · says "Mon, Dec 21, done" · fill primaryContainer, r8 · 73,484 45×32
  button · "22" labelLarge onSurfaceVariant · says "Tue, Dec 22, open" · fill surfaceContainer, r8 · 123,484 45×32
  button [on] · "23" labelLarge onPrimaryContainer · says "Wed, Dec 23, done" · fill primaryContainer, r8 · 172,484 45×32
  button [on] · "24" labelLarge onPrimaryContainer · says "Thu, Dec 24, done" · fill primaryContainer, r8 · 222,484 45×32
  button [on] · "25" labelLarge onPrimaryContainer · says "Fri, Dec 25, done" · fill primaryContainer, r8 · 271,484 45×32
  button [on] · "26" labelLarge onPrimaryContainer · says "Sat, Dec 26, done" · fill primaryContainer, r8 · 321,484 45×32
  button [on] · "27" labelLarge onPrimaryContainer · says "Sun, Dec 27, done" · fill primaryContainer, r8 · 24,520 45×32
  button · "28" labelLarge onSurfaceVariant · says "Mon, Dec 28, open" · fill surfaceContainer, r8 · 73,520 45×32
  button · "29" labelLarge primary · says "Tue, Dec 29, open" · border 2 primary, r8 · 123,520 45×32
  button [disabled] · "30" labelLarge onSurfaceVariant · says "Wed, Dec 30" · border 1 outlineVariant, r8 · 172,520 45×32
  button [disabled] · "31" labelLarge onSurfaceVariant · says "Thu, Dec 31" · border 1 outlineVariant, r8 · 222,520 45×32
  button [disabled] · "1" labelLarge onSurfaceVariant · says "Fri, Jan 1" · border 1 outlineVariant, r8 · 271,520 45×32
  button [disabled] · "2" labelLarge onSurfaceVariant · says "Sat, Jan 2" · border 1 outlineVariant, r8 · 321,520 45×32
  menuitem · "Skip today" bodyLarge onSurface | "It does not count as missed" bodyMedium onSurfaceVariant · icon event_busy onSurfaceVariant · 0,560 390×60
  menuitem · "Edit" bodyLarge onSurface · icon edit onSurfaceVariant · 0,620 390×56
  menuitem · "Delete" bodyLarge onSurface · icon delete onSurfaceVariant · 0,676 390×56
  button · "Done" labelLarge white · fill primary, r24 · 24,748 342×48
  box · fill onSurface, r2 · 141,830 108×4
```

## Skipped today
Board `HabitHome-Skipped.dc.html`, state `skipped` of `HabitHome`

```text
Like "Habits", with these changes
+ heading · "2 left today" headlineMedium onSurface · 24,97 139×33
+ text · "Read is next, this evening." bodyLarge onSurfaceVariant · 24,138 183×19
+ button · "Walk" titleMedium onSurface | "Skipped today" bodyMedium onSurfaceVariant · says "Walk, details" · 24,424 352×56
+ status · fill inverseSurface, r4 · 24,756 342×48
+   text · "Walk is skipped today" bodyMedium inverseOnSurface · 40,772 135×16
+   button · "Undo" labelLarge inversePrimary · 309,756 49×48
- heading · "3 left today"
- text · "Walk is next, after Lunch."
- button · "Walk" | "After Lunch · 1 of 5 this week" · says "Walk, details"
- button · icon radio_button_unchecked · says "Mark Walk done"
```

## Routine
Board `HabitHome-Routine.dc.html`, state `routine` of `HabitHome`

```text
button · icon arrow_back onSurface · says "Back" · 4,32 48×48
text · "Routine" titleLarge onSurface · 56,42 270×28
button · icon edit onSurface · says "Edit the routine" · 330,32 48×48
heading · "Morning" headlineMedium onSurface · 24,97 103×33
text · "7:30 AM, every day." bodyLarge onSurfaceVariant · 24,138 137×19
group · says "Version" · border 1 outline, r20 · 24,184 342×40
  button [on] · "Full, 40 m" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer · 25,185 170×38
  button · "Short, 15 m" labelLarge onSurface · 194,185 170×38
text · "Tap a step to change it." bodyMedium onSurfaceVariant · 24,238 145×16
box · fill primaryContainer, r12 · 24,272 342×56
  button · "Shower" labelLarge onPrimaryContainer | "10 m" bodyMedium onPrimaryContainer · says "Shower, 10 m" · 25,273 340×54
box · fill primaryContainer, r12 · 24,336 342×56
  button · "Get dressed" labelLarge onPrimaryContainer | "5 m" bodyMedium onPrimaryContainer · says "Get dressed, 5 m" · 25,337 340×54
box · fill primaryContainer, r12 · 24,400 342×56
  button · "Breakfast" labelLarge onPrimaryContainer | "15 m" bodyMedium onPrimaryContainer · says "Breakfast, 15 m" · 25,401 340×54
box · fill primaryContainer, r12 · 24,464 342×56
  button · "Clear the kitchen" labelLarge onPrimaryContainer | "5 m" bodyMedium onPrimaryContainer · says "Clear the kitchen, 5 m" · 25,465 340×54
box · fill primaryContainer, r12 · 24,528 342×56
  button · "Pack the bag" labelLarge onPrimaryContainer | "5 m" bodyMedium onPrimaryContainer · says "Pack the bag, 5 m" · 25,529 340×54
button · "Add a step" labelLarge primary · icon add primary · 24,592 127×48
button · "Start, 40 m" labelLarge white · fill primary, r24 · 24,756 342×48
```

## Short version
Board `HabitHome-Short.dc.html`, state `short` of `HabitHome`

```text
Like "Routine", with these changes
+   button · "Full, 40 m" labelLarge onSurface · 25,185 170×38
+   button [on] · "Short, 15 m" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer · 194,185 170×38
+ text · "For days when time is tight. Pick the steps that matter." bodyMedium onSurfaceVariant · 24,238 337×16
+   checkbox [on] · icon check_box(filled) primary · says "Shower in the short version" · 29,273 48×54
+ box · border 1 outlineVariant, r12 · 24,336 342×56
+   checkbox · icon check_box_outline_blank onSurfaceVariant · says "Get dressed in the short version" · 29,337 48×54
+ box · border 1 outlineVariant, r12 · 24,400 342×56
+   checkbox · icon check_box_outline_blank onSurfaceVariant · says "Breakfast in the short version" · 29,401 48×54
+ box · border 1 outlineVariant, r12 · 24,464 342×56
+   checkbox · icon check_box_outline_blank onSurfaceVariant · says "Clear the kitchen in the short version" · 29,465 48×54
+   checkbox [on] · icon check_box(filled) primary · says "Pack the bag in the short version" · 29,529 48×54
+ button · "Start short, 15 m" labelLarge white · fill primary, r24 · 24,756 342×48
- button [on] · "Full, 40 m" · icon check
- button · "Short, 15 m"
- text · "Tap a step to change it."
- button · "Start, 40 m"
```

## Change a step
Board `HabitHome-Step.dc.html`, state `step` of `HabitHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,404 390×440
  heading · "Step" headlineSmall onSurface · 24,442 48×28
  label · "Name" bodySmall onSurfaceVariant · border 1 outline, r4, drawn 342×56 · 24,492 342×56
    text field · value "Breakfast" · hint "Shower" · border 1 outline, r4 · 24,492 342×56
  text · "Length" bodyLarge onSurface · 24,576 170×24
  button · icon remove onSurface · says "Length earlier or less" · 194,564 48×48
  text · "15 m" labelLarge onSurface · 270,580 32×16
  button · icon add onSurface · says "Length later or more" · 330,564 48×48
  menuitem · "Move up" bodyLarge onSurface · icon arrow_upward onSurfaceVariant · 0,620 390×56
  menuitem · "Move down" bodyLarge onSurface · icon arrow_downward onSurfaceVariant · 0,676 390×56
  button · "Remove" labelLarge primary · border 1 outline, r24 · 24,748 168×48
  button · "Save" labelLarge white · fill primary, r24 · 200,748 166×48
  box · fill onSurface, r2 · 141,830 108×4
```

## New routine
Board `HabitHome-NewRoutine.dc.html`, state `newr` of `HabitHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,408 390×436
  heading · "New routine" headlineSmall onSurface · 24,446 128×28
  label · "Name" bodySmall onSurfaceVariant · border 1 outline, r4, drawn 342×56 · 24,496 342×56
    text field · value "After work" · hint "Morning" · border 1 outline, r4 · 24,496 342×56
  text · "Starts at" bodyLarge onSurface · 24,580 170×24
  button · icon remove onSurface · says "Starts at earlier or less" · 194,568 48×48
  text · "6:00 PM" labelLarge onSurface · 260,584 52×16
  button · icon add onSurface · says "Starts at later or more" · 330,568 48×48
  button · "S" labelLarge onSurfaceVariant · says "Sunday" · border 1 outline, r20, drawn 40×40 · 21,624 48×48
  button [on] · "M" labelLarge onSecondaryContainer · says "Monday" · fill secondaryContainer, border 1 secondaryContainer, r20, drawn 40×40 · 71,624 48×48
  button [on] · "T" labelLarge onSecondaryContainer · says "Tuesday" · fill secondaryContainer, border 1 secondaryContainer, r20, drawn 40×40 · 121,624 48×48
  button [on] · "W" labelLarge onSecondaryContainer · says "Wednesday" · fill secondaryContainer, border 1 secondaryContainer, r20, drawn 40×40 · 171,624 48×48
  button [on] · "T" labelLarge onSecondaryContainer · says "Thursday" · fill secondaryContainer, border 1 secondaryContainer, r20, drawn 40×40 · 221,624 48×48
  button [on] · "F" labelLarge onSecondaryContainer · says "Friday" · fill secondaryContainer, border 1 secondaryContainer, r20, drawn 40×40 · 271,624 48×48
  button · "S" labelLarge onSurfaceVariant · says "Saturday" · border 1 outline, r20, drawn 40×40 · 321,624 48×48
  switch [on] · "Remind me" bodyLarge onSurface | "At 6:00 PM" bodyMedium onSurfaceVariant · icon notifications onSurfaceVariant · 0,672 390×60
  button · "Add steps" labelLarge white · fill primary, r24 · 24,748 342×48
  box · fill onSurface, r2 · 141,830 108×4
```

## Nothing yet
Board `HabitHome-Empty.dc.html`, state `empty` of `HabitHome`

```text
button · icon arrow_back onSurface · says "Back to Today" · 4,32 48×48
text · "Habits" titleLarge onSurface · 56,42 322×28
heading · "Small things, every day" headlineMedium onSurface · 24,97 283×33
text · "One missed day never sets you back to zero." bodyLarge onSurfaceVariant · 24,138 315×19
heading · "Routines" titleMedium onSurface · 24,188 305×24
button · "Add" labelLarge primary · 329,176 49×48
text · "A few steps in a row, such as getting ready." bodyMedium onSurfaceVariant · 24,224 342×20
heading · "Habits" titleMedium onSurface · 24,272 354×24
text · "Start with one small thing." bodyMedium onSurfaceVariant · 24,308 342×20
button · "Walk" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 65×32 · 24,336 65×48
button · "Drink water" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 105×32 · 97,336 105×48
button · "Read" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 66×32 · 210,336 66×48
button · "Stretch" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 79×32 · 284,336 79×48
button · "Your own" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 92×32 · 24,384 92×48
```

## Routine running
Board `HabitHome-Run.dc.html`, state `run` of `HabitHome`

```text
button · icon keyboard_arrow_down onSurface · says "Back to Habits" · 4,32 48×48
text · "Get dressed" titleMedium onSurfaceVariant · 24,98 86×19
heading · "3 m left" displayMedium onSurface · 24,123 152×53
button · "Make it short" labelLarge onSecondaryContainer · fill secondaryContainer, r20, drawn 115×40 · 251,126 115×48
text · "Ends 8:11 AM, 49 m before work" bodyLarge onSurfaceVariant · 24,180 230×24
box · border 1 outlineVariant, r12 · 92,228 274×110
  icon · icon check onSurfaceVariant · 109,241 20×20
  text · "Shower, 11 m" labelLarge onSurfaceVariant · 137,241 84×20
box · border 1 outlineVariant, r12 · 92,342 274×71
box · fill inversePrimary · 92,370 274×43
  text · "Get dressed" labelLarge onPrimaryContainer · 109,382 75×20
box · fill primaryContainer, r12 · 92,417 274×149
  text · "Breakfast, 15 m" labelLarge onPrimaryContainer · 109,430 99×20
box · fill primaryContainer, r12 · 92,570 274×71
  text · "Clear the kitchen, 5 m" labelLarge onPrimaryContainer · 109,583 136×20
box · fill primaryContainer, r12 · 92,645 274×71
  text · "Pack the bag, 5 m" labelLarge onPrimaryContainer · 109,658 112×20
text · "7:43 AM" bodySmall primary · 24,363 51×14
text · "7:30 AM" bodySmall onSurfaceVariant · 24,229 51×14
text · "8:11 AM" bodySmall onSurfaceVariant · 24,701 51×14
box · fill primary · 86,369 280×2
  box · fill primary, r5 · 86,365 10×10
button · "Skip" labelLarge primary · border 1 outline, r24 · 24,756 168×48
button · "Next" labelLarge white · fill primary, r24 · 200,756 166×48
```

## Habits, while a routine runs
Board `HabitHome-Minimized.dc.html`, state `back` of `HabitHome`

```text
Like "Habits", with these changes
+ text · "Now" bodySmall onSurfaceVariant · 24,239 22×14
+ box · fill primary, r12 · 92,224 274×56
+   button · "Morning" labelLarge white | "Get dressed, step 2 of 5" bodySmall white · says "Open Morning" · 93,225 216×54
+   button · icon play_arrow(filled) primary · says "Start Morning" · fill white, r16, drawn 32×32 · 309,225 56×54
- text · "7:30 AM"
- box
- button · "Morning" | "Done in 36 m" · says "Open Morning"
- icon · icon check_circle
```

## Running late
Board `HabitHome-Late.dc.html`, state `late` of `HabitHome`

```text
Like "Routine running", with these changes
+ text · "Ends 9:06 AM" bodyLarge onSurfaceVariant · 24,180 98×24
+ box · fill tertiaryContainer, r12 · 130,180 97×24
+   text · "6 m into work" labelMedium onTertiaryContainer · 142,184 73×16
+ text · "8:38 AM" bodySmall primary · 24,363 51×14
+ text · "8:25 AM" bodySmall onSurfaceVariant · 24,229 51×14
+ text · "9:06 AM" bodySmall onSurfaceVariant · 24,701 51×14
- text · "Ends 8:11 AM, 49 m before work"
- text · "7:43 AM"
- text · "7:30 AM"
- text · "8:11 AM"
```

## Made short
Board `HabitHome-MadeShort.dc.html`, state `tight` of `HabitHome`

```text
Like "Running late", with these changes
+ text · "Ends 8:46 AM, 14 m before work" bodyLarge onSurfaceVariant · 24,180 230×24
+ text · "8:46 AM" bodySmall onSurfaceVariant · 24,701 51×14
+ status · fill inverseSurface, r4 · 24,684 342×48
+   text · "2 steps left out" bodyMedium inverseOnSurface · 40,700 93×16
+   button · "Undo" labelLarge inversePrimary · 309,684 49×48
- button · "Make it short"
- text · "Ends 9:06 AM"
- box
- text · "6 m into work"
- text · "Breakfast, 15 m"
- text · "Clear the kitchen, 5 m"
- text · "9:06 AM"
```

## Routine done
Board `HabitHome-RunDone.dc.html`, state `end` of `HabitHome`

```text
text · "Routine" titleLarge onSurface · 4,42 374×28
heading · "Morning done" headlineMedium onSurface · 24,97 172×33
text · "5 steps in 36 m, 4 m less than planned." bodyLarge onSurfaceVariant · 24,138 276×19
text · "Shower" bodyLarge onSurface · 24,184 53×19
text · "Planned 10 m" bodyMedium onSurfaceVariant · 24,208 86×16
text · "11 m" labelLarge onSurfaceVariant · 334,196 32×16
text · "Get dressed" bodyLarge onSurface · 24,240 85×19
text · "Planned 5 m" bodyMedium onSurfaceVariant · 24,264 78×16
text · "4 m" labelLarge onSurfaceVariant · 342,252 24×16
text · "Breakfast" bodyLarge onSurface · 24,296 68×19
text · "Planned 15 m" bodyMedium onSurfaceVariant · 24,320 86×16
text · "12 m" labelLarge onSurfaceVariant · 334,308 32×16
text · "Clear the kitchen" bodyLarge onSurface · 24,352 119×19
text · "Planned 5 m" bodyMedium onSurfaceVariant · 24,376 78×16
text · "5 m" labelLarge onSurfaceVariant · 342,364 24×16
text · "Pack the bag" bodyLarge onSurface · 24,408 92×19
text · "Planned 5 m" bodyMedium onSurfaceVariant · 24,432 78×16
text · "4 m" labelLarge onSurfaceVariant · 342,420 24×16
button · "Undo" labelLarge primary · border 1 outline, r24 · 24,756 168×48
button · "Done" labelLarge white · fill primary, r24 · 200,756 166×48
```
