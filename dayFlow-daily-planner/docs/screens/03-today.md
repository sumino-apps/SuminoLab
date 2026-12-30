# Screen reference 03: Today

> Made by a script from the finished boards. Behavior, logic and rules: `../features/03-today.md`. How to read these lines: `README.md` in this folder.

## Day fits
Board `DayHome.dc.html`

```text
text · "Today" titleLarge onSurface · 24,43 59×25
button · icon more_vert onSurfaceVariant · says "More options" · 338,32 48×48
heading · "1 h 50 m free" headlineMedium onSurface · 24,89 164×33
text · "4 tasks left today." bodyLarge onSurfaceVariant · 24,130 125×19
button · "2 done" labelLarge primary · icon expand_more primary · 12,176 95×48
text · "10:40 AM" bodySmall primary · 24,225 58×14
box · fill primary, r4 · 92,228 8×8
box · fill primary · 100,231 266×2
text · "11:00 AM" bodySmall onSurfaceVariant · 24,270 58×14
box · fill primaryContainer, r12 · 92,256 274×56
  button · "Call the bank" labelLarge onPrimaryContainer | "15 m" bodySmall onPrimaryContainer · says "Call the bank, 11:00 AM, 15 m" · 93,257 224×54
  checkbox · icon radio_button_unchecked onPrimaryContainer · says "Mark done: Call the bank" · 317,257 48×54
text · "11:15 AM" bodySmall onSurfaceVariant · 24,330 58×14
box · fill primaryContainer, r12 · 92,316 274×80
  button · "Write project report" labelLarge onPrimaryContainer | "1 h 30 m" bodySmall onPrimaryContainer · says "Write project report, 11:15 AM, 1 h 30 m" · 93,317 224×78
  checkbox · icon radio_button_unchecked onPrimaryContainer · says "Mark done: Write project report" · 317,317 48×54
text · "1:00 PM" bodySmall onSurfaceVariant · 24,426 51×14
box · fill surfaceContainerHighest, r12 · 92,412 274×68
  button · "Lunch" labelLarge onSurface | "1 h" bodySmall onSurface · says "Lunch, 1:00 PM, 1 h" · 93,413 224×66
  icon · icon coffee onSurface · 331,430 20×20
text · "2:00 PM" bodySmall onSurfaceVariant · 24,498 51×14
box · fill tertiaryContainer, r12 · 92,484 274×68
  button · "Doctor visit" labelLarge onTertiaryContainer | "1 h · Calendar" bodySmall onTertiaryContainer · says "Doctor visit, 2:00 PM, 1 h" · 93,485 224×66
  icon · icon event onTertiaryContainer · 331,502 20×20
text · "3:00 PM" bodySmall onSurfaceVariant · 24,570 51×14
box · fill primaryContainer, r12 · 92,556 274×62
  button · "Buy groceries" labelLarge onPrimaryContainer | "45 m" bodySmall onPrimaryContainer · says "Buy groceries, 3:00 PM, 45 m" · 93,557 224×60
  checkbox · icon radio_button_unchecked onPrimaryContainer · says "Mark done: Buy groceries" · 317,557 48×54
text · "4:00 PM" bodySmall onSurfaceVariant · 24,648 51×14
box · fill primaryContainer, r12 · 92,634 274×68
  button · "Gym" labelLarge onPrimaryContainer | "1 h" bodySmall onPrimaryContainer · says "Gym, 4:00 PM, 1 h" · 93,635 224×66
  checkbox · icon radio_button_unchecked onPrimaryContainer · says "Mark done: Gym" · 317,635 48×54
text · "5:00 PM" bodySmall onSurfaceVariant · 24,723 51×14
button · "1 h free" bodyMedium onSurfaceVariant · icon add onSurfaceVariant · says "Add a task at 5:00 PM, 1 h free" · 92,706 274×48
box · fill surfaceContainer, r12 · 24,660 270×64
  button · "Up next · fits before 1:00 PM" labelMedium onSurfaceVariant | "Call the bank" titleMedium onSurface · says "Open Focus" · 40,660 190×64
  button · icon play_arrow(filled) white · says "Start Call the bank" · fill primary, r20, drawn 40×40 · 238,668 48×48
button · icon add onPrimaryContainer · says "Add a task" · fill primaryContainer, r16 · 310,664 56×56
box · says "Main" · fill surfaceContainer · 0,740 390×80
  button · "Today" labelMedium onSurface · icon today(filled) onSurface · 8,740 94×80
  button · "Calendar" labelMedium onSurfaceVariant · icon calendar_month onSurfaceVariant · 102,740 94×80
  button · "Tasks" labelMedium onSurfaceVariant · icon checklist onSurfaceVariant · 195,740 94×80
  button · "Insights" labelMedium onSurfaceVariant · icon bar_chart onSurfaceVariant · 288,740 94×80
```

## Too full
Board `DayHome-Full.dc.html`, state `full` of `DayHome`

```text
text · "Today" titleLarge onSurface · 24,43 59×25
button · icon more_vert onSurfaceVariant · says "More options" · 338,32 48×48
heading · "1 h too much" headlineMedium onSurface · 24,89 163×33
text · "4 tasks need a new time." bodyLarge onSurfaceVariant · 24,130 176×19
box · border 1 outline, r12 · 24,176 342×56
  button · "Call the bank" labelLarge onSurface | "15 m · was 11:00 AM" bodySmall onSurface · says "Call the bank, needs a new time, 15 m" · 25,177 292×54
  checkbox · icon radio_button_unchecked onSurface · says "Mark done: Call the bank" · 317,177 48×54
box · border 1 outline, r12 · 24,240 342×56
  button · "Write project report" labelLarge onSurface | "1 h 30 m · was 11:15 AM" bodySmall onSurface · says "Write project report, needs a new time, 1 h 30 m" · 25,241 292×54
  checkbox · icon radio_button_unchecked onSurface · says "Mark done: Write project report" · 317,241 48×54
box · border 1 outline, r12 · 24,304 342×56
  button · "Buy groceries" labelLarge onSurface | "45 m · was 3:00 PM" bodySmall onSurface · says "Buy groceries, needs a new time, 45 m" · 25,305 292×54
  checkbox · icon radio_button_unchecked onSurface · says "Mark done: Buy groceries" · 317,305 48×54
box · border 1 outline, r12 · 24,368 342×56
  button · "Gym" labelLarge onSurface | "1 h · was 4:00 PM" bodySmall onSurface · says "Gym, needs a new time, 1 h" · 25,369 292×54
  checkbox · icon radio_button_unchecked onSurface · says "Mark done: Gym" · 317,369 48×54
button · "2 done" labelLarge primary · icon expand_more primary · 12,444 95×48
text · "12:30 PM" bodySmall primary · 24,493 58×14
box · fill primary, r4 · 92,496 8×8
box · fill primary · 100,499 266×2
button · "30 m free" bodyMedium onSurfaceVariant · icon add onSurfaceVariant · says "Add a task at 12:30 PM, 30 m free" · 92,516 274×48
text · "1:00 PM" bodySmall onSurfaceVariant · 24,582 51×14
box · fill surfaceContainerHighest, r12 · 92,568 274×68
  button · "Lunch" labelLarge onSurface | "1 h" bodySmall onSurface · says "Lunch, 1:00 PM, 1 h" · 93,569 224×66
  icon · icon coffee onSurface · 331,586 20×20
text · "2:00 PM" bodySmall onSurfaceVariant · 24,654 51×14
box · fill tertiaryContainer, r12 · 92,640 274×68
  button · "Doctor visit" labelLarge onTertiaryContainer | "1 h · Calendar" bodySmall onTertiaryContainer · says "Doctor visit, 2:00 PM, 1 h" · 93,641 224×66
  icon · icon event onTertiaryContainer · 331,658 20×20
text · "3:00 PM" bodySmall onSurfaceVariant · 24,729 51×14
button · "30 m free" bodyMedium onSurfaceVariant · icon add onSurfaceVariant · says "Add a task at 3:00 PM, 30 m free" · 92,712 274×48
text · "3:30 PM" bodySmall onSurfaceVariant · 24,778 51×14
box · fill tertiaryContainer, r12 · 92,764 274×68
  button · "Client review" labelLarge onTertiaryContainer | "1 h · Calendar" bodySmall onTertiaryContainer · says "Client review, 3:30 PM, 1 h" · 93,765 224×66
  icon · icon event onTertiaryContainer · 331,782 20×20
text · "4:30 PM" bodySmall onSurfaceVariant · 24,853 51×14
button · "1 h 30 m free" bodyMedium onSurfaceVariant · icon add onSurfaceVariant · says "Add a task at 4:30 PM, 1 h 30 m free" · 92,836 274×48
button · "Replan" labelLarge white · icon event_repeat white · fill primary, r24 · 24,672 270×48
button · icon add onPrimaryContainer · says "Add a task" · fill primaryContainer, r16 · 310,668 56×56
box · says "Main" · fill surfaceContainer · 0,740 390×80
  button · "Today" labelMedium onSurface · icon today(filled) onSurface · 8,740 94×80
  button · "Calendar" labelMedium onSurfaceVariant · icon calendar_month onSurfaceVariant · 102,740 94×80
  button · "Tasks" labelMedium onSurfaceVariant · icon checklist onSurfaceVariant · 195,740 94×80
  button · "Insights" labelMedium onSurfaceVariant · icon bar_chart onSurfaceVariant · 288,740 94×80
```

