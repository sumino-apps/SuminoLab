# Screen reference 14: Insights

> Made by a script from the finished boards. Behavior, logic and rules: `../features/14-insights.md`. How to read these lines: `README.md` in this folder.

## Week
Board `LookBack.dc.html`

```text
text · "Insights" titleLarge onSurface · 24,42 314×28
button · icon more_vert onSurfaceVariant · says "More options" · 338,32 48×48
button [on] · "Week" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 86×32 · 24,88 86×48
button · "Month" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 74×32 · 118,88 74×48
button · "Year" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 62×32 · 201,88 62×48
button · icon chevron_left onSurfaceVariant · says "Earlier" · 282,88 48×48
button · icon chevron_right onSurfaceVariant · says "Later" · 330,88 48×48
text · "Dec 20 – 26" labelLarge onSurfaceVariant · 24,150 75×16
heading · "You finished 11 of 12 tasks" headlineMedium onSurface · 24,173 336×33
text · "9 h 40 m done. 1 task moved to another day. Friday was a day off." bodyLarge onSurfaceVariant · 24,214 314×43
button · "S" labelMedium onSurfaceVariant · says "Sun, Dec 20, 0 m done" · 24,284 44×188
button · "M" labelMedium onSurfaceVariant · says "Mon, Dec 21, 2 h 5 m done, 2 h moved" · 68,284 44×188
button · "T" labelMedium onSurfaceVariant · says "Tue, Dec 22, 1 h 55 m done" · 111,284 44×188
button · "W" labelMedium onSurfaceVariant · says "Wed, Dec 23, 1 h 25 m done" · 155,284 44×188
button · "T" labelMedium onSurfaceVariant · says "Thu, Dec 24, 4 h 15 m done" · fill primary, r4, drawn 24×102 · 199,284 44×188
button · "Off" bodySmall onSurfaceVariant | "F" labelMedium onSurfaceVariant · says "Fri, Dec 25, 0 m done" · 243,284 44×188
button · "S" labelMedium onSurfaceVariant · says "Sat, Dec 26, 0 m done" · 286,284 44×188
text · "Done" bodyMedium onSurfaceVariant | "Moved to another day" bodyMedium onSurfaceVariant · 24,490 227×20
box · fill primaryContainer, r12 · 24,532 167×88
  text · "Focus timer" bodyMedium onPrimaryContainer · 40,546 74×16
  text · "8 h 40 m" titleLarge onPrimaryContainer · 40,565 85×25
  text · "9 sessions" bodySmall onPrimaryContainer · 40,593 57×14
box · fill surfaceContainerHighest, r12 · 199,532 167×88
  text · "Came up" bodyMedium onSurface · 215,546 55×16
  text · "45 m" titleLarge onSurface · 215,565 49×25
  text · "1 time" bodySmall onSurface · 215,593 33×14
heading · "Worth changing" titleMedium onSurface · 24,652 342×24
box · border 1 outlineVariant, r16 · 24,684 342×178
  text · "Emails take longer than planned" titleMedium onSurface · 41,703 229×19
  text · "From 7 timed tasks." bodyMedium onSurfaceVariant · 41,731 124×16
  text · "Plan" bodySmall onSurfaceVariant · 41,763 32×16
  box · fill outlineVariant, r4 · 85,767 120×8
  text · "30 m" labelLarge onSurface · 217,763 32×16
  text · "Real" bodySmall onSurfaceVariant · 41,787 32×16
  box · fill primary, r4 · 85,791 180×8
  text · "45 m" labelLarge onSurface · 277,787 32×16
  button · "Not now" labelLarge primary · 178,809 76×48
  button · "Plan 45 m" labelLarge primary · 262,809 87×48
box · border 1 outlineVariant, r16 · 24,870 342×122
  text · "Late tasks often move" titleMedium onSurface · 41,889 159×19
  text · "All 4 moved tasks were planned after 3 PM." bodyMedium onSurfaceVariant · 41,917 269×16
  button · "Not now" labelLarge primary · 146,939 76×48
  button · "Keep 30 m free" labelLarge primary · 230,939 119×48
heading · "Where your time went" titleMedium onSurface · 24,1024 342×24
button · "Work" bodyLarge onSurface | "5 h 55 m" 500 14/24 onSurface · says "Work, 5 h 55 m" · 24,1056 342×56
button · "No project" bodyLarge onSurface | "2 h 50 m" 500 14/24 onSurface · says "No project, 2 h 50 m" · 24,1112 342×56
button · "Home" bodyLarge onSurface | "55 m" 500 14/24 onSurface · says "Home, 55 m" · 24,1168 342×56
heading · "How long things take" titleMedium onSurface · 24,1248 342×24
text · "From tasks you timed in the last 4 weeks." bodyMedium onSurfaceVariant · 24,1276 342×20
button · "Reply to emails" bodyLarge onSurface | "You plan 30 m" bodyMedium onSurfaceVariant | "45 m" labelLarge onSurface · icon chevron_right onSurfaceVariant · says "Reply to emails, takes 45 m, planned 30 m" · 24,1300 342×64
button · "Client notes" bodyLarge onSurface | "You plan 45 m" bodyMedium onSurfaceVariant | "50 m" labelLarge onSurface · icon chevron_right onSurfaceVariant · says "Client notes, takes 50 m, planned 45 m" · 24,1364 342×64
button · "Prepare the demo" bodyLarge onSurface | "You plan 2 h" bodyMedium onSurfaceVariant | "2 h 10 m" labelLarge onSurface · icon chevron_right onSurfaceVariant · says "Prepare the demo, takes 2 h 10 m, planned 2 h" · 24,1428 342×64
button · "Weekly review" bodyLarge onSurface | "Right on plan" bodyMedium onSurfaceVariant | "1 h" labelLarge onSurface · icon chevron_right onSurfaceVariant · says "Weekly review, takes 1 h, planned 1 h" · 24,1492 342×64
heading · "Habits" titleMedium onSurface · 24,1580 342×24
button · "Walk" bodyLarge onSurface | "6 of 7" labelLarge onSurface · says "Walk, 6 of 7 days" · 24,1608 342×56
button · "Read" bodyLarge onSurface | "4 of 7" labelLarge onSurface · says "Read, 4 of 7 days" · 24,1664 342×56
button · "Stretch" bodyLarge onSurface | "3 of 7" labelLarge onSurface · says "Stretch, 3 of 7 days" · 24,1720 342×56
box · says "Main" · fill surfaceContainer · 0,740 390×80
  button · "Today" labelMedium onSurfaceVariant · icon today onSurfaceVariant · 8,740 94×80
  button · "Calendar" labelMedium onSurfaceVariant · icon calendar_month onSurfaceVariant · 102,740 94×80
  button · "Tasks" labelMedium onSurfaceVariant · icon checklist onSurfaceVariant · 195,740 94×80
  button · "Insights" labelMedium onSurface · icon bar_chart(filled) onSurface · 288,740 94×80
```

