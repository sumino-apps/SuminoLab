# Screen reference 04: Morning and evening

> Made by a script from the finished boards. Behavior, logic and rules: `../features/04-morning-and-evening.md`. How to read these lines: `README.md` in this folder.

## Morning notification
Board `DayCheckNote.dc.html`

```text
text · "8:00" displayMedium onSurface · 24,63 87×53
text · "Tue, Dec 29" bodyLarge onSurfaceVariant · 24,116 342×24
box · fill surface, r28 · 12,164 366×148
  box · fill primary, r12 · 28,180 24×24
    icon · icon wb_sunny white · 32,184 16×16
  text · "Morning · now" bodySmall onSurfaceVariant · 60,185 76×14
  text · "Today fits, 2 h free" titleMedium onSurface · 28,214 132×19
  text · "First is Reply to emails at 9:00 AM." bodyMedium onSurfaceVariant · 28,238 215×16
  button · "See the day" labelLarge primary · 16,260 97×48
```

## Evening notification
Board `DayCheckNote-Evening.dc.html`, state `pm` of `DayCheckNote`

```text
text · "8:30" displayMedium onSurface · 24,63 87×53
text · "Tue, Dec 29" bodyLarge onSurfaceVariant · 24,116 342×24
box · fill surface, r28 · 12,164 366×148
  box · fill primary, r12 · 28,180 24×24
    icon · icon dark_mode white · 32,184 16×16
  text · "Evening · now" bodySmall onSurfaceVariant · 60,185 73×14
  text · "2 tasks are left" titleMedium onSurface · 28,214 106×19
  text · "There is room for both tomorrow." bodyMedium onSurfaceVariant · 28,238 206×16
  button · "Move them" labelLarge primary · 16,260 94×48
  button · "Take a look" labelLarge primary · 110,260 95×48
```

## After Move them
Board `DayCheckNote-Moved.dc.html`, state `moved` of `DayCheckNote`

```text
Like "Evening notification", with these changes
+   text · "2 tasks moved to tomorrow" titleMedium onSurface · 28,214 196×19
+   text · "First tomorrow is Weekly standup at 9:00 AM." bodyMedium onSurfaceVariant · 28,238 282×16
+   button · "Undo" labelLarge primary · 16,260 57×48
- text · "2 tasks are left"
- text · "There is room for both tomorrow."
- button · "Move them"
```

## Morning
Board `DayCheck.dc.html`