## New plan
Board `DayHome-Plan.dc.html`, state `plan` of `DayHome`

```text
text · "New plan" titleLarge onSurface · 24,43 91×25
heading · "4 tasks move" headlineMedium onSurface · 24,89 166×33
text · "2 tasks go to a later day. Nothing is saved yet." bodyLarge onSurfaceVariant · 24,130 324×19
text · "12:30 PM" bodySmall primary · 24,177 58×14
box · fill primary, r4 · 92,180 8×8
box · fill primary · 100,183 266×2
text · "12:30 PM" bodySmall onSurfaceVariant · 24,214 58×14
box · fill primaryContainer, r12 · 92,200 274×56
  button · "Call the bank" labelLarge onPrimaryContainer | "15 m · was 11:00 AM" bodySmall onPrimaryContainer · says "Call the bank, 12:30 PM, 15 m" · 93,201 224×54
  icon · icon schedule onPrimaryContainer · 331,218 20×20
text · "1:00 PM" bodySmall onSurfaceVariant · 24,286 51×14
box · fill surfaceContainerHighest, r12 · 92,272 274×68
  button [disabled] · "Lunch" labelLarge onSurface | "1 h" bodySmall onSurface · says "Lunch, 1:00 PM, 1 h" · 93,273 224×66
  icon · icon coffee onSurface · 331,290 20×20
text · "2:00 PM" bodySmall onSurfaceVariant · 24,358 51×14
box · fill tertiaryContainer, r12 · 92,344 274×68
  button [disabled] · "Doctor visit" labelLarge onTertiaryContainer | "1 h · Calendar" bodySmall onTertiaryContainer · says "Doctor visit, 2:00 PM, 1 h" · 93,345 224×66
  icon · icon event onTertiaryContainer · 331,362 20×20
text · "3:00 PM" bodySmall onSurfaceVariant · 24,433 51×14
button [disabled] · "30 m free" bodyMedium onSurfaceVariant · says "Add a task at 3:00 PM, 30 m free" · 92,416 274×48
text · "3:30 PM" bodySmall onSurfaceVariant · 24,482 51×14
box · fill tertiaryContainer, r12 · 92,468 274×68
  button [disabled] · "Client review" labelLarge onTertiaryContainer | "1 h · Calendar" bodySmall onTertiaryContainer · says "Client review, 3:30 PM, 1 h" · 93,469 224×66
  icon · icon event onTertiaryContainer · 331,486 20×20
text · "4:30 PM" bodySmall onSurfaceVariant · 24,554 51×14
box · fill primaryContainer, r12 · 92,540 274×80
  button · "Write project report" labelLarge onPrimaryContainer | "1 h 30 m · was 11:15 AM" bodySmall onPrimaryContainer · says "Write project report, 4:30 PM, 1 h 30 m" · 93,541 224×78
  icon · icon schedule onPrimaryContainer · 331,558 20×20
heading · "Wed, Dec 30" titleMedium onSurface · 24,654 89×19
text · "4 h 15 m free" bodyMedium onSurfaceVariant · 284,656 82×16
text · "9:00 AM" bodySmall onSurfaceVariant · 24,702 51×14
box · fill tertiaryContainer, r12 · 92,688 274×56
  button [disabled] · "Weekly standup" labelLarge onTertiaryContainer | "30 m · Calendar" bodySmall onTertiaryContainer · says "Weekly standup, 9:00 AM, 30 m" · 93,689 224×54
  icon · icon event onTertiaryContainer · 331,706 20×20
text · "10:00 AM" bodySmall onSurfaceVariant · 24,762 58×14
box · fill primaryContainer, r12 · 92,748 274×80
  button [disabled] · "Finish slides" labelLarge onPrimaryContainer | "1 h 30 m" bodySmall onPrimaryContainer · says "Finish slides, 10:00 AM, 1 h 30 m" · 93,749 272×78
text · "11:30 AM" bodySmall onSurfaceVariant · 24,846 58×14
box · fill primaryContainer, r12 · 92,832 274×68
  button · "Gym" labelLarge onPrimaryContainer | "1 h · was today 4:00 PM" bodySmall onPrimaryContainer · says "Gym, 11:30 AM, 1 h" · 93,833 224×66
  icon · icon schedule onPrimaryContainer · 331,850 20×20
text · "1:00 PM" bodySmall onSurfaceVariant · 24,918 51×14
box · fill surfaceContainerHighest, r12 · 92,904 274×68
  button [disabled] · "Lunch" labelLarge onSurface | "1 h" bodySmall onSurface · says "Lunch, 1:00 PM, 1 h" · 93,905 224×66
  icon · icon coffee onSurface · 331,922 20×20
text · "2:00 PM" bodySmall onSurfaceVariant · 24,990 51×14
box · fill primaryContainer, r12 · 92,976 274×62
  button · "Buy groceries" labelLarge onPrimaryContainer | "45 m · was today 3:00 PM" bodySmall onPrimaryContainer · says "Buy groceries, 2:00 PM, 45 m" · 93,977 224×60
  icon · icon schedule onPrimaryContainer · 331,994 20×20
button · "Cancel" labelLarge primary · border 1 outline, r24 · 24,676 164×48
button · "Apply" labelLarge white · fill primary, r24 · 204,676 162×48
box · says "Main" · fill surfaceContainer · 0,740 390×80
  button · "Today" labelMedium onSurface · icon today(filled) onSurface · 8,740 94×80
  button · "Calendar" labelMedium onSurfaceVariant · icon calendar_month onSurfaceVariant · 102,740 94×80
  button · "Tasks" labelMedium onSurfaceVariant · icon checklist onSurfaceVariant · 195,740 94×80
  button · "Insights" labelMedium onSurfaceVariant · icon bar_chart onSurfaceVariant · 288,740 94×80
```

