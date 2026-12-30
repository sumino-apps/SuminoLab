# Screen reference 08: Plan your week

> Made by a script from the finished boards. Behavior, logic and rules: `../features/08-plan-your-week.md`. How to read these lines: `README.md` in this folder.

## What matters
Board `WeekPlan.dc.html`

```text
button · icon close onSurface · says "Close" · 4,32 48×48
text · "Plan your week" titleLarge onSurface · 56,42 270×28
text · "1 of 2" labelLarge onSurfaceVariant · 330,48 36×16
heading · "What matters this week?" headlineMedium onSurface · 24,97 306×33
text · "Move up to 3 tasks to the top. They get the best times." bodyLarge onSurfaceVariant · 24,138 302×43
heading · "First" titleMedium onSurface · 24,208 32×24
text · "2 of 3" bodyMedium onSurfaceVariant · 330,212 36×16
box · fill primaryContainer, r16 · 24,244 342×184
  box · fill white, r16 · 40,260 32×32
    text · "1" labelLarge primary · 52,266 8×20
  text · "Write the team update" titleMedium onPrimaryContainer · 88,256 158×19
  text · "45 m · Work · Due Wed" bodyMedium onPrimaryContainer · 88,280 140×16
  button · icon arrow_downward onPrimaryContainer · says "Move Write the team update down" · 318,252 48×48
  box · fill white, r16 · 40,324 32×32
    text · "2" labelLarge primary · 52,330 8×20
  text · "Prepare the demo" titleMedium onPrimaryContainer · 88,320 127×19
  text · "2 h · Work · Due Fri" bodyMedium onPrimaryContainer · 88,344 116×16
  button · icon arrow_downward onPrimaryContainer · says "Move Prepare the demo down" · 318,316 48×48
  box · border 1 onPrimaryContainer dashed, r16 · 40,384 32×32
    text · "3" labelLarge onPrimaryContainer · 52,390 8×20
  text · "Room for 1 more" bodyMedium onPrimaryContainer · 88,392 105×16
heading · "Then the rest" titleMedium onSurface · 24,452 342×24
box · border 1 outlineVariant, r12 · 24,488 342×56
  checkbox [on] · "Call the landlord" labelLarge onSurface | "15 m · Home · Due Thu" bodySmall onSurface · icon check_box(filled) primary · says "Call the landlord, 15 m · Home · Due Thu" · 25,489 292×54
  button · icon arrow_upward primary · says "Put Call the landlord first" · 317,492 48×48
box · border 1 outlineVariant, r12 · 24,552 342×56
  checkbox [on] · "Read chapter 4" labelLarge onSurface | "1 h · Study" bodySmall onSurface · icon check_box(filled) primary · says "Read chapter 4, 1 h · Study" · 25,553 292×54
  button · icon arrow_upward primary · says "Put Read chapter 4 first" · 317,556 48×48
box · border 1 outlineVariant, r12 · 24,616 342×56
  checkbox [on] · "Order printer ink" labelLarge onSurface | "15 m · Work" bodySmall onSurface · icon check_box(filled) primary · says "Order printer ink, 15 m · Work" · 25,617 292×54
  button · icon arrow_upward primary · says "Put Order printer ink first" · 317,620 48×48
box · border 1 outlineVariant, r12 · 24,680 342×56
  checkbox [on] · "Return library books" labelLarge onSurface | "30 m · Home" bodySmall onSurface · icon check_box(filled) primary · says "Return library books, 30 m · Home" · 25,681 292×54
  button · icon arrow_upward primary · says "Put Return library books first" · 317,684 48×48
box · border 1 outlineVariant, r12 · 24,744 342×56
  checkbox · "Research a new laptop" labelLarge onSurfaceVariant | "45 m" bodySmall onSurfaceVariant · icon check_box_outline_blank onSurfaceVariant · says "Research a new laptop, 45 m" · 25,745 292×54
  button · icon arrow_upward primary · says "Put Research a new laptop first" · 317,748 48×48
box · border 1 outlineVariant, r12 · 24,808 342×56
  checkbox · "Clean the garage" labelLarge onSurfaceVariant | "1 h 30 m · Home" bodySmall onSurfaceVariant · icon check_box_outline_blank onSurfaceVariant · says "Clean the garage, 1 h 30 m · Home" · 25,809 292×54
  button · icon arrow_upward primary · says "Put Clean the garage first" · 317,812 48×48
button · "Add something new" labelLarge primary · icon add primary · 24,872 342×48
text · "4 h 45 m picked" bodyMedium onSurfaceVariant · 24,706 98×16
text · "Room for 24 h 30 m" bodyMedium onSurfaceVariant · 243,706 123×16
progressbar · says "Time picked" · fill surfaceContainerHighest, r4 · 24,732 342×8
  box · fill primary, r4 · 24,732 66×8
button · "See your week" labelLarge white · fill primary, r24 · 24,756 342×48
```