## A day picked
Board `LookBack-Picked.dc.html`, state `picked` of `LookBack`

```text
Like "Week", with these changes
+ button [on] · "M" labelMedium onSecondaryContainer · says "Mon, Dec 21, 2 h 5 m done, 2 h moved" · 68,284 44×188
+ text · "Mon, Dec 21 · 2 h 5 m done" bodyMedium onSurface · 24,492 169×16
+ button · "See the day" labelLarge primary · 281,476 97×48
- button · "M" · says "Mon, Dec 21, 2 h 5 m done, 2 h moved"
- text · "Done" | "Moved to another day"
```

## Fix applied
Board `LookBack-Fixed.dc.html`, state `applied` of `LookBack`

```text
Like "Week", with these changes
+ button · "Reply to emails" bodyLarge onSurface | "Right on plan" bodyMedium onSurfaceVariant | "45 m" labelLarge onSurface · icon chevron_right onSurfaceVariant · says "Reply to emails, takes 45 m, planned 45 m" · 24,1114 342×64
+ status · fill inverseSurface, r4 · 24,676 342×48
+   text · "Emails: 45 m from now on" bodyMedium inverseOnSurface · 40,692 162×16
+   button · "Undo" labelLarge inversePrimary · 309,676 49×48
- text · "Emails take longer than planned"
- text · "From 7 timed tasks."
- text · "Plan"
- box
- text · "30 m"
- text · "Real"
- box
- button · "Plan 45 m"
- button · "Reply to emails" | "You plan 30 m" | "45 m" · icon chevron_right · says "Reply to emails, takes 45 m, planned 30 m"
```

## Month
Board `LookBack-Month.dc.html`, state `month` of `LookBack`