## Replanned
Board `DayHome-Applied.dc.html`, state `applied` of `DayHome`

```text
Like "Too full", with these changes
+ heading · "45 m free" headlineMedium onSurface · 24,89 119×33
+ text · "2 tasks left today." bodyLarge onSurfaceVariant · 24,130 125×19
+ box · fill primaryContainer, r12 · 92,248 274×56
+   button · "Call the bank" labelLarge onPrimaryContainer | "15 m" bodySmall onPrimaryContainer · says "Call the bank, 12:30 PM, 15 m" · 93,249 224×54
+ box · fill primaryContainer, r12 · 92,588 274×80
+   button · "Write project report" labelLarge onPrimaryContainer | "1 h 30 m" bodySmall onPrimaryContainer · says "Write project report, 4:30 PM, 1 h 30 m" · 93,589 224×78
+ box · fill surfaceContainer, r12 · 24,660 270×64
+   button · "Up next · fits before 1:00 PM" labelMedium onSurfaceVariant | "Call the bank" titleMedium onSurface · says "Open Focus" · 40,660 190×64
+   button · icon play_arrow(filled) white · says "Start Call the bank" · fill primary, r20, drawn 40×40 · 238,668 48×48
+ status · fill inverseSurface, r4 · 24,584 342×48
+   text · "Day replanned" bodyMedium inverseOnSurface · 40,600 88×16
+   button · "Undo" labelLarge inversePrimary · 309,584 49×48
- heading · "1 h too much"
- text · "4 tasks need a new time."
- box
- button · "Call the bank" | "15 m · was 11:00 AM" · says "Call the bank, needs a new time, 15 m"
- box
- button · "Write project report" | "1 h 30 m · was 11:15 AM" · says "Write project report, needs a new time, 1 h 30 m"
- box
- button · "Buy groceries" | "45 m · was 3:00 PM" · says "Buy groceries, needs a new time, 45 m"
- checkbox · icon radio_button_unchecked · says "Mark done: Buy groceries"
- box
- button · "Gym" | "1 h · was 4:00 PM" · says "Gym, needs a new time, 1 h"
- checkbox · icon radio_button_unchecked · says "Mark done: Gym"
- button · "30 m free" · icon add · says "Add a task at 12:30 PM, 30 m free"
- button · "1 h 30 m free" · icon add · says "Add a task at 4:30 PM, 1 h 30 m free"
- button · "Replan" · icon event_repeat
```

## More options
Board `DayHome-Menu.dc.html`, state `menu` of `DayHome` · only the menu, the page behind it is unchanged

```text
menu · fill surfaceContainer, r4 · 150,76 232×304
  menuitem · "Focus" bodyLarge onSurface · icon timer onSurfaceVariant · 150,84 232×48
  menuitem · "Habits" bodyLarge onSurface · icon repeat onSurfaceVariant · 150,132 232×48
  menuitem · "Change my day" bodyLarge onSurface · icon edit_calendar onSurfaceVariant · 150,180 232×48
  menuitem · "Energy: Normal" bodyLarge onSurface · icon battery_5_bar onSurfaceVariant · 150,228 232×48
  menuitem · "Share this day" bodyLarge onSurface · icon share onSurfaceVariant · 150,276 232×48
  menuitem · "Settings" bodyLarge onSurface · icon settings onSurfaceVariant · 150,324 232×48
```

## Something came up
Board `DayHome-CameUp.dc.html`, state `came` of `DayHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,500 390×344
  heading · "Something came up" headlineSmall onSurface · 24,538 213×28
  text · "How long will it take?" bodyMedium onSurfaceVariant · 24,574 131×16
  text · "Length" labelLarge onSurfaceVariant · 24,618 43×16
  button · "15 m" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 66×32 · 24,636 66×48
  button · "30 m" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 66×32 · 98,636 66×48
  button [on] · "1 h" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 71×32 · 171,636 71×48
  button · "2 h" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 53×32 · 250,636 53×48
  icon · icon event_repeat primary · 24,700 24×24
  text · "2 tasks need a new time" bodyMedium onSurface · 60,704 150×16
  button · "Make room" labelLarge white · fill primary, r24 · 24,748 342×48
```

## Take the day off
Board `DayHome-DayOff.dc.html`, state `off` of `DayHome`

```text
Like "New plan", with these changes
+ text · "Day off" titleLarge onSurface · 24,43 70×25
+ heading · "Take today off?" headlineMedium onSurface · 24,89 191×33
+ text · "4 tasks move to later days. Doctor visit stays." bodyLarge onSurfaceVariant · 24,130 321×19
+ text · "10:40 AM" bodySmall primary · 24,177 58×14
+ button [disabled] · "3 h 20 m free" bodyMedium onSurfaceVariant · says "Add a task at 10:40 AM, 3 h 20 m free" · 92,200 274×48
+ button [disabled] · "3 h free" bodyMedium onSurfaceVariant · says "Add a task at 3:00 PM, 3 h free" · 92,324 274×48
+ text · "2 h 30 m free" bodyMedium onSurfaceVariant · 284,408 82×16
+ text · "9:30 AM" bodySmall onSurfaceVariant · 24,514 51×14
+   button [disabled] · "Call the bank" labelLarge onPrimaryContainer | "15 m · was today 11:00 AM" bodySmall onPrimaryContainer · says "Call the bank, 9:30 AM, 15 m" · 93,501 224×54
+   button [disabled] · "Write project report" labelLarge onPrimaryContainer | "1 h 30 m · was today 11:15 AM" bodySmall onPrimaryContainer · says "Write project report, 11:30 AM, 1 h 30 m" · 93,645 224×78
+   button [disabled] · "Gym" labelLarge onPrimaryContainer | "1 h · was today 4:00 PM" bodySmall onPrimaryContainer · says "Gym, 2:00 PM, 1 h" · 93,801 224×66
+   button [disabled] · "Buy groceries" labelLarge onPrimaryContainer | "45 m · was today 3:00 PM" bodySmall onPrimaryContainer · says "Buy groceries, 3:00 PM, 45 m" · 93,873 224×60
+ button · "Take it off" labelLarge white · fill primary, r24 · 204,676 162×48
- text · "New plan"
- heading · "4 tasks move"
- text · "2 tasks go to a later day. Nothing is saved yet."
- text · "12:30 PM"
- text · "12:30 PM"
- button · "Call the bank" | "15 m · was 11:00 AM" · says "Call the bank, 12:30 PM, 15 m"
- button [disabled] · "30 m free" · says "Add a task at 3:00 PM, 30 m free"
- text · "3:30 PM"
- button [disabled] · "Client review" | "1 h · Calendar" · says "Client review, 3:30 PM, 1 h"
- text · "4:30 PM"
- button · "Write project report" | "1 h 30 m · was 11:15 AM" · says "Write project report, 4:30 PM, 1 h 30 m"
- text · "4 h 15 m free"
- button · "Gym" | "1 h · was today 4:00 PM" · says "Gym, 11:30 AM, 1 h"
- button · "Buy groceries" | "45 m · was today 3:00 PM" · says "Buy groceries, 2:00 PM, 45 m"
- button · "Apply"
```

## Day off
Board `DayHome-DayOff-On.dc.html`, state `offon` of `DayHome`