```text
text · "Good morning" titleLarge onSurface · 24,43 139×25
button · icon tune onSurface · says "Morning and evening options" · 330,32 48×48
heading · "Today fits" headlineMedium onSurface · 24,97 121×33
text · "6 tasks, 2 h free." bodyLarge onSurfaceVariant · 24,138 116×19
heading · "How is your energy?" titleMedium onSurface · 24,188 354×24
group · says "How is your energy?" · border 1 outline, r20 · 24,224 342×40
  button · "Low" labelLarge onSurface · 25,225 113×38
  button [on] · "Normal" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer · 138,225 114×38
  button · "High" labelLarge onSurface · 251,225 114×38
text · "In the order you planned." bodyMedium onSurfaceVariant · 24,274 153×16
text · "9:00 AM" bodySmall onSurfaceVariant · 24,311 51×14
text · "9:30 AM" bodySmall onSurfaceVariant · 24,333 51×14
text · "10:00 AM" bodySmall onSurfaceVariant · 24,355 58×14
text · "11:00 AM" bodySmall onSurfaceVariant · 24,392 58×14
text · "11:15 AM" bodySmall onSurfaceVariant · 24,431 58×14
text · "1:00 PM" bodySmall onSurfaceVariant · 24,486 51×14
text · "2:00 PM" bodySmall onSurfaceVariant · 24,524 51×14
text · "3:00 PM" bodySmall onSurfaceVariant · 24,558 51×14
text · "4:00 PM" bodySmall onSurfaceVariant · 24,599 51×14
box · fill primaryContainer, r8 · 92,308 274×20
  text · "Reply to emails" labelMedium onPrimaryContainer · 105,311 82×14
  text · "30 m" bodySmall onPrimaryContainer · 326,311 27×14
box · fill primaryContainer, r8 · 92,330 274×20
  text · "Plan the week" labelMedium onPrimaryContainer · 105,333 75×14
  text · "30 m" bodySmall onPrimaryContainer · 326,333 27×14
box · fill tertiaryContainer, r8 · 92,352 274×20
  text · "Team call" labelMedium onTertiaryContainer · 105,355 52×14
  text · "30 m" bodySmall onTertiaryContainer · 326,355 27×14
box · fill primaryContainer, r8 · 92,389 274×20
  text · "Call the bank" labelMedium onPrimaryContainer · 105,392 70×14
  text · "15 m" bodySmall onPrimaryContainer · 326,392 27×14
box · fill primaryContainer, r8 · 92,411 274×54
  text · "Write project report" labelMedium onPrimaryContainer · 105,431 104×14
  text · "1 h 30 m" bodySmall onPrimaryContainer · 307,431 46×14
box · fill surfaceContainerHighest, r8 · 92,475 274×36
  text · "Lunch" labelMedium onSurface · 105,486 33×14
  text · "1 h" bodySmall onSurface · 337,486 16×14
box · fill tertiaryContainer, r8 · 92,513 274×36
  text · "Doctor visit" labelMedium onTertiaryContainer · 105,524 61×14
  text · "1 h" bodySmall onTertiaryContainer · 337,524 16×14
box · fill primaryContainer, r8 · 92,551 274×27
  text · "Buy groceries" labelMedium onPrimaryContainer · 105,558 73×14
  text · "45 m" bodySmall onPrimaryContainer · 326,558 27×14
box · fill primaryContainer, r8 · 92,588 274×36
  text · "Gym" labelMedium onPrimaryContainer · 105,599 25×14
  text · "1 h" bodySmall onPrimaryContainer · 337,599 16×14
button · "Start the day" labelLarge white · fill primary, r24 · 24,756 342×48
```

## Morning, too full
Board `DayCheck-Full.dc.html`, state `full` of `DayCheck`

```text
Like "Morning", with these changes
+ heading · "Today is too full" headlineMedium onSurface · 24,97 197×33
+   text · "2 tasks don’t fit" labelMedium onTertiaryContainer · 36,140 82×16
+ text · "3:30 PM" bodySmall onSurfaceVariant · 24,577 51×14
+   text · "Client review" labelMedium onTertiaryContainer · 105,577 69×14
+ box · border 1 outline, r8 · 92,618 274×32
+   text · "45 m · no time yet" bodySmall onSurface · 258,627 95×14
+ box · border 1 outline, r8 · 92,654 274×32
+   text · "1 h · no time yet" bodySmall onSurface · 269,663 84×14
+ button · "Leave it" labelLarge primary · border 1 outline, r24 · 24,756 168×48
+ button · "Make it fit" labelLarge white · fill primary, r24 · 200,756 166×48
- heading · "Today fits"
- text · "6 tasks, 2 h free."
- text · "3:00 PM"
- text · "4:00 PM"
- text · "45 m"
- button · "Start the day"
```

## Morning, nothing planned
Board `DayCheck-Free.dc.html`, state `free` of `DayCheck`