```text
text · "Insights" titleLarge onSurface · 24,42 314×28
button · icon more_vert onSurfaceVariant · says "More options" · 338,32 48×48
button · "Week" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 68×32 · 24,88 68×48
button [on] · "Month" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 92×32 · 100,88 92×48
button · "Year" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 62×32 · 201,88 62×48
button · icon chevron_left onSurfaceVariant · says "Earlier" · 282,88 48×48
button [disabled] · icon chevron_right onSurface 38% · says "Later" · 330,88 48×48
text · "December 2026" labelLarge onSurfaceVariant · 24,150 99×16
heading · "You finished 57 of 61 tasks so far" headlineMedium onSurface · 24,173 217×69
text · "58 h 40 m done. 4 tasks moved to another day." bodyLarge onSurfaceVariant · 24,250 331×19
button · "1–5" labelMedium onSurfaceVariant · says "Dec 1 – 5, 13 h 5 m done, 45 m moved" · 24,296 61×188
button · "6–12" labelMedium onSurfaceVariant · says "Dec 6 – 12, 15 h 10 m done, 1 h 30 m moved" · 85,296 61×188
button · "13–19" labelMedium onSurfaceVariant · says "Dec 13 – 19, 16 h 20 m done, 1 h moved" · 146,296 61×188
button · "20–26" labelMedium onSurfaceVariant · says "Dec 20 – 26, 9 h 40 m done, 2 h moved" · 208,296 61×188
button · "27–31" labelMedium onSurfaceVariant · says "Dec 27 – 31, 4 h 25 m done" · 269,296 61×188
text · "Done" bodyMedium onSurfaceVariant | "Moved to another day" bodyMedium onSurfaceVariant · 24,502 227×20
box · fill primaryContainer, r12 · 24,544 167×88
  text · "Focus timer" bodyMedium onPrimaryContainer · 40,558 74×16
  text · "42 h 40 m" titleLarge onPrimaryContainer · 40,577 97×25
  text · "38 sessions" bodySmall onPrimaryContainer · 40,605 64×14
box · fill surfaceContainerHighest, r12 · 199,544 167×88
  text · "Came up" bodyMedium onSurface · 215,558 55×16
  text · "3 h" titleLarge onSurface · 215,577 30×25
  text · "4 times" bodySmall onSurface · 215,605 40×14
heading · "Worth changing" titleMedium onSurface · 24,664 342×24
box · border 1 outlineVariant, r16 · 24,696 342×178
  text · "Emails take longer than planned" titleMedium onSurface · 41,715 229×19
  text · "From 7 timed tasks." bodyMedium onSurfaceVariant · 41,743 124×16
  text · "Plan" bodySmall onSurfaceVariant · 41,775 32×16
  box · fill outlineVariant, r4 · 85,779 120×8
  text · "30 m" labelLarge onSurface · 217,775 32×16
  text · "Real" bodySmall onSurfaceVariant · 41,799 32×16
  box · fill primary, r4 · 85,803 180×8
  text · "45 m" labelLarge onSurface · 277,799 32×16
  button · "Not now" labelLarge primary · 178,821 76×48
  button · "Plan 45 m" labelLarge primary · 262,821 87×48
box · border 1 outlineVariant, r16 · 24,882 342×122
  text · "Late tasks often move" titleMedium onSurface · 41,901 159×19
  text · "All 3 moved tasks were planned after 3 PM." bodyMedium onSurfaceVariant · 41,929 269×16
  button · "Not now" labelLarge primary · 146,951 76×48
  button · "Keep 30 m free" labelLarge primary · 230,951 119×48
heading · "Where your time went" titleMedium onSurface · 24,1036 342×24
button · "Work" bodyLarge onSurface | "37 h 45 m" 500 14/24 onSurface · says "Work, 37 h 45 m" · 24,1068 342×56
button · "No project" bodyLarge onSurface | "13 h 15 m" 500 14/24 onSurface · says "No project, 13 h 15 m" · 24,1124 342×56
button · "Study" bodyLarge onSurface | "4 h 5 m" 500 14/24 onSurface · says "Study, 4 h 5 m" · 24,1180 342×56
button · "Home" bodyLarge onSurface | "3 h 35 m" 500 14/24 onSurface · says "Home, 3 h 35 m" · 24,1236 342×56
heading · "How long things take" titleMedium onSurface · 24,1316 342×24
text · "From tasks you timed in the last 4 weeks." bodyMedium onSurfaceVariant · 24,1344 342×20
button · "Reply to emails" bodyLarge onSurface | "You plan 30 m" bodyMedium onSurfaceVariant | "45 m" labelLarge onSurface · icon chevron_right onSurfaceVariant · says "Reply to emails, takes 45 m, planned 30 m" · 24,1368 342×64
button · "Client notes" bodyLarge onSurface | "You plan 45 m" bodyMedium onSurfaceVariant | "50 m" labelLarge onSurface · icon chevron_right onSurfaceVariant · says "Client notes, takes 50 m, planned 45 m" · 24,1432 342×64
button · "Prepare the demo" bodyLarge onSurface | "You plan 2 h" bodyMedium onSurfaceVariant | "2 h 10 m" labelLarge onSurface · icon chevron_right onSurfaceVariant · says "Prepare the demo, takes 2 h 10 m, planned 2 h" · 24,1496 342×64
button · "Gym" bodyLarge onSurface | "Right on plan" bodyMedium onSurfaceVariant | "1 h" labelLarge onSurface · icon chevron_right onSurfaceVariant · says "Gym, takes 1 h, planned 1 h" · 24,1560 342×64
heading · "Habits" titleMedium onSurface · 24,1648 342×24
button · "Walk" bodyLarge onSurface | "23 of 29" labelLarge onSurface · says "Walk, 23 of 29 days" · 24,1676 342×56
button · "Read" bodyLarge onSurface | "20 of 29" labelLarge onSurface · says "Read, 20 of 29 days" · 24,1732 342×56
button · "Stretch" bodyLarge onSurface | "15 of 29" labelLarge onSurface · says "Stretch, 15 of 29 days" · 24,1788 342×56
box · says "Main" · fill surfaceContainer · 0,740 390×80
  button · "Today" labelMedium onSurfaceVariant · icon today onSurfaceVariant · 8,740 94×80
  button · "Calendar" labelMedium onSurfaceVariant · icon calendar_month onSurfaceVariant · 102,740 94×80
  button · "Tasks" labelMedium onSurfaceVariant · icon checklist onSurfaceVariant · 195,740 94×80
  button · "Insights" labelMedium onSurface · icon bar_chart(filled) onSurface · 288,740 94×80
```

## Year
Board `LookBack-Year.dc.html`, state `year` of `LookBack`