```text
text · "Today" titleLarge onSurface · 24,43 59×25
button · icon more_vert onSurfaceVariant · says "More options" · 338,32 48×48
heading · "Day off" headlineMedium onSurface · 24,89 89×33
text · "Doctor visit at 2:00 PM is still on." bodyLarge onSurfaceVariant · 24,130 233×19
text · "2:00 PM" bodySmall onSurfaceVariant · 24,190 51×14
box · fill tertiaryContainer, r12 · 92,176 274×68
  button · "Doctor visit" labelLarge onTertiaryContainer | "1 h · Calendar" bodySmall onTertiaryContainer · says "Doctor visit, 2:00 PM, 1 h" · 93,177 224×66
  icon · icon event onTertiaryContainer · 331,194 20×20
button · "Back to my plan" labelLarge primary · border 1 outline, r24 · 24,676 342×48
box · says "Main" · fill surfaceContainer · 0,740 390×80
  button · "Today" labelMedium onSurface · icon today(filled) onSurface · 8,740 94×80
  button · "Calendar" labelMedium onSurfaceVariant · icon calendar_month onSurfaceVariant · 102,740 94×80
  button · "Tasks" labelMedium onSurfaceVariant · icon checklist onSurfaceVariant · 195,740 94×80
  button · "Insights" labelMedium onSurfaceVariant · icon bar_chart onSurfaceVariant · 288,740 94×80
```

## New task
Board `DayHome-Add.dc.html`, state `add` of `DayHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,400 390×444
  heading · "New task" headlineSmall onSurface · 24,438 99×28
  label · "Name" bodySmall onSurfaceVariant · border 1 outline, r4, drawn 342×56 · 24,492 342×56
    text field · value "Pick up the parcel" · border 1 outline, r4 · 24,492 342×56
  text · "Length" labelLarge onSurfaceVariant · 24,566 43×16
  button · "15 m" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 66×32 · 24,584 66×48
  button [on] · "30 m" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 84×32 · 98,584 84×48
  button · "1 h" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 53×32 · 189,584 53×48
  button · "1 h 30 m" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 88×32 · 250,584 88×48
  icon · icon event_available primary · 24,648 24×24
  text · "Fits today at 5:00 PM" bodyMedium onSurface · 60,652 132×16
  button · "Add" labelLarge white · fill primary, r24 · 24,696 342×48
  button · "More details" labelLarge primary · 24,748 342×48
```

## Task options
Board `DayHome-Task.dc.html`, state `task` of `DayHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,236 390×608
  heading · "Write project report" headlineSmall onSurface · 24,274 206×28
  text · "11:15 AM – 12:45 PM · 1 h 30 m" bodyMedium onSurfaceVariant · 24,310 200×16
  button · "Edit" bodyLarge onSurface · icon edit onSurfaceVariant · 0,344 390×56
  menuitem · "Start" bodyLarge onSurface · icon play_arrow onSurfaceVariant · 0,400 390×56
  menuitem · "Change time" bodyLarge onSurface · icon schedule onSurfaceVariant · 0,456 390×56
  menuitem · "Move to tomorrow" bodyLarge onSurface · icon event_upcoming onSurfaceVariant · 0,512 390×56
  menuitem · "Lock this time" bodyLarge onSurface | "Replan won’t move it" bodyMedium onSurfaceVariant · icon lock onSurfaceVariant · 0,568 390×60
  menuitem · "Split into parts" bodyLarge onSurface · icon call_split onSurfaceVariant · 0,628 390×56
  menuitem · "Duplicate" bodyLarge onSurface · icon content_copy onSurfaceVariant · 0,684 390×56
  menuitem · "Delete" bodyLarge onSurface · icon delete onSurfaceVariant · 0,740 390×56
```

## Tap a done task
Board `DayHome-DoneTask.dc.html`, state `did` of `DayHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,516 390×328
  heading · "Reply to emails" headlineSmall onSurface · 24,554 162×28
  text · "Done · 30 m" bodyMedium onSurfaceVariant · 24,590 74×16
  menuitem · "Not done" bodyLarge onSurface · icon undo onSurfaceVariant · 0,624 390×56
  menuitem · "Do it again" bodyLarge onSurface | "A new task with the same details" bodyMedium onSurfaceVariant · icon content_copy onSurfaceVariant · 0,680 390×60
  menuitem · "Delete" bodyLarge onSurface · icon delete onSurfaceVariant · 0,740 390×56
```

## Tap a break
Board `DayHome-Break.dc.html`, state `brk` of `DayHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,516 390×328
  heading · "Lunch" headlineSmall onSurface · 24,554 65×28
  text · "1:00 PM – 2:00 PM · Only today changes" bodyMedium onSurfaceVariant · 24,590 251×16
  menuitem · "Change time" bodyLarge onSurface · icon schedule onSurfaceVariant · 0,624 390×56
  menuitem · "Skip it today" bodyLarge onSurface · icon event_busy onSurfaceVariant · 0,680 390×56
  button · "Breaks on other days" bodyLarge onSurface | "In Hours" bodyMedium onSurfaceVariant · icon work onSurfaceVariant · 0,736 390×60
```

## Move a break, today only
Board `DayHome-BreakTime.dc.html`, state `brkT` of `DayHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,328 390×516
  heading · "Move lunch" headlineSmall onSurface · 24,366 123×28
  text · "Only today changes." bodyMedium onSurfaceVariant · 24,402 125×16
  radio · "11:00 AM" bodyLarge onSurface | "Until 12:00 PM · 2 tasks need a new time" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,436 390×60
  radio · "11:30 AM" bodyLarge onSurface | "Until 12:30 PM · 1 task needs a new time" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,496 390×60
  radio · "12:00 PM" bodyLarge onSurface | "Until 1:00 PM · 1 task needs a new time" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,556 390×60
  radio · "12:30 PM" bodyLarge onSurface | "Until 1:30 PM · 1 task needs a new time" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,616 390×60
  radio [on] · "1:00 PM" bodyLarge onSurface | "Until 2:00 PM" bodyMedium onSurfaceVariant · icon radio_button_checked primary · 0,676 390×60
  radio · "3:00 PM" bodyLarge onSurface | "Until 4:00 PM · 1 task needs a new time" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,736 390×60
```

## Pick a time
Board `DayHome-PickTime.dc.html`, state `pick` of `DayHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,568 390×276
  heading · "Pick a time" headlineSmall onSurface · 24,606 118×28
  text · "Write project report · 1 h 30 m" bodyMedium onSurfaceVariant · 24,642 185×16
  radio [on] · "Today, 4:30 PM" bodyLarge onSurface | "Until 6:00 PM" bodyMedium onSurfaceVariant · icon radio_button_checked primary · 0,676 390×60
  radio · "Tomorrow, 2:45 PM" bodyLarge onSurface | "Until 4:15 PM" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,736 390×60
```

## Task running
Board `DayHome-Running.dc.html`, state `run` of `DayHome`

```text
Like "Day fits", with these changes
+ heading · "1 h 30 m free" headlineMedium onSurface · 24,89 164×33
+   button · "Now" labelMedium onSurfaceVariant | "Call the bank" titleMedium onSurface · says "Open Focus" · 40,660 190×64
+   button · icon pause(filled) white · says "Pause Call the bank" · fill primary, r20, drawn 40×40 · 238,668 48×48
- heading · "1 h 50 m free"
- text · "10:40 AM"
- button · "Up next · fits before 1:00 PM" | "Call the bank" · says "Open Focus"
- button · icon play_arrow(filled) · says "Start Call the bank"
```

## Focus is running
Board `DayHome-FocusOn.dc.html`, state `focus` of `DayHome`

