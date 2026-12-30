# Screen reference 02: Onboarding

> Made by a script from the finished boards. Behavior, logic and rules: `../features/02-onboarding.md`. How to read these lines: `README.md` in this folder.

## Messy day
Board `FirstDay.dc.html`

```text
button · "Skip" labelLarge primary · 323,32 59×48
heading · "Days get messy." headlineMedium onSurface · 24,89 202×33
text · "Calls run over. Things pile up." bodyLarge onSurfaceVariant · 24,134 207×19
box · fill primaryContainer, r20 · 33,213 265×103
  text · "Gym" titleMedium onPrimaryContainer · 53,264 35×23
box · fill tertiaryContainer, r20 · 85,287 264×99
  text · "Team call" titleMedium onTertiaryContainer · 105,314 71×26
box · fill primaryContainer, r20 · 29,373 263×94
  text · "Report" titleMedium onPrimaryContainer · 49,416 50×23
box · fill surfaceContainerHighest, r20 · 89,449 265×103
  text · "Lunch" titleMedium onSurface · 109,476 45×24
box · fill primaryContainer, r20 · 33,535 264×99
  text · "Groceries" titleMedium onPrimaryContainer · 53,579 70×26
box · fill tertiaryContainer, r20 · 86,623 262×90
  text · "Dentist" titleMedium onTertiaryContainer · 105,650 52×23
button · "Tidy it up" labelLarge white · fill primary, r24 · 24,748 342×48
box · fill onSurface, r2 · 141,830 108×4
```

## Tidy day
Board `FirstDay-Tidy.dc.html`, state `tidy` of `FirstDay`

```text
Like "Messy day", with these changes
+ heading · "That’s the idea." headlineMedium onSurface · 24,89 188×33
+ text · "Your day changes. Your plan keeps up." bodyLarge onSurfaceVariant · 24,134 273×19
+ box · border 1 outlineVariant, r12 · 24,180 342×544
+   text · "1 h" bodySmall onPrimaryContainer · 317,223 16×14
+   text · "1 h" bodySmall onTertiaryContainer · 317,291 16×14
+   text · "2 h" bodySmall onPrimaryContainer · 317,394 16×14
+   text · "1 h" bodySmall onSurface · 317,496 16×14
+   text · "1 h 30 m" bodySmall onPrimaryContainer · 287,582 46×14
+   text · "1 h" bodySmall onTertiaryContainer · 317,667 16×14
+ button · "Try it with my day" labelLarge white · fill primary, r24 · 24,748 342×48
- heading · "Days get messy."
- text · "Calls run over. Things pile up."
- button · "Tidy it up"
```

## Your hours
Board `FirstDay-Hours.dc.html`, state `hours` of `FirstDay`

```text
button · icon arrow_back onSurface · says "Back" · 4,32 48×48
button · "Skip" labelLarge primary · 323,32 59×48
heading · "When is your day?" headlineMedium onSurface · 24,89 224×33
text · "Drag the edges to change it." bodyLarge onSurfaceVariant · 24,134 199×19
box · border 1 outlineVariant, r12 · 24,180 342×488
box · fill primaryContainer, r12 · 92,292 258×216
  text · "9 h" displaySmall onPrimaryContainer · 196,379 49×42
slider · "9:00 AM" titleMedium onPrimaryContainer · icon drag_handle onPrimaryContainer · says "Day starts" · 92,292 258×48
slider · "6:00 PM" titleMedium onPrimaryContainer · icon drag_handle onPrimaryContainer · says "Day ends" · 92,460 258×48
button · "Night shift" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 100×32 · 24,684 100×48
button · "Continue" labelLarge white · fill primary, r24 · 24,748 342×48
box · fill onSurface, r2 · 141,830 108×4
```

## Add tasks
Board `FirstDay-Add.dc.html`, state `add` of `FirstDay`

```text
button · icon arrow_back onSurface · says "Back" · 4,32 48×48
button · "Skip" labelLarge primary · 323,32 59×48
heading · "What’s on today?" headlineMedium onSurface · 24,89 211×33
text · "5 h still free" bodyLarge onSurfaceVariant · 24,134 83×19
box · border 1 outlineVariant, r12 · 24,180 342×440
box · fill surfaceContainerHighest, r12 · 92,378 258×43
  text · "Lunch" labelLarge onSurface · 109,392 38×16
  text · "1 h" bodySmall onSurface · 317,393 16×14
box · fill primaryContainer, r9 · 92,197 258×21
  text · "Emails" labelLarge onPrimaryContainer · 109,199 42×16
  text · "30 m" bodySmall onPrimaryContainer · 306,200 27×14
box · fill primaryContainer, r12 · 92,220 258×66
  text · "Report" labelLarge onPrimaryContainer · 109,245 42×16
  text · "1 h 30 m" bodySmall onPrimaryContainer · 287,246 46×14
box · fill primaryContainer, r12 · 92,288 258×43
  text · "Gym" labelLarge onPrimaryContainer · 109,301 29×16
  text · "1 h" bodySmall onPrimaryContainer · 317,302 16×14
button · "Add your own" labelLarge onSurfaceVariant · icon add onSurfaceVariant · border 1 outline, r8, drawn 138×32 · 24,636 138×48
button [on] · "Lunch" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 90×32 · 170,636 90×48
button [on] · "Emails" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 94×32 · 268,636 94×48
button [on] · "Gym" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 81×32 · 24,684 81×48
button · "Groceries" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 94×32 · 113,684 94×48
button [on] · "Report" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 94×32 · 215,684 94×48
button · "Continue" labelLarge white · fill primary, r24 · 24,748 342×48
box · fill onSurface, r2 · 141,830 108×4
```