## Only 3 can be first
Board `WeekPlan-Limit.dc.html`, state `limit` of `WeekPlan`

```text
Like "What matters", with these changes
+ text · "3 of 3" bodyMedium onSurfaceVariant · 330,212 36×16
+   text · "Read chapter 4" titleMedium onPrimaryContainer · 88,384 108×19
+   text · "1 h · Study" bodyMedium onPrimaryContainer · 88,408 65×16
+   button · icon arrow_downward onPrimaryContainer · says "Move Read chapter 4 down" · 318,380 48×48
+ status · fill inverseSurface, r4 · 24,648 342×48
+   text · "Only 3 can be first" bodyMedium inverseOnSurface · 40,664 111×16
- text · "2 of 3"
- box
- text · "Room for 1 more"
- checkbox [on] · "Read chapter 4" | "1 h · Study" · icon check_box(filled) · says "Read chapter 4, 1 h · Study"
- button · icon arrow_upward · says "Put Read chapter 4 first"
```

## New plan
Board `WeekPlan-Preview.dc.html`, state `preview` of `WeekPlan`

```text
button · icon close onSurface · says "Close" · 4,32 48×48
text · "Plan your week" titleLarge onSurface · 56,42 270×28
text · "2 of 2" labelLarge onSurfaceVariant · 330,48 36×16
heading · "Here is your week" headlineMedium onSurface · 24,97 220×33
text · "6 tasks placed. Nothing is saved yet." bodyLarge onSurfaceVariant · 24,138 259×19
group · says "How full" · border 1 outline, r20 · 24,184 342×40
  button · "Light" labelLarge onSurface · 25,185 113×38
  button [on] · "Normal" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer · 138,185 114×38
  button · "Full" labelLarge onSurface · 251,185 114×38
button · "S" labelMedium onSurfaceVariant | "3" labelLarge onSurfaceVariant | "Free" bodySmall onSurfaceVariant · says "Sun, Jan 3, kept free" · 16,240 51×84
button [on] · "M" labelMedium onSurfaceVariant | "4" labelLarge onSecondaryContainer · says "Mon, Jan 4, 3 h 45 m free" · 67,240 51×84
button [on] · "T" labelMedium onSurfaceVariant | "5" labelLarge onSecondaryContainer · says "Tue, Jan 5, 6 h free" · 118,240 51×84
button [on] · "W" labelMedium onSurfaceVariant | "6" labelLarge onSecondaryContainer · says "Wed, Jan 6, 6 h 30 m free" · 169,240 51×84
button [on] · "T" labelMedium onSurfaceVariant | "7" labelLarge onSecondaryContainer · says "Thu, Jan 7, 6 h 45 m free" · 221,240 51×84
button [on] · "F" labelMedium onSurfaceVariant | "8" labelLarge onSecondaryContainer · says "Fri, Jan 8, 5 h free" · 272,240 51×84
button · "S" labelMedium onSurfaceVariant | "9" labelLarge onSurfaceVariant | "Free" bodySmall onSurfaceVariant · says "Sat, Jan 9, kept free" · 323,240 51×84
text · "Leaves some room for things that come up. Tap a day to keep it free." bodyMedium onSurfaceVariant · 24,326 334×36
heading · "Mon, Jan 4" titleMedium onSurface · 24,386 79×19
text · "3 h 45 m free" bodyMedium onSurfaceVariant · 284,388 82×16
text · "9:00 AM" bodySmall onSurfaceVariant · 24,434 51×14
button · "Write the team update" labelLarge onPrimaryContainer | "45 m · Work · Due Wed" bodySmall onPrimaryContainer | "1" labelLarge primary · says "Write the team update, number 1, Mon, Jan 4, 9:00 AM" · fill primaryContainer, r12 · 92,420 274×56
text · "2:00 PM" bodySmall onSurfaceVariant · 24,494 51×14
button · "Prepare the demo" labelLarge onPrimaryContainer | "2 h · Work · Due Fri" bodySmall onPrimaryContainer | "2" labelLarge primary · says "Prepare the demo, number 2, Mon, Jan 4, 2:00 PM" · fill primaryContainer, r12 · 92,480 274×56
heading · "Tue, Jan 5" titleMedium onSurface · 24,558 74×19
text · "6 h free" bodyMedium onSurfaceVariant · 319,560 47×16
text · "9:00 AM" bodySmall onSurfaceVariant · 24,606 51×14
button · "Call the landlord" labelLarge onPrimaryContainer | "15 m · Home · Due Thu" bodySmall onPrimaryContainer · says "Call the landlord, Tue, Jan 5, 9:00 AM" · fill primaryContainer, r12 · 92,592 274×56
text · "10:15 AM" bodySmall onSurfaceVariant · 24,666 58×14
button · "Read chapter 4" labelLarge onPrimaryContainer | "1 h · Study" bodySmall onPrimaryContainer · says "Read chapter 4, Tue, Jan 5, 10:15 AM" · fill primaryContainer, r12 · 92,652 274×56
heading · "Wed, Jan 6" titleMedium onSurface · 24,730 78×19
text · "6 h 30 m free" bodyMedium onSurfaceVariant · 284,732 82×16
text · "9:00 AM" bodySmall onSurfaceVariant · 24,778 51×14
button · "Return library books" labelLarge onPrimaryContainer | "30 m · Home" bodySmall onPrimaryContainer · says "Return library books, Wed, Jan 6, 9:00 AM" · fill primaryContainer, r12 · 92,764 274×56
heading · "Thu, Jan 7" titleMedium onSurface · 24,842 75×19
text · "6 h 45 m free" bodyMedium onSurfaceVariant · 284,844 82×16
text · "9:30 AM" bodySmall onSurfaceVariant · 24,890 51×14
button · "Order printer ink" labelLarge onPrimaryContainer | "15 m · Work" bodySmall onPrimaryContainer · says "Order printer ink, Thu, Jan 7, 9:30 AM" · fill primaryContainer, r12 · 92,876 274×56
button · "Back" labelLarge primary · border 1 outline, r24 · 24,756 168×48
button · "Apply" labelLarge white · fill primary, r24 · 200,756 166×48
```