```text
Like "Task running", with these changes
+ text · "3 tasks left today." bodyLarge onSurfaceVariant · 24,130 125×19
+ button · "3 done" labelLarge primary · icon expand_more primary · 12,176 95×48
+ text · "11:53 AM" bodySmall primary · 24,309 58×14
+   button · "Now" labelMedium onSurfaceVariant | "Write project report" titleMedium onSurface · says "Open Focus" · 40,660 190×64
+   button · icon pause(filled) white · says "Pause Write project report" · fill primary, r20, drawn 40×40 · 238,668 48×48
- text · "4 tasks left today."
- button · "2 done" · icon expand_more
- text · "11:00 AM"
- text · "11:00 AM"
- button · "Call the bank" | "15 m" · says "Call the bank, 11:00 AM, 15 m"
- checkbox · icon radio_button_unchecked · says "Mark done: Call the bank"
- button · "Now" | "Call the bank" · says "Open Focus"
- button · icon pause(filled) · says "Pause Call the bank"
```

## Energy
Board `DayHome-Energy.dc.html`, state `energy` of `DayHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,508 390×336
  heading · "How is your energy?" headlineSmall onSurface · 24,546 214×28
  text · "Changes what comes up next. Your plan stays." bodyMedium onSurfaceVariant · 24,582 290×16
  radio · "Low" bodyLarge onSurface | "Short tasks first" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,616 390×60
  radio [on] · "Normal" bodyLarge onSurface | "In the order you planned" bodyMedium onSurfaceVariant · icon radio_button_checked primary · 0,676 390×60
  radio · "High" bodyLarge onSurface | "Long tasks first" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,736 390×60
```

## Nothing planned
Board `DayHome-Empty.dc.html`, state `empty` of `DayHome`

```text
text · "Today" titleLarge onSurface · 24,43 59×25
button · icon more_vert onSurfaceVariant · says "More options" · 338,32 48×48
heading · "9 h free" headlineMedium onSurface · 24,89 94×33
text · "Nothing planned yet." bodyLarge onSurfaceVariant · 24,130 146×19
text · "9:00 AM" bodySmall onSurfaceVariant · 24,193 51×14
button · "9 h free" bodyMedium onSurfaceVariant · icon add onSurfaceVariant · says "Add a task at 9:00 AM, 9 h free" · 92,176 274×48
button · "Add a task" labelLarge white · icon add white · fill primary, r24 · 24,676 342×48
box · says "Main" · fill surfaceContainer · 0,740 390×80
  button · "Today" labelMedium onSurface · icon today(filled) onSurface · 8,740 94×80
  button · "Calendar" labelMedium onSurfaceVariant · icon calendar_month onSurfaceVariant · 102,740 94×80
  button · "Tasks" labelMedium onSurfaceVariant · icon checklist onSurfaceVariant · 195,740 94×80
  button · "Insights" labelMedium onSurfaceVariant · icon bar_chart onSurfaceVariant · 288,740 94×80
```

## All done
Board `DayHome-Done.dc.html`, state `done` of `DayHome`

```text
Like "Nothing planned", with these changes
+ heading · "All done" headlineMedium onSurface · 24,89 101×33
+ text · "1 h 5 m left for you." bodyLarge onSurfaceVariant · 24,130 138×19
+ button · "6 done" labelLarge primary · icon expand_more primary · 12,176 95×48
+ text · "4:55 PM" bodySmall primary · 24,225 51×14
+ box · fill primary, r4 · 92,228 8×8
+ box · fill primary · 100,231 266×2
- heading · "9 h free"
- text · "Nothing planned yet."
- text · "9:00 AM"
- button · "9 h free" · icon add · says "Add a task at 9:00 AM, 9 h free"
```

## Change my day
Board `DayHome-Change.dc.html`, state `change` of `DayHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,472 390×372
  heading · "Change my day" headlineSmall onSurface · 24,510 163×28
  menuitem · "Something came up" bodyLarge onSurface | "Make room for it now" bodyMedium onSurfaceVariant · icon bolt onSurfaceVariant · 0,556 390×60
  menuitem · "Shift the rest" bodyLarge onSurface | "Everything later by the same time" bodyMedium onSurfaceVariant · icon update onSurfaceVariant · 0,616 390×60
  menuitem · "Lighter day" bodyLarge onSurface | "Do less today, the others move" bodyMedium onSurfaceVariant · icon spa onSurfaceVariant · 0,676 390×60
  menuitem · "Take the day off" bodyLarge onSurface | "Everything goes to later days" bodyMedium onSurfaceVariant · icon beach_access onSurfaceVariant · 0,736 390×60
```

## Shift the rest
Board `DayHome-Shift.dc.html`, state `shift` of `DayHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,500 390×344
  heading · "Shift the rest" headlineSmall onSurface · 24,538 136×28
  text · "For when you are running behind." bodyMedium onSurfaceVariant · 24,574 206×16
  text · "By how much" labelLarge onSurfaceVariant · 24,618 84×16
  button · "10 m" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 66×32 · 24,636 66×48
  button [on] · "15 m" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 84×32 · 98,636 84×48
  button · "30 m" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 66×32 · 189,636 66×48
  button · "1 h" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 53×32 · 263,636 53×48
  icon · icon update primary · 24,700 24×24
  text · "4 tasks move. Lunch and Doctor visit stay." bodyMedium onSurface · 60,704 261×16
  button · "See new plan" labelLarge white · fill primary, r24 · 24,748 342×48
```

## Everything 15 m later
Board `DayHome-Shifted.dc.html`, state `shifted` of `DayHome`

```text
text · "New plan" titleLarge onSurface · 24,43 91×25
heading · "4 tasks move" headlineMedium onSurface · 24,89 166×33
text · "Nothing is saved yet." bodyLarge onSurfaceVariant · 24,130 148×19
text · "10:40 AM" bodySmall primary · 24,177 58×14
box · fill primary, r4 · 92,180 8×8
box · fill primary · 100,183 266×2
button [disabled] · "35 m free" bodyMedium onSurfaceVariant · says "Add a task at 10:40 AM, 35 m free" · 92,200 274×48
text · "11:15 AM" bodySmall onSurfaceVariant · 24,266 58×14
box · fill primaryContainer, r12 · 92,252 274×56
  button [disabled] · "Call the bank" labelLarge onPrimaryContainer | "15 m · was 11:00 AM" bodySmall onPrimaryContainer · says "Call the bank, 11:15 AM, 15 m" · 93,253 224×54
  icon · icon schedule onPrimaryContainer · 331,270 20×20
text · "11:30 AM" bodySmall onSurfaceVariant · 24,326 58×14
box · fill primaryContainer, r12 · 92,312 274×80
  button [disabled] · "Write project report" labelLarge onPrimaryContainer | "1 h 30 m · was 11:15 AM" bodySmall onPrimaryContainer · says "Write project report, 11:30 AM, 1 h 30 m" · 93,313 224×78
  icon · icon schedule onPrimaryContainer · 331,330 20×20
text · "1:00 PM" bodySmall onSurfaceVariant · 24,410 51×14
box · fill surfaceContainerHighest, r12 · 92,396 274×68
  button [disabled] · "Lunch" labelLarge onSurface | "1 h" bodySmall onSurface · says "Lunch, 1:00 PM, 1 h" · 93,397 224×66
  icon · icon coffee onSurface · 331,414 20×20
text · "2:00 PM" bodySmall onSurfaceVariant · 24,482 51×14
box · fill tertiaryContainer, r12 · 92,468 274×68
  button [disabled] · "Doctor visit" labelLarge onTertiaryContainer | "1 h · Calendar" bodySmall onTertiaryContainer · says "Doctor visit, 2:00 PM, 1 h" · 93,469 224×66
  icon · icon event onTertiaryContainer · 331,486 20×20
text · "3:15 PM" bodySmall onSurfaceVariant · 24,566 51×14
box · fill primaryContainer, r12 · 92,552 274×62
  button [disabled] · "Buy groceries" labelLarge onPrimaryContainer | "45 m · was 3:00 PM" bodySmall onPrimaryContainer · says "Buy groceries, 3:15 PM, 45 m" · 93,553 224×60
  icon · icon schedule onPrimaryContainer · 331,570 20×20
text · "4:15 PM" bodySmall onSurfaceVariant · 24,644 51×14
box · fill primaryContainer, r12 · 92,630 274×68
  button [disabled] · "Gym" labelLarge onPrimaryContainer | "1 h · was 4:00 PM" bodySmall onPrimaryContainer · says "Gym, 4:15 PM, 1 h" · 93,631 224×66
  icon · icon schedule onPrimaryContainer · 331,648 20×20
text · "5:15 PM" bodySmall onSurfaceVariant · 24,719 51×14
button [disabled] · "45 m free" bodyMedium onSurfaceVariant · says "Add a task at 5:15 PM, 45 m free" · 92,702 274×48
button · "Cancel" labelLarge primary · border 1 outline, r24 · 24,676 164×48
button · "Apply" labelLarge white · fill primary, r24 · 204,676 162×48
box · says "Main" · fill surfaceContainer · 0,740 390×80
  button · "Today" labelMedium onSurface · icon today(filled) onSurface · 8,740 94×80
  button · "Calendar" labelMedium onSurfaceVariant · icon calendar_month onSurfaceVariant · 102,740 94×80
  button · "Tasks" labelMedium onSurfaceVariant · icon checklist onSurfaceVariant · 195,740 94×80
  button · "Insights" labelMedium onSurfaceVariant · icon bar_chart onSurfaceVariant · 288,740 94×80
```