```text
text · "Insights" titleLarge onSurface · 24,42 314×28
button · icon more_vert onSurfaceVariant · says "More options" · 338,32 48×48
button · "Week" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 68×32 · 24,88 68×48
button · "Month" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 74×32 · 100,88 74×48
button [on] · "Year" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 80×32 · 183,88 80×48
button [disabled] · icon chevron_left onSurface 38% · says "Earlier" · 282,88 48×48
button [disabled] · icon chevron_right onSurface 38% · says "Later" · 330,88 48×48
text · "2026" labelLarge onSurfaceVariant · 24,150 32×16
heading · "You finished 713 of 766 tasks so far" headlineMedium onSurface · 24,173 233×69
text · "771 h done. 53 tasks moved to another day." bodyLarge onSurfaceVariant · 24,250 309×19
button · "J" labelMedium onSurfaceVariant · says "January, 61 h 50 m done, 5 h 15 m moved" · fill primary, drawn 18×99 · 24,296 26×188
button · "F" labelMedium onSurfaceVariant · says "February, 63 h done, 2 h 45 m moved" · fill primary, drawn 18×101 · 50,296 26×188
button · "M" labelMedium onSurfaceVariant · says "March, 66 h 45 m done, 5 h 45 m moved" · fill primary, drawn 18×107 · 75,296 26×188
button · "A" labelMedium onSurfaceVariant · says "April, 69 h 15 m done, 5 h 45 m moved" · fill primary, drawn 18×111 · 100,296 26×188
button · "M" labelMedium onSurfaceVariant · says "May, 66 h 55 m done, 3 h 45 m moved" · fill primary, drawn 18×107 · 126,296 26×188
button · "J" labelMedium onSurfaceVariant · says "June, 64 h 55 m done, 5 h 45 m moved" · fill primary, drawn 18×104 · 152,296 26×188
button · "J" labelMedium onSurfaceVariant · says "July, 60 h 10 m done, 3 h 15 m moved" · fill primary, drawn 18×96 · 177,296 26×188
button · "A" labelMedium onSurfaceVariant · says "August, 63 h 20 m done, 5 h 45 m moved" · fill primary, drawn 18×101 · 202,296 26×188
button · "S" labelMedium onSurfaceVariant · says "September, 67 h 10 m done, 5 h 45 m moved" · fill primary, drawn 18×107 · 228,296 26×188
button · "O" labelMedium onSurfaceVariant · says "October, 71 h 45 m done, 2 h 45 m moved" · fill primary, drawn 18×115 · 254,296 26×188
button · "N" labelMedium onSurfaceVariant · says "November, 57 h 30 m done, 5 h 15 m moved" · 279,296 26×188
button · "D" labelMedium onSurfaceVariant · says "December, 58 h 40 m done, 5 h 15 m moved" · 304,296 26×188
text · "Done" bodyMedium onSurfaceVariant | "Moved to another day" bodyMedium onSurfaceVariant · 24,502 227×20
box · fill primaryContainer, r12 · 24,544 167×88
  text · "Focus timer" bodyMedium onPrimaryContainer · 40,558 74×16
  text · "562 h" titleLarge onPrimaryContainer · 40,577 55×25
  text · "495 sessions" bodySmall onPrimaryContainer · 40,605 71×14
box · fill surfaceContainerHighest, r12 · 199,544 167×88
  text · "Came up" bodyMedium onSurface · 215,558 55×16
  text · "37 h 30 m" titleLarge onSurface · 215,577 97×25
  text · "50 times" bodySmall onSurface · 215,605 46×14
heading · "Every day" titleMedium onSurface · 24,664 342×24
text · "A darker square is a fuller day." bodyMedium onSurfaceVariant · 24,692 342×20
text · "Jan" bodySmall onSurfaceVariant · -619,725 20×14
27 × box 16×16, r3 · fills primary 60% ×7, primary 30% ×5, primary ×8, surfaceContainerHighest ×7 · from -619,763 to -562,858
text · "Feb" bodySmall onSurfaceVariant · -543,725 20×14
28 × box 16×16, r3 · fills surfaceContainerHighest ×8, primary 30% ×5, primary 60% ×7, primary ×8 · from -543,744 to -486,858
text · "Mar" bodySmall onSurfaceVariant · -467,725 21×14
35 × box 16×16, r3 · fills surfaceContainerHighest ×10, primary 60% ×10, primary 30% ×5, primary ×10 · from -467,744 to -391,858
text · "Apr" bodySmall onSurfaceVariant · -372,725 19×14
28 × box 16×16, r3 · fills surfaceContainerHighest ×8, primary 30% ×5, primary 60% ×7, primary ×8 · from -372,744 to -315,858
text · "May" bodySmall onSurfaceVariant · -296,725 23×14
35 × box 16×16, r3 · fills surfaceContainerHighest ×10, primary 60% ×8, primary 30% ×7, primary ×10 · from -296,744 to -220,858
text · "Jun" bodySmall onSurfaceVariant · -201,725 20×14
28 × box 16×16, r3 · fills surfaceContainerHighest ×8, primary 30% ×4, primary 60% ×8, primary ×8 · from -201,744 to -144,858
text · "Jul" bodySmall onSurfaceVariant · -125,725 16×14
28 × box 16×16, r3 · fills surfaceContainerHighest ×13, primary 60% ×5, primary 30% ×4, primary ×6 · from -125,744 to -68,858
text · "Aug" bodySmall onSurfaceVariant · -49,725 21×14
35 × box 16×16, r3 · fills surfaceContainerHighest ×10, primary 60% ×9, primary 30% ×6, primary ×10 · from -49,744 to 27,858
text · "Sep" bodySmall onSurfaceVariant · 46,725 20×14
28 × box 16×16, r3 · fills surfaceContainerHighest ×8, primary 60% ×7, primary 30% ×5, primary ×8 · from 46,744 to 103,858
text · "Oct" bodySmall onSurfaceVariant · 122,725 18×14
28 × box 16×16, r3 · fills surfaceContainerHighest ×8, primary 60% ×8, primary 30% ×4, primary ×8 · from 122,744 to 179,858
text · "Nov" bodySmall onSurfaceVariant · 198,725 21×14
35 × box 16×16, r3 · fills surfaceContainerHighest ×12, primary 30% ×7, primary 60% ×7, primary ×9 · from 198,744 to 274,858
text · "Dec" bodySmall onSurfaceVariant · 293,725 21×14
24 × box 16×16, r3 · fills surfaceContainerHighest ×8, primary 60% ×6, primary 30% ×5, primary ×5 · from 293,744 to 350,782
text · "Tap a square to see that day." bodyMedium onSurfaceVariant · 24,890 178×16
heading · "Where your time went" titleMedium onSurface · 24,954 342×24
button · "Work" bodyLarge onSurface | "518 h" 500 14/24 onSurface · says "Work, 518 h" · 24,986 342×56
button · "No project" bodyLarge onSurface | "150 h" 500 14/24 onSurface · says "No project, 150 h" · 24,1042 342×56
button · "Study" bodyLarge onSurface | "58 h 55 m" 500 14/24 onSurface · says "Study, 58 h 55 m" · 24,1098 342×56
button · "Home" bodyLarge onSurface | "44 h" 500 14/24 onSurface · says "Home, 44 h" · 24,1154 342×56
heading · "Habits" titleMedium onSurface · 24,1234 342×24
button · "Walk" bodyLarge onSurface | "287 of 359" labelLarge onSurface · says "Walk, 287 of 359 days" · 24,1262 342×56
button · "Read" bodyLarge onSurface | "240 of 359" labelLarge onSurface · says "Read, 240 of 359 days" · 24,1318 342×56
button · "Stretch" bodyLarge onSurface | "180 of 359" labelLarge onSurface · says "Stretch, 180 of 359 days" · 24,1374 342×56
box · says "Main" · fill surfaceContainer · 0,740 390×80
  button · "Today" labelMedium onSurfaceVariant · icon today onSurfaceVariant · 8,740 94×80
  button · "Calendar" labelMedium onSurfaceVariant · icon calendar_month onSurfaceVariant · 102,740 94×80
  button · "Tasks" labelMedium onSurfaceVariant · icon checklist onSurfaceVariant · 195,740 94×80
  button · "Insights" labelMedium onSurface · icon bar_chart(filled) onSurface · 288,740 94×80
```