## Light week
Board `WeekPlan-Light.dc.html`, state `light` of `WeekPlan`

```text
Like "New plan", with these changes
+   button [on] · "Light" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer · 25,185 113×38
+   button · "Normal" labelLarge onSurface · 138,185 114×38
+ button · "W" labelMedium onSurfaceVariant | "6" labelLarge onSurfaceVariant | "Free" bodySmall onSurfaceVariant · says "Wed, Jan 6, kept free" · 169,240 51×84
+ button [on] · "T" labelMedium onSurfaceVariant | "7" labelLarge onSecondaryContainer · says "Thu, Jan 7, 6 h 15 m free" · 221,240 51×84
+ button · "F" labelMedium onSurfaceVariant | "8" labelLarge onSurfaceVariant | "Free" bodySmall onSurfaceVariant · says "Fri, Jan 8, kept free" · 272,240 51×84
+ text · "Keeps about half of each day free. Tap a day to keep it free." bodyMedium onSurfaceVariant · 24,326 335×36
+ text · "6 h 15 m free" bodyMedium onSurfaceVariant · 284,732 82×16
+ button · "Return library books" labelLarge onPrimaryContainer | "30 m · Home" bodySmall onPrimaryContainer · says "Return library books, Thu, Jan 7, 9:30 AM" · fill primaryContainer, r12 · 92,764 274×56
+ text · "10:00 AM" bodySmall onSurfaceVariant · 24,838 58×14
+ button · "Order printer ink" labelLarge onPrimaryContainer | "15 m · Work" bodySmall onPrimaryContainer · says "Order printer ink, Thu, Jan 7, 10:00 AM" · fill primaryContainer, r12 · 92,824 274×56
- button · "Light"
- button [on] · "Normal" · icon check
- button [on] · "W" | "6" · says "Wed, Jan 6, 6 h 30 m free"
- button [on] · "T" | "7" · says "Thu, Jan 7, 6 h 45 m free"
- button [on] · "F" | "8" · says "Fri, Jan 8, 5 h free"
- text · "Leaves some room for things that come up. Tap a day to keep it free."
- heading · "Wed, Jan 6"
- text · "6 h 30 m free"
- button · "Return library books" | "30 m · Home" · says "Return library books, Wed, Jan 6, 9:00 AM"
- text · "6 h 45 m free"
- button · "Order printer ink" | "15 m · Work" · says "Order printer ink, Thu, Jan 7, 9:30 AM"
```