## Surprise
Board `FirstDay-Surprise.dc.html`, state `surprise` of `FirstDay`

```text
Like "Add tasks", with these changes
+ heading · "Then this happens." headlineMedium onSurface · 24,89 236×33
+ text · "A call lands on Report." bodyLarge onSurfaceVariant · 24,134 160×19
+ box · fill surface, border 1 outline, r12 · 83,229 261×92
+ box · fill tertiaryContainer, r12 · 99,228 260×64
+   text · "Surprise call" labelLarge onTertiaryContainer · 117,248 78×19
+ button · "Replan" labelLarge white · icon event_repeat white · fill primary, r24 · 24,748 342×48
- heading · "What’s on today?"
- text · "5 h still free"
- button · "Add your own" · icon add
- button [on] · "Lunch" · icon check
- button [on] · "Emails" · icon check
- button [on] · "Gym" · icon check
- button · "Groceries"
- button [on] · "Report" · icon check
- button · "Continue"
```

## Sorted
Board `FirstDay-Sorted.dc.html`, state `sorted` of `FirstDay`

```text
Like "Surprise", with these changes
+ heading · "Sorted." headlineMedium onSurface · 24,89 90×33
+ text · "1 task moved. The call was only a test." bodyLarge onSurfaceVariant · 24,134 273×19
+   text · "was 9:30 AM" bodySmall onPrimaryContainer · 264,516 69×14
+ button · "Undo" labelLarge primary · border 1 outline, r24 · 24,748 168×48
+ button · "Open my day" labelLarge white · fill primary, r24 · 200,748 166×48
- button · "Skip"
- heading · "Then this happens."
- text · "A call lands on Report."
- box
- text · "1 h 30 m"
- button · "Replan" · icon event_repeat
```

## Night hours
Board `FirstDay-Night.dc.html`, state `night` of `FirstDay`

```text
Like "Your hours", with these changes
+   text · "8 h" displaySmall onPrimaryContainer · 196,391 49×42
+ slider · "10:00 PM" titleMedium onPrimaryContainer · icon drag_handle onPrimaryContainer · says "Day starts" · 92,316 258×48
+ slider · "6:00 AM" titleMedium onPrimaryContainer · icon drag_handle onPrimaryContainer · says "Day ends" · 92,460 258×48
+ button [on] · "Night shift" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 118×32 · 24,684 118×48
- text · "9 h"
- slider · "9:00 AM" · icon drag_handle · says "Day starts"
- slider · "6:00 PM" · icon drag_handle · says "Day ends"
- button · "Night shift"
```

## Nothing added yet
Board `FirstDay-Empty.dc.html`, state `empty` of `FirstDay`

```text
button · icon arrow_back onSurface · says "Back" · 4,32 48×48
button · "Skip" labelLarge primary · 323,32 59×48
heading · "What’s on today?" headlineMedium onSurface · 24,89 211×33
text · "Pick a few. Each one finds its own time." bodyLarge onSurfaceVariant · 24,134 280×19
box · border 1 outlineVariant, r12 · 24,180 342×440
box · fill surfaceContainerHighest, r12 · 92,378 258×43
  text · "Lunch" labelLarge onSurface · 109,392 38×16
  text · "1 h" bodySmall onSurface · 317,393 16×14
button · "Add your own" labelLarge onSurfaceVariant · icon add onSurfaceVariant · border 1 outline, r8, drawn 138×32 · 24,636 138×48
button [on] · "Lunch" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 90×32 · 170,636 90×48
button · "Emails" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 76×32 · 268,636 76×48
button · "Gym" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 63×32 · 24,684 63×48
button · "Groceries" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 94×32 · 95,684 94×48
button · "Report" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 76×32 · 197,684 76×48
button [disabled] · "Continue" labelLarge onSurface 38% · fill onSurface 12%, r24 · 24,748 342×48
box · fill onSurface, r2 · 141,830 108×4
```

## Your own task
Board `FirstDay-Own.dc.html`, state `own` of `FirstDay` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,500 390×344
  heading · "Add a task" headlineSmall onSurface · 24,536 342×32
  label · "Name" bodySmall onSurfaceVariant · border 1 outline, r4, drawn 342×56 · 24,592 342×56
    text field · value "Fix the bike" · border 1 outline, r4 · 24,592 342×56
  text · "Length" labelLarge onSurfaceVariant · 24,664 342×20
  button · "30 m" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 66×32 · 24,684 66×48
  button · "45 m" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 66×32 · 98,684 66×48
  button [on] · "1 h" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 71×32 · 171,684 71×48
  button · "1 h 30 m" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 88×32 · 250,684 88×48
  button · "Add" labelLarge white · fill primary, r24 · 24,748 342×48
```

## Full day
Board `FirstDay-Full.dc.html`, state `full` of `FirstDay`

```text
Like "Add tasks", with these changes
+ text · "Fix the bike won’t fit, so it waits for tomorrow." bodyLarge onSurfaceVariant · 24,134 320×19
+   text · "Groceries" labelLarge onPrimaryContainer · 109,362 60×16
+   text · "45 m" bodySmall onPrimaryContainer · 306,363 27×14
+   text · "Study" labelLarge onPrimaryContainer · 109,497 36×16
+   text · "2 h" bodySmall onPrimaryContainer · 317,498 16×14
+ button [on] · "Groceries" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 112×32 · 113,636 112×48
+ button [on] · "Study" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 88×32 · 24,684 88×48
+ button [on] · "Fix the bike" labelLarge onSecondaryContainer · icon event_upcoming onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 123×32 · 120,684 123×48
- text · "5 h still free"
- button · "Groceries"
```