## Plan and real day
Board `LookBack-Day.dc.html`, state `day` of `LookBack` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,152 390×692
  heading · "Mon, Dec 21" headlineSmall onSurface · 24,190 133×28
  text · "2 h 5 m done · 2 h moved" bodyMedium onSurfaceVariant · 24,226 156×16
  text · "Plan" labelLarge onSurface · 72,260 143×20
  text · "Real" labelLarge onSurface · 223,260 143×20
  text · "9 AM" bodySmall onSurfaceVariant · 24,285 29×14
  text · "12 PM" bodySmall onSurfaceVariant · 24,429 36×14
  text · "3 PM" bodySmall onSurfaceVariant · 24,573 29×14
  text · "6 PM" bodySmall onSurfaceVariant · 24,717 29×14
  box · fill primaryContainer, r8 · 72,293 143×46
    text · "Weekly review" labelMedium onPrimaryContainer · 81,309 76×14
  box · fill primaryContainer, r7 · 72,389 143×22
    text · "Clean up" labelMedium onPrimaryContainer · 81,393 47×14
  box · fill surfaceContainerHighest, r8 · 72,485 143×46
    text · "Lunch" labelMedium onSurface · 81,501 33×14
  box · fill primaryContainer, r7 · 72,557 143×22
    text · "Reply to emails" labelMedium onPrimaryContainer · 81,561 82×14
  box · border 1 outline, r8 · 72,581 143×94
    text · "Prepare the demo" labelMedium onSurface · 81,621 96×14
    text · "Moved" bodySmall onSurface · 170,621 36×14
  box · fill primaryContainer, r8 · 223,293 143×42
    text · "Weekly review" labelMedium onPrimaryContainer · 232,307 76×14
    text · "−5 m" bodySmall onPrimaryContainer · 330,307 27×14
  box · fill primaryContainer, r6 · 223,389 143×18
    text · "Clean up" labelMedium onPrimaryContainer · 232,391 47×14
    text · "−5 m" bodySmall onPrimaryContainer · 330,391 27×14
  box · fill surfaceContainerHighest, r8 · 223,485 143×46
    text · "Lunch" labelMedium onSurface · 232,501 33×14
  box · fill primaryContainer, r8 · 223,557 143×34
    text · "Reply to emails" labelMedium onPrimaryContainer · 232,567 82×14
    text · "+15 m" bodySmall onPrimaryContainer · 323,567 34×14
  button · "Open in Calendar" labelLarge white · fill primary, r24 · 24,748 342×48
  box · fill onSurface, r2 · 141,830 108×4
```

## How long a task takes
Board `LookBack-Time.dc.html`, state `time` of `LookBack` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,404 390×440
  heading · "Reply to emails" headlineSmall onSurface · 24,442 162×28
  text · "You plan 30 m. It takes about 45 m." bodyMedium onSurfaceVariant · 24,478 219×16
  text · "Dec 7" bodySmall onSurfaceVariant · 24,525 30×14
  box · fill primary · 92,526 187×12
  text · "40 m" labelMedium onSurface · 291,525 27×14
  text · "Dec 8" bodySmall onSurfaceVariant · 24,557 30×14
  box · fill primary · 92,558 187×12
  text · "40 m" labelMedium onSurface · 291,557 27×14
  text · "Dec 9" bodySmall onSurfaceVariant · 24,589 30×14
  box · fill primary · 92,590 210×12
  text · "45 m" labelMedium onSurface · 314,589 27×14
  text · "Dec 15" bodySmall onSurfaceVariant · 24,621 37×14
  box · fill primary · 92,622 210×12
  text · "45 m" labelMedium onSurface · 314,621 27×14
  text · "Dec 16" bodySmall onSurfaceVariant · 24,653 37×14
  box · fill primary · 92,654 187×12
  text · "40 m" labelMedium onSurface · 291,653 27×14
  text · "Dec 21" bodySmall onSurfaceVariant · 24,685 37×14
  box · fill primary · 92,686 210×12
  text · "45 m" labelMedium onSurface · 314,685 27×14
  text · "Plan 30 m" labelMedium onSurfaceVariant · 205,717 54×14
  button · "Keep 30 m" labelLarge primary · border 1 outline, r24 · 24,748 168×48
  button · "Plan 45 m" labelLarge white · fill primary, r24 · 200,748 166×48
  box · fill onSurface, r2 · 141,830 108×4
```