## Move one task
Board `WeekPlan-Move.dc.html`, state `move` of `WeekPlan` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,332 390×512
  heading · "Read chapter 4" headlineSmall onSurface · 24,370 161×28
  text · "Tue, Jan 5, 10:15 AM" bodyMedium onSurfaceVariant · 24,406 129×16
  radio · "Mon, Jan 4" bodyLarge onSurface | "3 h 45 m free" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,436 390×60
  radio [on] · "Tue, Jan 5" bodyLarge onSurface | "6 h free" bodyMedium onSurfaceVariant · icon radio_button_checked primary · 0,496 390×60
  radio · "Wed, Jan 6" bodyLarge onSurface | "6 h 30 m free" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,556 390×60
  radio · "Thu, Jan 7" bodyLarge onSurface | "6 h 45 m free" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,616 390×60
  radio · "Fri, Jan 8" bodyLarge onSurface | "5 h free" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,676 390×60
  radio · "Waiting" bodyLarge onSurface | "Not this week" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,736 390×60
  box · fill onSurface, r2 · 141,830 108×4
```

## Week is set
Board `WeekPlan-Set.dc.html`, state `done` of `WeekPlan`

```text
text · "Plan your week" titleLarge onSurface · 4,42 358×28
heading · "Your week is set" headlineMedium onSurface · 24,97 202×33
text · "6 tasks, 4 h 45 m of new work." bodyLarge onSurfaceVariant · 24,138 215×19
heading · "First this week" titleMedium onSurface · 24,184 342×24
text · "Mon" bodySmall onSurfaceVariant · 24,234 22×14
button [disabled] · "Write the team update" labelLarge onPrimaryContainer | "9:00 AM · 45 m" bodySmall onPrimaryContainer | "1" labelLarge primary · says "Write the team update, number 1, Mon, Jan 4, 9:00 AM" · fill primaryContainer, r12 · 92,220 274×56
text · "Mon" bodySmall onSurfaceVariant · 24,294 22×14
button [disabled] · "Prepare the demo" labelLarge onPrimaryContainer | "2:00 PM · 2 h" bodySmall onPrimaryContainer | "2" labelLarge primary · says "Prepare the demo, number 2, Mon, Jan 4, 2:00 PM" · fill primaryContainer, r12 · 92,280 274×56
box · fill surfaceContainerHighest, r12 · 24,360 342×80
  icon · icon event_available onSurface · 40,376 24×48
  text · "Thursday has the most room: 6 h 45 m. Keep it for surprises." bodyLarge onSurface · 80,378 217×43
button · "Undo" labelLarge primary · border 1 outline, r24 · 24,756 168×48
button · "Done" labelLarge white · fill primary, r24 · 200,756 166×48
```

## Not enough room
Board `WeekPlan-Tight.dc.html`, state `tight` of `WeekPlan`

```text
button · icon close onSurface · says "Close" · 4,32 48×48
text · "Plan your week" titleLarge onSurface · 56,42 270×28
text · "2 of 2" labelLarge onSurfaceVariant · 330,48 36×16
heading · "Here is your week" headlineMedium onSurface · 24,97 220×33
text · "7 tasks placed, 1 still waits. Nothing is saved yet." bodyLarge onSurfaceVariant · 24,138 271×43
group · says "How full" · border 1 outline, r20 · 24,208 342×40
  button [on] · "Light" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer · 25,209 113×38
  button · "Normal" labelLarge onSurface · 138,209 114×38
  button · "Full" labelLarge onSurface · 251,209 114×38