## Lighter day
Board `DayHome-Light.dc.html`, state `light` of `DayHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,548 390×296
  heading · "Lighter day" headlineSmall onSurface · 24,586 118×28
  text · "What should stay today?" bodyMedium onSurfaceVariant · 24,622 152×16
  menuitem · "About half" bodyLarge onSurface | "2 tasks, 1 h 45 m: Call the bank and Write project report" bodyMedium onSurfaceVariant · icon contrast onSurfaceVariant · 0,656 390×80
  menuitem · "Just one thing" bodyLarge onSurface | "1 task, 1 h 30 m: Write project report" bodyMedium onSurfaceVariant · icon counter_1 onSurfaceVariant · 0,736 390×60
```

## Lighter day, new plan
Board `DayHome-Lighter.dc.html`, state `lighter` of `DayHome`

```text
Like "New plan", with these changes
+ heading · "2 tasks move" headlineMedium onSurface · 24,89 166×33
+ text · "10:40 AM" bodySmall primary · 24,177 58×14
+ text · "11:00 AM" bodySmall onSurfaceVariant · 24,222 58×14
+   button [disabled] · "Call the bank" labelLarge onPrimaryContainer | "15 m" bodySmall onPrimaryContainer · says "Call the bank, 11:00 AM, 15 m" · 93,209 272×54
+ text · "11:15 AM" bodySmall onSurfaceVariant · 24,282 58×14
+   button [disabled] · "Write project report" labelLarge onPrimaryContainer | "1 h 30 m" bodySmall onPrimaryContainer · says "Write project report, 11:15 AM, 1 h 30 m" · 93,269 272×78
+ button [disabled] · "3 h free" bodyMedium onSurfaceVariant · says "Add a task at 3:00 PM, 3 h free" · 92,508 274×48
+   button [disabled] · "Gym" labelLarge onPrimaryContainer | "1 h · was today 4:00 PM" bodySmall onPrimaryContainer · says "Gym, 11:30 AM, 1 h" · 93,769 224×66
+   button [disabled] · "Buy groceries" labelLarge onPrimaryContainer | "45 m · was today 3:00 PM" bodySmall onPrimaryContainer · says "Buy groceries, 2:00 PM, 45 m" · 93,913 224×60
- heading · "4 tasks move"
- text · "12:30 PM"
- text · "12:30 PM"
- button · "Call the bank" | "15 m · was 11:00 AM" · says "Call the bank, 12:30 PM, 15 m"
- button [disabled] · "30 m free" · says "Add a task at 3:00 PM, 30 m free"
- text · "3:30 PM"
- button [disabled] · "Client review" | "1 h · Calendar" · says "Client review, 3:30 PM, 1 h"
- text · "4:30 PM"
- button · "Write project report" | "1 h 30 m · was 11:15 AM" · says "Write project report, 4:30 PM, 1 h 30 m"
- button · "Gym" | "1 h · was today 4:00 PM" · says "Gym, 11:30 AM, 1 h"
- button · "Buy groceries" | "45 m · was today 3:00 PM" · says "Buy groceries, 2:00 PM, 45 m"
```

## Event options
Board `DayHome-Event.dc.html`, state `event` of `DayHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,448 390×396
  heading · "Doctor visit" headlineSmall onSurface · 24,486 121×28
  text · "2:00 PM – 3:00 PM · Calendar" bodyMedium onSurfaceVariant · 24,522 185×16
  menuitem · "Directions" bodyLarge onSurface | "120 Main St" bodyMedium onSurfaceVariant · icon directions onSurfaceVariant · 0,556 390×60
  menuitem · "Get ready and travel" bodyLarge onSurface | "Know when to leave" bodyMedium onSurfaceVariant · icon directions_walk onSurfaceVariant · 0,616 390×60
  menuitem · "I’m running late" bodyLarge onSurface | "Share a short message" bodyMedium onSurfaceVariant · icon sms onSurfaceVariant · 0,676 390×60
  menuitem · "Open in Calendar" bodyLarge onSurface | "Change it or its reminder there" bodyMedium onSurfaceVariant · icon open_in_new onSurfaceVariant · 0,736 390×60
```

## Get ready and travel
Board `DayHome-GetReady.dc.html`, state `ready` of `DayHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,436 390×408
  heading · "Get ready and travel" headlineSmall onSurface · 24,474 212×28
  text · "Doctor visit, 2:00 PM. Kept for the next time at 120 Main St." bodyMedium onSurfaceVariant · 24,510 312×36
  text · "Get ready" bodyLarge onSurface · 24,590 68×19
  button · icon remove onSurface · says "Get ready: less" · 210,576 48×48
  text · "10 m" labelLarge onSurface · 278,592 32×16
  button · icon add onSurface · says "Get ready: more" · 330,576 48×48
  text · "Travel" bodyLarge onSurface · 24,646 43×19
  button · icon remove onSurface · says "Travel: less" · 210,632 48×48
  text · "20 m" labelLarge onSurface · 278,648 32×16
  button · icon add onSurface · says "Travel: more" · 330,632 48×48
  icon · icon directions_walk primary · 24,700 24×24
  text · "Leave at 1:40 PM. Lunch gets 30 m shorter." bodyMedium onSurface · 60,704 269×16
  button · "Done" labelLarge white · fill primary, r24 · 24,748 342×48
```

## When to leave
Board `DayHome-Leave.dc.html`, state `leave` of `DayHome`