## One project
Board `LookBack-Project.dc.html`, state `project` of `LookBack` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,436 390×408
  heading · "Work" headlineSmall onSurface · 24,474 55×28
  text · "5 h 55 m in 6 tasks" bodyMedium onSurfaceVariant · 24,510 117×16
  text · "Prepare the demo" bodyLarge onSurface · 24,554 126×19
  text · "2 h 25 m" labelLarge onSurface · 312,556 54×16
  text · "Reply to emails" bodyLarge onSurface · 24,602 108×19
  text · "3 times" bodyMedium onSurfaceVariant · 248,604 46×16
  text · "1 h 45 m" labelLarge onSurface · 312,604 54×16
  text · "Weekly review" bodyLarge onSurface · 24,650 100×19
  text · "55 m" labelLarge onSurface · 334,652 32×16
  text · "Client notes" bodyLarge onSurface · 24,698 85×19
  text · "50 m" labelLarge onSurface · 334,700 32×16
  button · "Done" labelLarge white · fill primary, r24 · 24,748 342×48
  box · fill onSurface, r2 · 141,830 108×4
```

## One habit
Board `LookBack-Habit.dc.html`, state `habit` of `LookBack` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,417 390×427
  heading · "Walk" headlineSmall onSurface · 24,455 52×28
  text · "22 of the last 28 days" bodyMedium onSurfaceVariant · 24,491 134×16
  text · "Oct" bodySmall onSurfaceVariant · 24,526 18×14
  28 × box 23×23, r3 · fills primary ×23, surfaceContainerHighest ×5 · from 24,545 to 102,701
  text · "Nov" bodySmall onSurfaceVariant · 128,526 21×14
  35 × box 23×23, r3 · fills primary ×28, surfaceContainerHighest ×7 · from 128,545 to 232,701
  text · "Dec" bodySmall onSurfaceVariant · 258,526 21×14
  24 × box 23×23, r3 · fills primary ×19, surfaceContainerHighest ×5 · from 258,545 to 336,597
  button · "Done" labelLarge white · fill primary, r24 · 24,748 342×48
  box · fill onSurface, r2 · 141,830 108×4
```

## This week so far
Board `LookBack-Now.dc.html`, state `now` of `LookBack`

```text
text · "Insights" titleLarge onSurface · 24,42 314×28
button · icon more_vert onSurfaceVariant · says "More options" · 338,32 48×48
button [on] · "Week" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 86×32 · 24,88 86×48
button · "Month" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 74×32 · 118,88 74×48
button · "Year" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 62×32 · 201,88 62×48
button · icon chevron_left onSurfaceVariant · says "Earlier" · 282,88 48×48
button [disabled] · icon chevron_right onSurface 38% · says "Later" · 330,88 48×48
text · "Dec 27 – Jan 2" labelLarge onSurfaceVariant · 24,150 94×16
heading · "You finished all 6 tasks so far" headlineMedium onSurface · 24,173 188×69
text · "4 h 25 m done." bodyLarge onSurfaceVariant · 24,250 105×19
button · "S" labelMedium onSurfaceVariant · says "Sun, Dec 27, 0 m done" · 24,296 44×188
button · "M" labelMedium onSurfaceVariant · says "Mon, Dec 28, 3 h 25 m done" · fill primary, r4, drawn 24×123 · 68,296 44×188
button · "T" labelMedium onSurfaceVariant · says "Tue, Dec 29, 1 h done" · 111,296 44×188
button [disabled] · "W" labelMedium onSurfaceVariant · says "Wed, Dec 30, 0 m done" · 155,296 44×188
button [disabled] · "T" labelMedium onSurfaceVariant · says "Thu, Dec 31, 0 m done" · 199,296 44×188
button [disabled] · "F" labelMedium onSurfaceVariant · says "Fri, Jan 1, 0 m done" · 243,296 44×188
button [disabled] · "S" labelMedium onSurfaceVariant · says "Sat, Jan 2, 0 m done" · 286,296 44×188
text · "Done" bodyMedium onSurfaceVariant | "Moved to another day" bodyMedium onSurfaceVariant · 24,502 227×20
box · fill primaryContainer, r12 · 24,544 167×88
  text · "Focus timer" bodyMedium onPrimaryContainer · 40,558 74×16
  text · "1 h 55 m" titleLarge onPrimaryContainer · 40,577 85×25
  text · "2 sessions" bodySmall onPrimaryContainer · 40,605 57×14
box · fill surfaceContainerHighest, r12 · 199,544 167×88
  text · "Came up" bodyMedium onSurface · 215,558 55×16
  text · "0 m" titleLarge onSurface · 215,577 37×25
  text · "No surprises" bodySmall onSurface · 215,605 68×14
heading · "Where your time went" titleMedium onSurface · 24,664 342×24
button · "Work" bodyLarge onSurface | "2 h 25 m" 500 14/24 onSurface · says "Work, 2 h 25 m" · 24,696 342×56
button · "No project" bodyLarge onSurface | "1 h 30 m" 500 14/24 onSurface · says "No project, 1 h 30 m" · 24,752 342×56
button · "Home" bodyLarge onSurface | "30 m" 500 14/24 onSurface · says "Home, 30 m" · 24,808 342×56
heading · "How long things take" titleMedium onSurface · 24,888 342×24
text · "From tasks you timed in the last 4 weeks." bodyMedium onSurfaceVariant · 24,916 342×20
button · "Reply to emails" bodyLarge onSurface | "You plan 30 m" bodyMedium onSurfaceVariant | "45 m" labelLarge onSurface · icon chevron_right onSurfaceVariant · says "Reply to emails, takes 45 m, planned 30 m" · 24,940 342×64
button · "Client notes" bodyLarge onSurface | "You plan 45 m" bodyMedium onSurfaceVariant | "50 m" labelLarge onSurface · icon chevron_right onSurfaceVariant · says "Client notes, takes 50 m, planned 45 m" · 24,1004 342×64
button · "Prepare the demo" bodyLarge onSurface | "You plan 2 h" bodyMedium onSurfaceVariant | "2 h 10 m" labelLarge onSurface · icon chevron_right onSurfaceVariant · says "Prepare the demo, takes 2 h 10 m, planned 2 h" · 24,1068 342×64
button · "Gym" bodyLarge onSurface | "Right on plan" bodyMedium onSurfaceVariant | "1 h" labelLarge onSurface · icon chevron_right onSurfaceVariant · says "Gym, takes 1 h, planned 1 h" · 24,1132 342×64
heading · "Habits" titleMedium onSurface · 24,1220 342×24
button · "Walk" bodyLarge onSurface | "2 of 3" labelLarge onSurface · says "Walk, 2 of 3 days" · 24,1248 342×56
button · "Read" bodyLarge onSurface | "3 of 3" labelLarge onSurface · says "Read, 3 of 3 days" · 24,1304 342×56
button · "Stretch" bodyLarge onSurface | "2 of 3" labelLarge onSurface · says "Stretch, 2 of 3 days" · 24,1360 342×56
box · says "Main" · fill surfaceContainer · 0,740 390×80
  button · "Today" labelMedium onSurfaceVariant · icon today onSurfaceVariant · 8,740 94×80
  button · "Calendar" labelMedium onSurfaceVariant · icon calendar_month onSurfaceVariant · 102,740 94×80
  button · "Tasks" labelMedium onSurfaceVariant · icon checklist onSurfaceVariant · 195,740 94×80
  button · "Insights" labelMedium onSurface · icon bar_chart(filled) onSurface · 288,740 94×80
```