```text
button · icon close onSurface · says "Close" · 4,32 48×48
text · "Good morning" titleLarge onSurface · 56,43 139×25
button · icon tune onSurface · says "Morning and evening options" · 330,32 48×48
heading · "No tasks yet" headlineMedium onSurface · 24,97 154×33
text · "6 h 30 m free." bodyLarge onSurfaceVariant · 24,138 98×19
text · "10:00 AM" bodySmall onSurfaceVariant · 24,209 58×14
text · "1:00 PM" bodySmall onSurfaceVariant · 24,314 51×14
text · "2:00 PM" bodySmall onSurfaceVariant · 24,352 51×14
box · fill tertiaryContainer, r8 · 92,206 274×20
  text · "Team call" labelMedium onTertiaryContainer · 105,209 52×14
  text · "30 m" bodySmall onTertiaryContainer · 326,209 27×14
box · fill surfaceContainerHighest, r8 · 92,303 274×36
  text · "Lunch" labelMedium onSurface · 105,314 33×14
  text · "1 h" bodySmall onSurface · 337,314 16×14
box · fill tertiaryContainer, r8 · 92,341 274×36
  text · "Doctor visit" labelMedium onTertiaryContainer · 105,352 61×14
  text · "1 h" bodySmall onTertiaryContainer · 337,352 16×14
button · "Pick tasks" labelLarge white · fill primary, r24 · 24,756 342×48
```

## Evening
Board `DayCheck-Evening.dc.html`, state `pm` of `DayCheck`

```text
button · icon close onSurface · says "Close" · 4,32 48×48
text · "Good evening" titleLarge onSurface · 56,43 134×25
button · icon tune onSurface · says "Morning and evening options" · 330,32 48×48
heading · "4 of 6 done" headlineMedium onSurface · 24,97 140×33
text · "We found new times for the rest." bodyLarge onSurfaceVariant · 24,138 231×19
heading · "Left from today" titleMedium onSurface · 24,188 354×24
button · "Buy groceries" labelLarge onPrimaryContainer | "Tomorrow, 11:30 AM · 45 m" bodySmall onPrimaryContainer · icon edit onPrimaryContainer · says "Buy groceries, Tomorrow, 11:30 AM · 45 m" · fill primaryContainer, r12 · 24,224 342×64
button · "Gym" labelLarge onPrimaryContainer | "Tomorrow, 2:00 PM · 1 h" bodySmall onPrimaryContainer · icon edit onPrimaryContainer · says "Gym, Tomorrow, 2:00 PM · 1 h" · fill primaryContainer, r12 · 24,296 342×64
heading · "Tomorrow" titleMedium onSurface · 24,388 260×24
text · "4 h 15 m free" bodyMedium onSurfaceVariant · 284,392 82×16
text · "9:00 AM" bodySmall onSurfaceVariant · 24,437 51×14
box · fill tertiaryContainer, r12 · 92,424 274×40
  text · "Weekly standup" labelLarge onTertiaryContainer · 108,436 99×16
  text · "30 m" bodySmall onTertiaryContainer · 323,437 27×14
text · "10:00 AM" bodySmall onSurfaceVariant · 24,481 58×14
box · fill primaryContainer, r12 · 92,468 274×40
  text · "Finish slides" labelLarge onPrimaryContainer · 108,480 78×16
  text · "1 h 30 m" bodySmall onPrimaryContainer · 304,481 46×14
text · "11:30 AM" bodySmall onSurfaceVariant · 24,525 58×14
box · fill primaryContainer, r12 · 92,512 274×40
  text · "Buy groceries" labelLarge onPrimaryContainer · 108,524 86×16
  text · "New" bodySmall onPrimaryContainer · 326,525 24×14
text · "1:00 PM" bodySmall onSurfaceVariant · 24,569 51×14
box · fill surfaceContainerHighest, r12 · 92,556 274×40
  text · "Lunch" labelLarge onSurface · 108,568 38×16
  text · "1 h" bodySmall onSurface · 334,569 16×14
text · "2:00 PM" bodySmall onSurfaceVariant · 24,613 51×14
box · fill primaryContainer, r12 · 92,600 274×40
  text · "Gym" labelLarge onPrimaryContainer · 108,612 29×16
  text · "New" bodySmall onPrimaryContainer · 326,613 24×14
button · "Move 2 tasks" labelLarge white · fill primary, r24 · 24,756 342×48
```