```text
Like "Day fits", with these changes
+   button · "Lunch" labelLarge onSurface | "30 m" bodySmall onSurface · says "Lunch, 1:00 PM, 30 m" · 93,413 224×54
+ text · "1:30 PM" bodySmall onSurfaceVariant · 24,486 51×14
+   button · "Leave at 1:40 PM" labelLarge onSurface | "Get ready 10 m, travel 20 m" bodySmall onSurface · says "Leave at 1:40 PM, 1:30 PM, 30 m" · 93,473 224×54
+   icon · icon directions_walk onSurface · 331,490 20×20
- button · "Lunch" | "1 h" · says "Lunch, 1:00 PM, 1 h"
```

## Running late
Board `DayHome-Late.dc.html`, state `late` of `DayHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,366 390×478
  heading · "I’m running late" headlineSmall onSurface · 24,404 164×28
  text · "Doctor visit, 2:00 PM" bodyMedium onSurfaceVariant · 24,440 128×16
  text · "By about" labelLarge onSurfaceVariant · 24,484 55×16
  button · "5 m" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 58×32 · 24,502 58×48
  button · "10 m" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 66×32 · 90,502 66×48
  button [on] · "15 m" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 84×32 · 163,502 84×48
  button · "30 m" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 66×32 · 255,502 66×48
  label · "Message" labelLarge onSurfaceVariant · 24,558 342×20
  text field · "Hi, I’m running about 15 minutes late. See you at 2:15 PM." bodyLarge onSurface · value "Hi, I’m running about 15 minutes late. See you at 2:15 PM." · border 1 outline, r12 · 24,586 342×98
  icon · icon person primary · 24,700 24×24
  text · "You choose who gets it." bodyMedium onSurface · 60,704 148×16
  button · "Share" labelLarge white · fill primary, r24 · 24,748 342×48
```

## What fits a free gap
Board `DayHome-Gap.dc.html`, state `gap` of `DayHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,392 390×452
  heading · "1 h free" headlineSmall onSurface · 24,430 80×28
  text · "At 5:00 PM. These are waiting and fit." bodyMedium onSurfaceVariant · 24,466 232×16
  menuitem · "Renew car insurance" bodyLarge onSurface | "30 m · Due Thu" bodyMedium onSurfaceVariant · icon hourglass_empty onSurfaceVariant · 0,500 390×60
  menuitem · "Book flights to Denver" bodyLarge onSurface | "45 m · Due Fri" bodyMedium onSurfaceVariant · icon hourglass_empty onSurfaceVariant · 0,560 390×60
  menuitem · "Read chapter 3" bodyLarge onSurface | "1 h" bodyMedium onSurfaceVariant · icon hourglass_empty onSurfaceVariant · 0,620 390×60
  menuitem · "Fix the bike" bodyLarge onSurface | "45 m" bodyMedium onSurfaceVariant · icon hourglass_empty onSurfaceVariant · 0,680 390×60
  menuitem · "New task" bodyLarge onSurface · icon add onSurfaceVariant · 0,740 390×56
```

## No room today
Board `DayHome-Tight.dc.html`, state `tight` of `DayHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,392 390×452
  heading · "New task" headlineSmall onSurface · 24,430 99×28
  label · "Name" bodySmall onSurfaceVariant · border 1 outline, r4, drawn 342×56 · 24,484 342×56
    text field · value "Prepare the demo" · border 1 outline, r4 · 24,484 342×56
  text · "Length" labelLarge onSurfaceVariant · 24,558 43×16
  button · "15 m" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 66×32 · 24,576 66×48
  button · "30 m" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 66×32 · 98,576 66×48
  button · "1 h" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 53×32 · 171,576 53×48
  button [on] · "1 h 30 m" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 106×32 · 232,576 106×48
  icon · icon event_available primary · 24,644 24×24
  text · "Fits tomorrow at 11:30 AM" bodyMedium onSurface · 60,648 166×16
  button · "Fit it in today" labelLarge primary · 273,632 105×48
  button · "Add" labelLarge white · fill primary, r24 · 24,696 342×48
  button · "More details" labelLarge primary · 24,748 342×48
```

## What gives?
Board `DayHome-Gives.dc.html`, state `gives` of `DayHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,488 390×356
  heading · "What gives?" headlineSmall onSurface · 24,526 129×28
  text · "Prepare the demo needs 1 h 30 m today. What can move?" bodyMedium onSurfaceVariant · 24,562 312×36
  menuitem · "Gym" bodyLarge onSurface | "Moves to tomorrow at 11:30 AM" bodyMedium onSurfaceVariant · icon event_upcoming onSurfaceVariant · 0,616 390×60
  menuitem · "Write project report" bodyLarge onSurface | "Due today. Moves to tomorrow at 11:30 AM" bodyMedium onSurfaceVariant · icon event_upcoming onSurfaceVariant · 0,676 390×60
  menuitem · "Nothing, do it later" bodyLarge onSurface | "Tomorrow at 11:30 AM" bodyMedium onSurfaceVariant · icon schedule onSurfaceVariant · 0,736 390×60
```

## Split into parts
Board `DayHome-Split.dc.html`, state `split` of `DayHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,568 390×276
  heading · "Split into parts" headlineSmall onSurface · 24,606 155×28
  text · "Write project report · 1 h 30 m" bodyMedium onSurfaceVariant · 24,642 185×16
  menuitem · "2 parts of 45 m" bodyLarge onSurface | "Today at 11:15 AM and 5:00 PM" bodyMedium onSurfaceVariant · icon call_split onSurfaceVariant · 0,676 390×60
  menuitem · "3 parts of 30 m" bodyLarge onSurface | "Today at 11:15 AM, 12:15 PM and 5:00 PM" bodyMedium onSurfaceVariant · icon call_split onSurfaceVariant · 0,736 390×60
```

## A long task in two parts
Board `DayHome-Parts.dc.html`, state `parts` of `DayHome`

```text
Like "Lighter day, new plan", with these changes
+ heading · "1 task moves" headlineMedium onSurface · 24,89 166×33
+ text · "1 task goes to a later day. Nothing is saved yet." bodyLarge onSurfaceVariant · 24,130 333×19
+ text · "3:05 PM" bodySmall primary · 24,177 51×14
+ text · "3:05 PM" bodySmall onSurfaceVariant · 24,214 51×14
+   button · "Write the yearly report" labelLarge onPrimaryContainer | "2 h 30 m · Part 1 of 2" bodySmall onPrimaryContainer · says "Write the yearly report, 3:05 PM, 2 h 30 m" · 93,201 224×102
+ text · "3 h 30 m free" bodyMedium onSurfaceVariant · 284,340 82×16
+   button · "Write the yearly report" labelLarge onPrimaryContainer | "2 h 30 m · Part 2 of 2" bodySmall onPrimaryContainer · says "Write the yearly report, 2:00 PM, 2 h 30 m" · 93,589 224×102
- heading · "2 tasks move"
- text · "2 tasks go to a later day. Nothing is saved yet."
- text · "10:40 AM"
- text · "11:00 AM"
- button [disabled] · "Call the bank" | "15 m" · says "Call the bank, 11:00 AM, 15 m"
- text · "11:15 AM"
- button [disabled] · "Write project report" | "1 h 30 m" · says "Write project report, 11:15 AM, 1 h 30 m"
- button [disabled] · "Doctor visit" | "1 h · Calendar" · says "Doctor visit, 2:00 PM, 1 h"
- text · "3:00 PM"
- button [disabled] · "3 h free" · says "Add a task at 3:00 PM, 3 h free"
- text · "4 h 15 m free"
- text · "11:30 AM"
- button [disabled] · "Gym" | "1 h · was today 4:00 PM" · says "Gym, 11:30 AM, 1 h"
- button [disabled] · "Buy groceries" | "45 m · was today 3:00 PM" · says "Buy groceries, 2:00 PM, 45 m"
```