## Nothing to change
Board `LookBack-Clean.dc.html`, state `clean` of `LookBack`

```text
Like "Fix applied", with these changes
+   icon · icon check_circle onSurface · 40,668 24×44
+   text · "Nothing to change" titleMedium onSurface · 80,668 270×24
+   text · "Your plans match your days." bodyMedium onSurfaceVariant · 80,692 270×20
+ button · "Reply to emails" bodyLarge onSurface | "You plan 30 m" bodyMedium onSurfaceVariant | "45 m" labelLarge onSurface · icon chevron_right onSurfaceVariant · says "Reply to emails, takes 45 m, planned 30 m" · 24,1036 342×64
- heading · "Worth changing"
- box
- text · "Late tasks often move"
- text · "All 4 moved tasks were planned after 3 PM."
- button · "Not now"
- button · "Keep 30 m free"
- button · "Reply to emails" | "Right on plan" | "45 m" · icon chevron_right · says "Reply to emails, takes 45 m, planned 45 m"
- status
- text · "Emails: 45 m from now on"
- button · "Undo"
```

## Week off
Board `LookBack-Away.dc.html`, state `away` of `LookBack`

```text
text · "Insights" titleLarge onSurface · 24,42 314×28
button · icon more_vert onSurfaceVariant · says "More options" · 338,32 48×48
button [on] · "Week" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 86×32 · 24,88 86×48
button · "Month" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 74×32 · 118,88 74×48
button · "Year" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 62×32 · 201,88 62×48
button · icon chevron_left onSurfaceVariant · says "Earlier" · 282,88 48×48
button · icon chevron_right onSurfaceVariant · says "Later" · 330,88 48×48
text · "Jul 5 – 11" labelLarge onSurfaceVariant · 24,150 62×16
heading · "You took this week off" headlineMedium onSurface · 24,173 276×33
text · "Nothing to catch up on." bodyLarge onSurfaceVariant · 24,214 166×19
heading · "Habits" titleMedium onSurface · 24,260 342×24
button · "Walk" bodyLarge onSurface | "5 of 7" labelLarge onSurface · says "Walk, 5 of 7 days" · 24,288 342×56
button · "Read" bodyLarge onSurface | "4 of 7" labelLarge onSurface · says "Read, 4 of 7 days" · 24,344 342×56
button · "Stretch" bodyLarge onSurface | "3 of 7" labelLarge onSurface · says "Stretch, 3 of 7 days" · 24,400 342×56
box · says "Main" · fill surfaceContainer · 0,740 390×80
  button · "Today" labelMedium onSurfaceVariant · icon today onSurfaceVariant · 8,740 94×80
  button · "Calendar" labelMedium onSurfaceVariant · icon calendar_month onSurfaceVariant · 102,740 94×80
  button · "Tasks" labelMedium onSurfaceVariant · icon checklist onSurfaceVariant · 195,740 94×80
  button · "Insights" labelMedium onSurface · icon bar_chart(filled) onSurface · 288,740 94×80
```