## Change one task
Board `DayCheck-Change.dc.html`, state `change` of `DayCheck` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,520 390×324
  heading · "Gym" headlineSmall onSurface · 24,558 49×28
  text · "1 h" bodyMedium onSurfaceVariant · 24,594 19×16
  radio [on] · "Tomorrow, 2:00 PM" bodyLarge onSurface · icon radio_button_checked primary · 0,624 390×56
  radio · "Waiting" bodyLarge onSurface | "Pick a time later" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,680 390×60
  radio · "It is done" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant · 0,740 390×56
  box · fill onSurface, r2 · 141,830 108×4
```

## Tomorrow is ready
Board `DayCheck-Ready.dc.html`, state `ready` of `DayCheck`

```text
Like "Evening", with these changes
+ heading · "Tomorrow is ready" headlineMedium onSurface · 24,97 231×33
+ text · "First is Weekly standup at 9:00 AM." bodyLarge onSurfaceVariant · 24,138 249×19
+ button · "Good night" labelLarge white · fill primary, r24 · 24,756 342×48
+ status · fill inverseSurface, r4 · 24,684 342×48
+   text · "2 tasks moved to tomorrow" bodyMedium inverseOnSurface · 40,700 171×16
+   button · "Undo" labelLarge inversePrimary · 309,684 49×48
- button · icon close · says "Close"
- heading · "4 of 6 done"
- text · "We found new times for the rest."
- heading · "Left from today"
- button · "Buy groceries" | "Tomorrow, 11:30 AM · 45 m" · icon edit · says "Buy groceries, Tomorrow, 11:30 AM · 45 m"
- button · "Gym" | "Tomorrow, 2:00 PM · 1 h" · icon edit · says "Gym, Tomorrow, 2:00 PM · 1 h"
- button · "Move 2 tasks"
```

## Evening, all done
Board `DayCheck-AllDone.dc.html`, state `all` of `DayCheck`

```text
Like "Tomorrow is ready", with these changes
+ heading · "All done today" headlineMedium onSurface · 24,97 177×33
+ text · "Nothing is left. Enjoy your evening." bodyLarge onSurfaceVariant · 24,138 244×19
+ text · "6 h free" bodyMedium onSurfaceVariant · 319,192 47×16
- heading · "Tomorrow is ready"
- text · "First is Weekly standup at 9:00 AM."
- text · "4 h 15 m free"
- text · "11:30 AM"
- text · "Buy groceries"
- text · "New"
- text · "2:00 PM"
- text · "Gym"
- text · "New"
- status
- text · "2 tasks moved to tomorrow"
- button · "Undo"
```

## Options
Board `DayCheck-Options.dc.html`, state `opt` of `DayCheck` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,320 390×524
  heading · "Morning and evening" headlineSmall onSurface · 24,358 223×28
  text · "One notification each. Not on days off." bodyMedium onSurfaceVariant · 24,394 238×16
  switch [on] · "Morning" bodyLarge onSurface | "Does today work?" bodyMedium onSurfaceVariant · icon wb_sunny onSurfaceVariant · 0,424 390×60
  text · "Time" bodyLarge onSurface · 24,504 170×24
  button · icon remove onSurface · says "Time earlier or less" · 194,492 48×48
  text · "8:00 AM" labelLarge onSurface · 260,508 53×16
  button · icon add onSurface · says "Time later or more" · 330,492 48×48
  switch [on] · "Evening" bodyLarge onSurface | "What about the rest?" bodyMedium onSurfaceVariant · icon dark_mode onSurfaceVariant · 0,548 390×60
  text · "Time" bodyLarge onSurface · 24,628 170×24
  button · icon remove onSurface · says "Time earlier or less" · 194,616 48×48
  text · "8:30 PM" labelLarge onSurface · 260,632 52×16
  button · icon add onSurface · says "Time later or more" · 330,616 48×48
  switch · "Morning with my alarm" bodyLarge onSurface | "Uses the alarm of your phone" bodyMedium onSurfaceVariant · icon alarm onSurfaceVariant · 0,672 390×60
  button · "Done" labelLarge white · fill primary, r24 · 24,748 342×48
  box · fill onSurface, r2 · 141,830 108×4
```