## Small jobs together
Board `DayHome-SmallJobs.dc.html`, state `jobs` of `DayHome`

```text
text · "New plan" titleLarge onSurface · 24,43 91×25
heading · "3 tasks move" headlineMedium onSurface · 24,89 166×33
text · "Nothing is saved yet." bodyLarge onSurfaceVariant · 24,130 148×19
text · "3:00 PM" bodySmall onSurfaceVariant · 24,190 51×14
box · fill primaryContainer, r12 · 92,176 274×62
  button [disabled] · "Buy groceries" labelLarge onPrimaryContainer | "45 m" bodySmall onPrimaryContainer · says "Buy groceries, 3:00 PM, 45 m" · 93,177 272×60
text · "3:05 PM" bodySmall primary · 24,243 51×14
box · fill primary, r4 · 92,246 8×8
box · fill primary · 100,249 266×2
text · "4:00 PM" bodySmall onSurfaceVariant · 24,288 51×14
box · fill primaryContainer, r12 · 92,274 274×68
  button [disabled] · "Gym" labelLarge onPrimaryContainer | "1 h" bodySmall onPrimaryContainer · says "Gym, 4:00 PM, 1 h" · 93,275 272×66
text · "5:00 PM" bodySmall onSurfaceVariant · 24,360 51×14
box · fill primaryContainer, r12 · 92,346 274×56
  button · "3 small jobs" labelLarge onPrimaryContainer | "25 m" bodySmall onPrimaryContainer · says "3 small jobs, 5:00 PM, 25 m" · 93,347 224×54
  icon · icon checklist onPrimaryContainer · 331,364 20×20
text · "5:25 PM" bodySmall onSurfaceVariant · 24,423 51×14
button [disabled] · "35 m free" bodyMedium onSurfaceVariant · says "Add a task at 5:25 PM, 35 m free" · 92,406 274×48
button · "Cancel" labelLarge primary · border 1 outline, r24 · 24,676 164×48
button · "Apply" labelLarge white · fill primary, r24 · 204,676 162×48
box · says "Main" · fill surfaceContainer · 0,740 390×80
  button · "Today" labelMedium onSurface · icon today(filled) onSurface · 8,740 94×80
  button · "Calendar" labelMedium onSurfaceVariant · icon calendar_month onSurfaceVariant · 102,740 94×80
  button · "Tasks" labelMedium onSurfaceVariant · icon checklist onSurfaceVariant · 195,740 94×80
  button · "Insights" labelMedium onSurfaceVariant · icon bar_chart onSurfaceVariant · 288,740 94×80
```

## Small jobs, one by one
Board `DayHome-JobList.dc.html`, state `jobList` of `DayHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,448 390×396
  heading · "3 small jobs" headlineSmall onSurface · 24,486 129×28
  text · "5:00 PM · 25 m · 1 done" bodyMedium onSurfaceVariant · 24,522 147×16
  checkbox [on] · "Reply to Ana" bodyLarge onSurface | "5 m" bodyMedium onSurfaceVariant · icon check_circle primary · 0,556 390×60
  checkbox · "Book a table" bodyLarge onSurface | "10 m" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,616 390×60
  checkbox · "Renew the library card" bodyLarge onSurface | "10 m" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,676 390×60
  menuitem · "Take them apart" bodyLarge onSurface | "Each one gets its own place" bodyMedium onSurfaceVariant · icon call_split onSurfaceVariant · 0,736 390×60
```

## Moved 3 times
Board `DayHome-Moved.dc.html`, state `moved` of `DayHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,456 390×388
  heading · "Is Buy groceries too much?" headlineSmall onSurface · 24,494 288×28
  text · "It has moved 3 times. What would help?" bodyMedium onSurfaceVariant · 24,530 247×16
  menuitem · "Make it shorter" bodyLarge onSurface | "20 m, today at 3:00 PM" bodyMedium onSurfaceVariant · icon compress onSurfaceVariant · 0,564 390×60
  menuitem · "Pick a time" bodyLarge onSurface · icon schedule onSurfaceVariant · 0,624 390×56
  menuitem · "Keep it in Waiting" bodyLarge onSurface | "Without a time, in Tasks" bodyMedium onSurfaceVariant · icon hourglass_empty onSurfaceVariant · 0,680 390×60
  menuitem · "Let it go" bodyLarge onSurface · icon delete onSurfaceVariant · 0,740 390×56
```

## Share this day
Board `DayHome-Share.dc.html`, state `share` of `DayHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,120 390×724
  heading · "Share this day" headlineSmall onSurface · 24,158 150×28
  text · "As" labelLarge onSurfaceVariant · 24,214 16×16
  button · "Text" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 61×32 · 24,232 61×48
  button [on] · "Image" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 91×32 · 93,232 91×48
  box · fill surface, border 1 outlineVariant, r16 · 24,288 342×332
    text · "Tue, Dec 29" labelLarge onSurface · 40,306 73×16
    text · "9:00 AM" 400 12/28 onSurfaceVariant · 40,339 51×14
    box · fill primaryContainer, r8 · 108,332 242×28
      text · "Reply to emails ✓" 500 12/28 onPrimaryContainer · 120,339 96×14
    text · "9:30 AM" 400 12/28 onSurfaceVariant · 40,371 51×14
    box · fill primaryContainer, r8 · 108,364 242×28
      text · "Plan the week ✓" 500 12/28 onPrimaryContainer · 120,371 89×14
    text · "10:00 AM" 400 12/28 onSurfaceVariant · 40,403 58×14
    box · fill tertiaryContainer, r8 · 108,396 242×28
      text · "Team call" 500 12/28 onTertiaryContainer · 120,403 52×14
    text · "11:00 AM" 400 12/28 onSurfaceVariant · 40,435 58×14
    box · fill primaryContainer, r8 · 108,428 242×28
      text · "Call the bank" 500 12/28 onPrimaryContainer · 120,435 70×14
    text · "11:15 AM" 400 12/28 onSurfaceVariant · 40,467 58×14
    box · fill primaryContainer, r8 · 108,460 242×28
      text · "Write project report" 500 12/28 onPrimaryContainer · 120,467 104×14
    text · "1:00 PM" 400 12/28 onSurfaceVariant · 40,499 51×14
    box · fill surfaceContainerHighest, r8 · 108,492 242×28
      text · "Lunch" 500 12/28 onSurface · 120,499 33×14
    text · "2:00 PM" 400 12/28 onSurfaceVariant · 40,531 51×14
    box · fill tertiaryContainer, r8 · 108,524 242×28
      text · "Doctor visit" 500 12/28 onTertiaryContainer · 120,531 61×14
    text · "3:00 PM" 400 12/28 onSurfaceVariant · 40,563 51×14
    box · fill primaryContainer, r8 · 108,556 242×28
      text · "Buy groceries" 500 12/28 onPrimaryContainer · 120,563 73×14
    text · "4:00 PM" 400 12/28 onSurfaceVariant · 40,595 51×14
    box · fill primaryContainer, r8 · 108,588 242×28
      text · "Gym" 500 12/28 onPrimaryContainer · 120,595 25×14
  switch [on] · "Show names" bodyLarge onSurface · 0,628 390×56
  icon · icon person primary · 24,700 24×24
  text · "You choose who gets it." bodyMedium onSurface · 60,704 148×16
  button · "Share" labelLarge white · fill primary, r24 · 24,748 342×48
```