## First days
Board `LookBack-New.dc.html`, state `new` of `LookBack`

```text
text · "Insights" titleLarge onSurface · 24,42 362×28
heading · "Your first look back is on Sunday" headlineMedium onSurface · 24,104 342×72
text · "Plan 3 days and you will see:" bodyLarge onSurfaceVariant · 24,184 342×24
icon · icon bar_chart onSurfaceVariant · 24,236 24×24
text · "What got done, day by day" bodyLarge onSurface · 64,238 186×19
icon · icon timer onSurfaceVariant · 24,284 24×24
text · "How long tasks really take" bodyLarge onSurface · 64,286 186×19
icon · icon event_upcoming onSurfaceVariant · 24,332 24×24
text · "What keeps moving, and a way to fix it" bodyLarge onSurface · 64,334 270×19
text · "1 of 3 days planned" labelLarge onSurface · 24,392 342×20
progressbar · says "Days planned" · fill surfaceContainerHighest, r4 · 24,420 342×8
  box · fill primary, r4 · 24,420 114×8
button · "Plan today" labelLarge white · fill primary, r24 · 24,460 342×48
box · says "Main" · fill surfaceContainer · 0,740 390×80
  button · "Today" labelMedium onSurfaceVariant · icon today onSurfaceVariant · 8,740 94×80
  button · "Calendar" labelMedium onSurfaceVariant · icon calendar_month onSurfaceVariant · 102,740 94×80
  button · "Tasks" labelMedium onSurfaceVariant · icon checklist onSurfaceVariant · 195,740 94×80
  button · "Insights" labelMedium onSurface · icon bar_chart(filled) onSurface · 288,740 94×80
```

## More options
Board `LookBack-Menu.dc.html`, state `more` of `LookBack` · only the menu, the page behind it is unchanged

```text
menu · fill surfaceContainer, r4 · 150,76 232×256
  menuitem · "Share" bodyLarge onSurface · icon share onSurfaceVariant · 150,84 232×48
  menuitem · "Sunday reminder" bodyLarge onSurface · icon notifications onSurfaceVariant · 150,132 232×48
  menuitem · "Save as a file" bodyLarge onSurface · icon download onSurfaceVariant · 150,180 232×48
  menuitem · "How this is counted" bodyLarge onSurface · icon info onSurfaceVariant · 150,228 232×48
  menuitem · "Plan your week" bodyLarge onSurface · icon date_range onSurfaceVariant · 150,276 232×48
```

## Share
Board `LookBack-Share.dc.html`, state `share` of `LookBack` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,498 390×346
  heading · "Share" headlineSmall onSurface · 24,536 61×28
  button [on] · "Numbers only" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 139×32 · 24,578 139×48
  button · "With projects" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 117×32 · 171,578 117×48
  box · border 1 outlineVariant, r12 · 24,634 342×98
    text · "My week, Dec 20 – 26 11 of 12 tasks 9 h 40 m done" bodyLarge onSurface · 41,649 155×67
  button · "Copy" labelLarge primary · border 1 outline, r24 · 24,748 168×48
  button · "Share" labelLarge white · fill primary, r24 · 200,748 166×48
  box · fill onSurface, r2 · 141,830 108×4
```

## Sunday reminder
Board `LookBack-Reminder.dc.html`, state `reminder` of `LookBack` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,404 390×440
  heading · "Sunday reminder" headlineSmall onSurface · 24,442 180×28
  text · "One notification a week, to look back and plan ahead." bodyMedium onSurfaceVariant · 24,478 330×16
  switch [on] · "Remind me on Sunday" bodyLarge onSurface · icon notifications onSurfaceVariant · 0,508 390×56
  radio · "9:00 AM" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant · 0,564 390×56
  radio [on] · "6:00 PM" bodyLarge onSurface · icon radio_button_checked primary · 0,620 390×56
  radio · "8:00 PM" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant · 0,676 390×56
  button · "Done" labelLarge white · fill primary, r24 · 24,748 342×48
  box · fill onSurface, r2 · 141,830 108×4
```

## How this is counted
Board `LookBack-Counted.dc.html`, state `how` of `LookBack` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,412 390×432
  heading · "How this is counted" headlineSmall onSurface · 24,450 211×28
  icon · icon timer onSurfaceVariant · 24,504 24×24
  text · "Timed tasks use the real time from Focus." bodyLarge onSurface · 64,506 299×19
  icon · icon check_circle onSurfaceVariant · 24,552 24×24
  text · "Other tasks use the time you planned." bodyLarge onSurface · 64,554 267×19
  icon · icon event_upcoming onSurfaceVariant · 24,600 24×48
  text · "Moved means it went to another day. It is not a miss." bodyLarge onSurface · 64,602 291×43
  icon · icon weekend onSurfaceVariant · 24,672 24×48
  text · "Rest days and days off never count against you." bodyLarge onSurface · 64,674 248×43
  button · "Got it" labelLarge white · fill primary, r24 · 24,748 342×48
  box · fill onSurface, r2 · 141,830 108×4
```

## Week, full page
Board `LookBack-WeekAll.dc.html`, state `weekAll` of `LookBack`

```text
Like "Week", with these changes
```

## Month, full page
Board `LookBack-MonthAll.dc.html`, state `monthAll` of `LookBack`

```text
Like "Month", with these changes
```

## Year, full page
Board `LookBack-YearAll.dc.html`, state `yearAll` of `LookBack`

```text
Like "Year", with these changes
```