button · "S" labelMedium onSurfaceVariant | "3" labelLarge onSurfaceVariant | "Free" bodySmall onSurfaceVariant · says "Sun, Jan 3, kept free" · 16,264 51×84
button [on] · "M" labelMedium onSurfaceVariant | "4" labelLarge onSecondaryContainer · says "Mon, Jan 4, 3 h 15 m free" · 67,264 51×84
button · "T" labelMedium onSurfaceVariant | "5" labelLarge onSurfaceVariant | "Free" bodySmall onSurfaceVariant · says "Tue, Jan 5, kept free" · 118,264 51×84
button [on] · "W" labelMedium onSurfaceVariant | "6" labelLarge onSecondaryContainer · says "Wed, Jan 6, 3 h 30 m free" · 169,264 51×84
button · "T" labelMedium onSurfaceVariant | "7" labelLarge onSurfaceVariant | "Free" bodySmall onSurfaceVariant · says "Thu, Jan 7, kept free" · 221,264 51×84
button · "F" labelMedium onSurfaceVariant | "8" labelLarge onSurfaceVariant | "Free" bodySmall onSurfaceVariant · says "Fri, Jan 8, kept free" · 272,264 51×84
button · "S" labelMedium onSurfaceVariant | "9" labelLarge onSurfaceVariant | "Free" bodySmall onSurfaceVariant · says "Sat, Jan 9, kept free" · 323,264 51×84
text · "Keeps about half of each day free. Tap a day to keep it free." bodyMedium onSurfaceVariant · 24,350 335×36
heading · "Mon, Jan 4" titleMedium onSurface · 24,410 79×19
text · "3 h 15 m free" bodyMedium onSurfaceVariant · 284,412 82×16
text · "9:00 AM" bodySmall onSurfaceVariant · 24,458 51×14
button · "Write the team update" labelLarge onPrimaryContainer | "45 m · Work · Due Wed" bodySmall onPrimaryContainer | "1" labelLarge primary · says "Write the team update, number 1, Mon, Jan 4, 9:00 AM" · fill primaryContainer, r12 · 92,444 274×56
text · "10:30 AM" bodySmall onSurfaceVariant · 24,518 58×14
button · "Return library books" labelLarge onPrimaryContainer | "30 m · Home" bodySmall onPrimaryContainer · says "Return library books, Mon, Jan 4, 10:30 AM" · fill primaryContainer, r12 · 92,504 274×56
text · "2:00 PM" bodySmall onSurfaceVariant · 24,578 51×14
button · "Prepare the demo" labelLarge onPrimaryContainer | "2 h · Work · Due Fri" bodySmall onPrimaryContainer | "2" labelLarge primary · says "Prepare the demo, number 2, Mon, Jan 4, 2:00 PM" · fill primaryContainer, r12 · 92,564 274×56
heading · "Wed, Jan 6" titleMedium onSurface · 24,642 78×19
text · "3 h 30 m free" bodyMedium onSurfaceVariant · 284,644 82×16
text · "9:00 AM" bodySmall onSurfaceVariant · 24,690 51×14
button · "Call the landlord" labelLarge onPrimaryContainer | "15 m · Home · Due Thu" bodySmall onPrimaryContainer · says "Call the landlord, Wed, Jan 6, 9:00 AM" · fill primaryContainer, r12 · 92,676 274×56
text · "9:15 AM" bodySmall onSurfaceVariant · 24,750 51×14
button · "Read chapter 4" labelLarge onPrimaryContainer | "1 h · Study" bodySmall onPrimaryContainer · says "Read chapter 4, Wed, Jan 6, 9:15 AM" · fill primaryContainer, r12 · 92,736 274×56
text · "11:30 AM" bodySmall onSurfaceVariant · 24,810 58×14
button · "Clean the garage" labelLarge onPrimaryContainer | "1 h 30 m · Home" bodySmall onPrimaryContainer · says "Clean the garage, Wed, Jan 6, 11:30 AM" · fill primaryContainer, r12 · 92,796 274×56
text · "2:00 PM" bodySmall onSurfaceVariant · 24,870 51×14
button · "Research a new laptop" labelLarge onPrimaryContainer | "45 m" bodySmall onPrimaryContainer · says "Research a new laptop, Wed, Jan 6, 2:00 PM" · fill primaryContainer, r12 · 92,856 274×56
heading · "Still waiting" titleMedium onSurface · 24,934 83×19
text · "15 m" bodyMedium onSurfaceVariant · 334,936 32×16
button · "Order printer ink" labelLarge onSurface | "15 m · Work" bodySmall onSurface · says "Order printer ink, waiting" · border 1 outline, r12 · 92,968 274×56
button · "Back" labelLarge primary · border 1 outline, r24 · 24,756 168×48
button · "Apply" labelLarge white · fill primary, r24 · 200,756 166×48
```

## Nothing left over
Board `WeekPlan-Nothing.dc.html`, state `nothing` of `WeekPlan`

```text
button · icon close onSurface · says "Close" · 4,32 48×48
text · "Plan your week" titleLarge onSurface · 56,42 270×28
text · "1 of 2" labelLarge onSurfaceVariant · 330,48 36×16
heading · "Nothing is left over" headlineMedium onSurface · 24,97 235×33
text · "Add something new, or go on to see your week." bodyLarge onSurfaceVariant · 24,138 334×19
button · "Add something new" labelLarge primary · icon add primary · 24,184 342×48
text · "Nothing picked" bodyMedium onSurfaceVariant · 24,706 94×16
text · "Room for 24 h 30 m" bodyMedium onSurfaceVariant · 243,706 123×16
progressbar · says "Time picked" · fill surfaceContainerHighest, r4 · 24,732 342×8
button · "See your week" labelLarge white · fill primary, r24 · 24,756 342×48
```
