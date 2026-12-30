# Screen reference 09: Hours

> Made by a script from the finished boards. Behavior, logic and rules: `../features/09-hours.md`. How to read these lines: `README.md` in this folder.

## Same every day
Board `WorkHours.dc.html`

```text
button · icon arrow_back onSurface · says "Back" · 4,32 48×48
text · "Hours" titleLarge onSurface · 56,42 322×28
heading · "9:00 AM – 6:00 PM" headlineMedium onSurface · 24,97 239×33
text · "Monday to Friday, 45 h a week" bodyLarge onSurfaceVariant · 24,138 213×19
group · says "Hours" · border 1 outline, r20 · 24,184 342×40
  button [on] · "Same" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer · 25,185 113×38
  button · "By day" labelLarge onSurface · 138,185 114×38
  button · "Rotating" labelLarge onSurface · 251,185 114×38
button · "Start" bodySmall onSurfaceVariant | "9:00 AM" bodyLarge onSurface · says "Start, 9:00 AM" · border 1 outline, r4 · 24,248 167×56
button · "End" bodySmall onSurfaceVariant | "6:00 PM" bodyLarge onSurface · says "End, 6:00 PM" · border 1 outline, r4 · 199,248 167×56
button · "S" labelLarge onSurfaceVariant · says "Sunday" · border 1 outline, r20, drawn 40×40 · 21,320 48×48
button [on] · "M" labelLarge onSecondaryContainer · says "Monday" · fill secondaryContainer, border 1 secondaryContainer, r20, drawn 40×40 · 71,320 48×48
button [on] · "T" labelLarge onSecondaryContainer · says "Tuesday" · fill secondaryContainer, border 1 secondaryContainer, r20, drawn 40×40 · 121,320 48×48
button [on] · "W" labelLarge onSecondaryContainer · says "Wednesday" · fill secondaryContainer, border 1 secondaryContainer, r20, drawn 40×40 · 171,320 48×48
button [on] · "T" labelLarge onSecondaryContainer · says "Thursday" · fill secondaryContainer, border 1 secondaryContainer, r20, drawn 40×40 · 221,320 48×48
button [on] · "F" labelLarge onSecondaryContainer · says "Friday" · fill secondaryContainer, border 1 secondaryContainer, r20, drawn 40×40 · 271,320 48×48
button · "S" labelLarge onSurfaceVariant · says "Saturday" · border 1 outline, r20, drawn 40×40 · 321,320 48×48
heading · "Breaks" titleMedium onSurface · 24,396 354×24
button · "Lunch" bodyLarge onSurface | "1:00 – 2:00 PM" bodyMedium onSurfaceVariant · icon coffee onSurface, edit onSurfaceVariant · 0,432 390×64
button · "Add a break" bodyLarge onSurface · icon add onSurfaceVariant · 0,496 390×64
heading · "Days that are different" titleMedium onSurface · 24,588 354×24
button · "Thu, Dec 31" bodyLarge onSurface | "Off" bodyMedium onSurfaceVariant · icon event onSurface, edit onSurfaceVariant · 0,624 390×64
button · "Change one day" bodyLarge onSurface · icon add onSurfaceVariant · 0,688 390×64
button · "Save" labelLarge white · fill primary, r24 · 24,756 342×48
```

## By day
Board `WorkHours-ByDay.dc.html`, state `byday` of `WorkHours`

```text
button · icon arrow_back onSurface · says "Back" · 4,32 48×48
text · "Hours" titleLarge onSurface · 56,42 322×28
heading · "41 h a week" headlineMedium onSurface · 24,97 148×33
text · "5 work days. Tap a day to change it." bodyLarge onSurfaceVariant · 24,138 253×19
group · says "Hours" · border 1 outline, r20 · 24,184 342×40
  button · "Same" labelLarge onSurface · 25,185 113×38
  button [on] · "By day" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer · 138,185 114×38
  button · "Rotating" labelLarge onSurface · 251,185 114×38
text · "Sun" labelMedium onSurfaceVariant · 24,260 21×16
button · "Off" labelLarge onSurfaceVariant · icon edit onSurfaceVariant · says "Sunday, off" · fill surfaceContainer, r12 · 92,248 274×40
text · "Mon" labelMedium onSurfaceVariant · 24,316 24×16
button · "9:00 AM – 6:00 PM" labelLarge onPrimaryContainer | "9 h" bodySmall onPrimaryContainer · icon edit onPrimaryContainer · says "Monday, 9:00 AM – 6:00 PM" · fill primaryContainer, r12 · 92,296 274×56
text · "Tue" labelMedium onSurfaceVariant · 24,380 20×16
button · "9:00 AM – 6:00 PM" labelLarge onPrimaryContainer | "9 h" bodySmall onPrimaryContainer · icon edit onPrimaryContainer · says "Tuesday, 9:00 AM – 6:00 PM" · fill primaryContainer, r12 · 92,360 274×56
text · "Wed" labelMedium onSurfaceVariant · 24,444 24×16
button · "9:00 AM – 6:00 PM" labelLarge onPrimaryContainer | "9 h" bodySmall onPrimaryContainer · icon edit onPrimaryContainer · says "Wednesday, 9:00 AM – 6:00 PM" · fill primaryContainer, r12 · 92,424 274×56
text · "Thu" labelMedium onSurfaceVariant · 24,508 21×16
button · "10:00 AM – 6:00 PM" labelLarge onPrimaryContainer | "8 h" bodySmall onPrimaryContainer · icon edit onPrimaryContainer · says "Thursday, 10:00 AM – 6:00 PM" · fill primaryContainer, r12 · 92,488 274×56
text · "Fri" labelMedium onSurfaceVariant · 24,572 14×16
button · "9:00 AM – 3:00 PM" labelLarge onPrimaryContainer | "6 h" bodySmall onPrimaryContainer · icon edit onPrimaryContainer · says "Friday, 9:00 AM – 3:00 PM" · fill primaryContainer, r12 · 92,552 274×56
text · "Sat" labelMedium onSurfaceVariant · 24,628 18×16
button · "Off" labelLarge onSurfaceVariant · icon edit onSurfaceVariant · says "Saturday, off" · fill surfaceContainer, r12 · 92,616 274×40
heading · "Breaks" titleMedium onSurface · 24,684 354×24
button · "Lunch" bodyLarge onSurface | "1:00 – 2:00 PM" bodyMedium onSurfaceVariant · icon coffee onSurface, edit onSurfaceVariant · 0,720 390×64
button · "Add a break" bodyLarge onSurface · icon add onSurfaceVariant · 0,784 390×64
button · "Save" labelLarge white · fill primary, r24 · 24,756 342×48
```

## One weekday
Board `WorkHours-DayEdit.dc.html`, state `dayedit` of `WorkHours` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,396 390×448
  heading · "Every Friday" headlineSmall onSurface · 24,434 128×28
  text · "6 h" bodyMedium onSurfaceVariant · 24,470 19×16
  switch [on] · "Work on this day" bodyLarge onSurface · icon work onSurfaceVariant · 0,500 390×56
  text · "Start" bodyLarge onSurface · 24,576 170×24
  button · icon remove onSurface · says "Start earlier or less" · 194,564 48×48
  text · "9:00 AM" labelLarge onSurface · 260,580 53×16
  button · icon add onSurface · says "Start later or more" · 330,564 48×48
  text · "End" bodyLarge onSurface · 24,640 170×24
  button · icon remove onSurface · says "End earlier or less" · 194,628 48×48
  text · "3:00 PM" labelLarge onSurface · 260,644 52×16
  button · icon add onSurface · says "End later or more" · 330,628 48×48
  button · "4 h" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 53×32 · 24,684 53×48
  button · "8 h" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 53×32 · 85,684 53×48
  button · "9 h" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 53×32 · 146,684 53×48
  button · "Done" labelLarge white · fill primary, r24 · 24,748 342×48
  box · fill onSurface, r2 · 141,830 108×4
```

## Break
Board `WorkHours-Break.dc.html`, state `brk` of `WorkHours` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,380 390×464
  heading · "Break" headlineSmall onSurface · 24,418 61×28
  text · "Nothing is planned in a break." bodyMedium onSurfaceVariant · 24,454 184×16
  label · "Name" bodySmall onSurfaceVariant · border 1 outline, r4, drawn 342×56 · 24,492 342×56
    text field · value "Lunch" · border 1 outline, r4 · 24,492 342×56
  text · "Start" bodyLarge onSurface · 24,576 170×24
  button · icon remove onSurface · says "Start earlier or less" · 194,564 48×48
  text · "1:00 PM" labelLarge onSurface · 260,580 52×16
  button · icon add onSurface · says "Start later or more" · 330,564 48×48
  text · "End" bodyLarge onSurface · 24,640 170×24
  button · icon remove onSurface · says "End earlier or less" · 194,628 48×48
  text · "2:00 PM" labelLarge onSurface · 260,644 52×16
  button · icon add onSurface · says "End later or more" · 330,628 48×48
  button · "15 m" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 66×32 · 24,684 66×48
  button · "30 m" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 66×32 · 98,684 66×48
  button [on] · "1 h" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 71×32 · 171,684 71×48
  button · "Remove" labelLarge primary · border 1 outline, r24 · 24,748 168×48
  button · "Done" labelLarge white · fill primary, r24 · 200,748 166×48
  box · fill onSurface, r2 · 141,830 108×4
```

## Rotating
Board `WorkHours-Rotating.dc.html`, state `turn` of `WorkHours`

```text
button · icon arrow_back onSurface · says "Back" · 4,32 48×48
text · "Hours" titleLarge onSurface · 56,42 322×28
heading · "Today is a day shift" headlineMedium onSurface · 24,97 239×33
text · "Nights from tomorrow." bodyLarge onSurfaceVariant · 24,138 161×19
group · says "Hours" · border 1 outline, r20 · 24,184 342×40
  button · "Same" labelLarge onSurface · 25,185 113×38
  button · "By day" labelLarge onSurface · 138,185 114×38
  button [on] · "Rotating" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer · 251,185 114×38
box · border 1 outlineVariant, r16 · 24,248 342×182
  heading · "2 days, 2 nights, 4 off" titleMedium onSurface · 41,271 153×19
  button · "Change" labelLarge primary · 289,257 72×48
  button · "Mon" labelMedium onSurfaceVariant · icon light_mode onPrimaryContainer · says "Mon, Day" · fill primaryContainer, r12, drawn 35×44 · 41,309 35×72
  button [on] · "Tue" labelMedium white · icon light_mode onPrimaryContainer · says "Tue, Day, today" · fill primaryContainer, r12, drawn 35×44 · 80,309 35×72
  button · "Wed" labelMedium onSurfaceVariant · icon dark_mode onSecondaryContainer · says "Wed, Night" · fill secondaryFixedDim, r12, drawn 35×44 · 119,309 35×72
  button · "Thu" labelMedium onSurfaceVariant · icon dark_mode onSecondaryContainer · says "Thu, Night" · fill secondaryFixedDim, r12, drawn 35×44 · 158,309 35×72
  button · "Fri" labelMedium onSurfaceVariant · says "Fri, Off" · fill surfaceContainer, r12, drawn 35×44 · 197,309 35×72
  button · "Sat" labelMedium onSurfaceVariant · says "Sat, Off" · fill surfaceContainer, r12, drawn 35×44 · 236,309 35×72
  button · "Sun" labelMedium onSurfaceVariant · says "Sun, Off" · fill surfaceContainer, r12, drawn 35×44 · 275,309 35×72
  button · "Mon" labelMedium onSurfaceVariant · says "Mon, Off" · fill surfaceContainer, r12, drawn 35×44 · 314,309 35×72
  text · "Wrong? Tap the shift you have today." bodyMedium onSurfaceVariant · 41,393 308×20
heading · "Next 7 days" titleMedium onSurface · 24,460 84×19
button · "See 5 weeks" labelLarge primary · 276,446 102×48
text · "Today" labelMedium onSurface · 24,518 32×16
button · "Day shift" labelLarge onPrimaryContainer | "7:00 AM – 7:00 PM" bodySmall onPrimaryContainer · icon light_mode onPrimaryContainer · says "Tue, Dec 29, Day shift, 7:00 AM – 7:00 PM" · fill primaryContainer, r12 · 92,498 274×56
text · "Wed 30" labelMedium onSurfaceVariant · 24,582 40×16
button · "Night shift" labelLarge onSecondaryContainer | "7:00 PM – 7:00 AM, Thu" bodySmall onSecondaryContainer · icon dark_mode onSecondaryContainer · says "Wed, Dec 30, Night shift, 7:00 PM – 7:00 AM" · fill secondaryFixedDim, r12 · 92,562 274×56
text · "Thu 31" labelMedium onSurfaceVariant · 24,638 37×16
button · "Sleep, 8:00 AM – 3:00 PM" labelLarge onSurface · icon bed onSurface · says "Sleep, 8:00 AM – 3:00 PM" · fill surfaceContainerHighest, r12 · 92,626 274×40
button · "Night shift" labelLarge onSecondaryContainer | "7:00 PM – 7:00 AM, Fri" bodySmall onSecondaryContainer · icon dark_mode onSecondaryContainer · says "Thu, Dec 31, Night shift, 7:00 PM – 7:00 AM" · fill secondaryFixedDim, r12 · 92,670 274×56
text · "Fri 1" labelMedium onSurfaceVariant · 24,746 24×16
button · "Sleep, 8:00 AM – 3:00 PM" labelLarge onSurface · icon bed onSurface · says "Sleep, 8:00 AM – 3:00 PM" · fill surfaceContainerHighest, r12 · 92,734 274×40
button · "Off" labelLarge onSurfaceVariant · says "Fri, Jan 1, off" · fill surfaceContainer, r12 · 92,778 274×40
text · "Sat 2" labelMedium onSurfaceVariant · 24,838 28×16
button · "Off" labelLarge onSurfaceVariant · says "Sat, Jan 2, off" · fill surfaceContainer, r12 · 92,826 274×40
text · "Sun 3" labelMedium onSurfaceVariant · 24,886 30×16
button · "Off" labelLarge onSurfaceVariant · says "Sun, Jan 3, off" · fill surfaceContainer, r12 · 92,874 274×40
text · "Mon 4" labelMedium onSurfaceVariant · 24,934 34×16
button · "Off" labelLarge onSurfaceVariant · says "Mon, Jan 4, off" · fill surfaceContainer, r12 · 92,922 274×40
heading · "Shift times" titleMedium onSurface · 24,990 354×24
button · "Day shift" bodyLarge onSurface | "7:00 AM – 7:00 PM" bodyMedium onSurfaceVariant · icon light_mode onPrimaryContainer, edit onSurfaceVariant · 0,1026 390×64
button · "Night shift" bodyLarge onSurface | "7:00 PM – 7:00 AM" bodyMedium onSurfaceVariant · icon dark_mode onSecondaryContainer, edit onSurfaceVariant · 0,1090 390×64
switch [on] · "Sleep after a night" bodyLarge onSurface | "8:00 AM – 3:00 PM, kept free" bodyMedium onSurfaceVariant · icon bed onSurfaceVariant · 0,1154 390×60
heading · "Breaks" titleMedium onSurface · 24,1242 354×24
button · "30 m break" bodyLarge onSurface | "In the middle of each shift" bodyMedium onSurfaceVariant · icon coffee onSurface, check onSurfaceVariant · 0,1278 390×64
button · "Save" labelLarge white · fill primary, r24 · 24,756 342×48
```

## Patterns
Board `WorkHours-Patterns.dc.html`, state `patterns` of `WorkHours` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,332 390×512
  heading · "Pattern" headlineSmall onSurface · 24,370 78×28
  text · "It repeats until you change it." bodyMedium onSurfaceVariant · 24,406 179×16
  radio · "4 on, 4 off" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant, light_mode onPrimaryContainer, light_mode onPrimaryContainer, light_mode onPrimaryContainer, light_mode onPrimaryContainer · 0,436 390×72
  radio [on] · "2 days, 2 nights, 4 off" bodyLarge onSurface · icon radio_button_checked primary, light_mode onPrimaryContainer, light_mode onPrimaryContainer, dark_mode onSecondaryContainer, dark_mode onSecondaryContainer · 0,508 390×72
  radio · "2-2-3" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant, light_mode onPrimaryContainer, light_mode onPrimaryContainer, light_mode onPrimaryContainer, light_mode onPrimaryContainer, light_mode onPrimaryContainer, light_mode onPrimaryContainer, light_mode onPrimaryContainer · 0,580 390×72
  radio · "Week of days, week of nights" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant, light_mode onPrimaryContainer, light_mode onPrimaryContainer, light_mode onPrimaryContainer, light_mode onPrimaryContainer, light_mode onPrimaryContainer, dark_mode onSecondaryContainer, dark_mode onSecondaryContainer, dark_mode onSecondaryContainer, dark_mode onSecondaryContainer, dark_mode onSecondaryContainer · 0,652 390×72
  radio · "Make your own" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant · 0,724 390×72
  box · fill onSurface, r2 · 141,830 108×4
```

## Your own pattern
Board `WorkHours-Own.dc.html`, state `custom` of `WorkHours` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,480 390×364
  heading · "Your pattern" headlineSmall onSurface · 24,518 131×28
  text · "Tap a day: day, night, off." bodyMedium onSurfaceVariant · 24,554 153×16
  button · "1" labelMedium onSurfaceVariant · icon light_mode onPrimaryContainer · says "Day 1, Day" · fill primaryContainer, r12, drawn 45×44 · 24,588 45×72
  button · "2" labelMedium onSurfaceVariant · icon light_mode onPrimaryContainer · says "Day 2, Day" · fill primaryContainer, r12, drawn 45×44 · 73,588 45×72
  button · "3" labelMedium onSurfaceVariant · icon dark_mode onSecondaryContainer · says "Day 3, Night" · fill secondaryFixedDim, r12, drawn 45×44 · 123,588 45×72
  button · "4" labelMedium onSurfaceVariant · icon dark_mode onSecondaryContainer · says "Day 4, Night" · fill secondaryFixedDim, r12, drawn 45×44 · 172,588 45×72
  button · "5" labelMedium onSurfaceVariant · says "Day 5, Off" · fill surfaceContainer, r12, drawn 45×44 · 222,588 45×72
  button · "6" labelMedium onSurfaceVariant · says "Day 6, Off" · fill surfaceContainer, r12, drawn 45×44 · 271,588 45×72
  text · "Days in the pattern" bodyLarge onSurface · 24,688 170×24
  button · icon remove onSurface · says "Days in the pattern earlier or less" · 194,676 48×48
  text · "6 days" labelLarge onSurface · 266,692 41×16
  button · icon add onSurface · says "Days in the pattern later or more" · 330,676 48×48
  button · "Use this pattern" labelLarge white · fill primary, r24 · 24,748 342×48
  box · fill onSurface, r2 · 141,830 108×4
```

## Shift times
Board `WorkHours-Shift.dc.html`, state `shift` of `WorkHours` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,452 390×392
  heading · "Night shift" headlineSmall onSurface · 24,490 111×28
  text · "12 h, ends the next day. Changes every night shift." bodyMedium onSurfaceVariant · 24,526 310×16
  text · "Start" bodyLarge onSurface · 24,576 170×24
  button · icon remove onSurface · says "Start earlier or less" · 194,564 48×48
  text · "7:00 PM" labelLarge onSurface · 260,580 52×16
  button · icon add onSurface · says "Start later or more" · 330,564 48×48
  text · "End" bodyLarge onSurface · 24,640 170×24
  button · icon remove onSurface · says "End earlier or less" · 194,628 48×48
  text · "7:00 AM" labelLarge onSurface · 260,644 53×16
  button · icon add onSurface · says "End later or more" · 330,628 48×48
  button · "8 h" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 53×32 · 24,684 53×48
  button · "10 h" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 61×32 · 85,684 61×48
  button [on] · "12 h" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 79×32 · 154,684 79×48
  button · "Done" labelLarge white · fill primary, r24 · 24,748 342×48
  box · fill onSurface, r2 · 141,830 108×4
```

## 5 weeks
Board `WorkHours-Weeks.dc.html`, state `month` of `WorkHours` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,316 390×528
  heading · "5 weeks" headlineSmall onSurface · 24,354 87×28
  text · "Tap a day to change only that day." bodyMedium onSurfaceVariant · 24,390 210×16
  text · "S" labelMedium onSurfaceVariant · 43,421 7×14
  text · "M" labelMedium onSurfaceVariant · 91,421 10×14
  text · "T" labelMedium onSurfaceVariant · 142,421 7×14
  text · "W" labelMedium onSurfaceVariant · 190,421 11×14
  text · "T" labelMedium onSurfaceVariant · 241,421 7×14
  text · "F" labelMedium onSurfaceVariant · 291,421 7×14
  text · "S" labelMedium onSurfaceVariant · 340,421 7×14
  button [disabled] · "27" labelMedium onSurfaceVariant · says "Sun, Dec 27, Off" · 24,440 45×48
  button [disabled] · "28" labelMedium onPrimaryContainer · icon light_mode onPrimaryContainer · says "Mon, Dec 28, Day" · fill primaryContainer, r12 · 73,440 45×48
  button · "29" labelMedium white · icon light_mode onPrimaryContainer · says "Tue, Dec 29, Day" · fill primaryContainer, r12 · 123,440 45×48
  button · "30" labelMedium onSecondaryContainer · icon dark_mode onSecondaryContainer · says "Wed, Dec 30, Night" · fill secondaryFixedDim, r12 · 172,440 45×48
  button · "31" labelMedium onSecondaryContainer · icon dark_mode onSecondaryContainer · says "Thu, Dec 31, Night" · fill secondaryFixedDim, r12 · 222,440 45×48
  button · "1" labelMedium onSurfaceVariant · says "Fri, Jan 1, Off" · 271,440 45×48
  button · "2" labelMedium onSurfaceVariant · says "Sat, Jan 2, Off" · 321,440 45×48
  button · "3" labelMedium onSurfaceVariant · says "Sun, Jan 3, Off" · 24,492 45×48
  button · "4" labelMedium onSurfaceVariant · says "Mon, Jan 4, Off" · 73,492 45×48
  button · "5" labelMedium onPrimaryContainer · icon light_mode onPrimaryContainer · says "Tue, Jan 5, Day" · fill primaryContainer, r12 · 123,492 45×48
  button · "6" labelMedium onPrimaryContainer · icon light_mode onPrimaryContainer · says "Wed, Jan 6, Day" · fill primaryContainer, r12 · 172,492 45×48
  button · "7" labelMedium onSurfaceVariant · icon edit onSurfaceVariant · says "Thu, Jan 7, Off, changed" · 222,492 45×48
  button · "8" labelMedium onSecondaryContainer · icon dark_mode onSecondaryContainer · says "Fri, Jan 8, Night" · fill secondaryFixedDim, r12 · 271,492 45×48
  button · "9" labelMedium onSurfaceVariant · says "Sat, Jan 9, Off" · 321,492 45×48
  button · "10" labelMedium onSurfaceVariant · says "Sun, Jan 10, Off" · 24,544 45×48
  button · "11" labelMedium onSurfaceVariant · says "Mon, Jan 11, Off" · 73,544 45×48
  button · "12" labelMedium onSurfaceVariant · says "Tue, Jan 12, Off" · 123,544 45×48
  button · "13" labelMedium onPrimaryContainer · icon light_mode onPrimaryContainer · says "Wed, Jan 13, Day" · fill primaryContainer, r12 · 172,544 45×48
  button · "14" labelMedium onPrimaryContainer · icon light_mode onPrimaryContainer · says "Thu, Jan 14, Day" · fill primaryContainer, r12 · 222,544 45×48
  button · "15" labelMedium onSecondaryContainer · icon dark_mode onSecondaryContainer · says "Fri, Jan 15, Night" · fill secondaryFixedDim, r12 · 271,544 45×48
  button · "16" labelMedium onSecondaryContainer · icon dark_mode onSecondaryContainer · says "Sat, Jan 16, Night" · fill secondaryFixedDim, r12 · 321,544 45×48
  button · "17" labelMedium onSurfaceVariant · says "Sun, Jan 17, Off" · 24,596 45×48
  button · "18" labelMedium onSurfaceVariant · says "Mon, Jan 18, Off" · 73,596 45×48
  button · "19" labelMedium onSurfaceVariant · says "Tue, Jan 19, Off" · 123,596 45×48
  button · "20" labelMedium onSurfaceVariant · says "Wed, Jan 20, Off" · 172,596 45×48
  button · "21" labelMedium onPrimaryContainer · icon light_mode onPrimaryContainer · says "Thu, Jan 21, Day" · fill primaryContainer, r12 · 222,596 45×48
  button · "22" labelMedium onPrimaryContainer · icon light_mode onPrimaryContainer · says "Fri, Jan 22, Day" · fill primaryContainer, r12 · 271,596 45×48
  button · "23" labelMedium onSecondaryContainer · icon dark_mode onSecondaryContainer · says "Sat, Jan 23, Night" · fill secondaryFixedDim, r12 · 321,596 45×48
  button · "24" labelMedium onSecondaryContainer · icon dark_mode onSecondaryContainer · says "Sun, Jan 24, Night" · fill secondaryFixedDim, r12 · 24,648 45×48
  button · "25" labelMedium onSurfaceVariant · says "Mon, Jan 25, Off" · 73,648 45×48
  button · "26" labelMedium onSurfaceVariant · says "Tue, Jan 26, Off" · 123,648 45×48
  button · "27" labelMedium onSurfaceVariant · says "Wed, Jan 27, Off" · 172,648 45×48
  button · "28" labelMedium onSurfaceVariant · says "Thu, Jan 28, Off" · 222,648 45×48
  button · "29" labelMedium onPrimaryContainer · icon light_mode onPrimaryContainer · says "Fri, Jan 29, Day" · fill primaryContainer, r12 · 271,648 45×48
  button · "30" labelMedium onPrimaryContainer · icon light_mode onPrimaryContainer · says "Sat, Jan 30, Day" · fill primaryContainer, r12 · 321,648 45×48
  box · fill primaryContainer, r8 · 24,708 24×24
    icon · icon light_mode onPrimaryContainer · 28,712 16×16
  text · "Day" bodyMedium onSurfaceVariant · 56,710 23×20
  box · fill secondaryFixedDim, r8 · 95,708 24×24
    icon · icon dark_mode onSecondaryContainer · 99,712 16×16
  text · "Night" bodyMedium onSurfaceVariant · 127,710 34×20
  text · "Changed" bodyMedium onSurfaceVariant · icon edit onSurfaceVariant · 177,710 79×20
  button · "Done" labelLarge white · fill primary, r24 · 24,748 342×48
  box · fill onSurface, r2 · 141,830 108×4
```

## Change one day
Board `WorkHours-OneDay.dc.html`, state `swap` of `WorkHours` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,516 390×328
  heading · "Wed, Dec 30" headlineSmall onSurface · 24,554 132×28
  text · "Only this day changes." bodyMedium onSurfaceVariant · 24,590 139×16
  radio · "Day shift" bodyLarge onSurface | "7:00 AM – 7:00 PM" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,620 390×60
  radio [on] · "Night shift" bodyLarge onSurface | "7:00 PM – 7:00 AM" bodyMedium onSurfaceVariant · icon radio_button_checked primary · 0,680 390×60
  radio · "Off" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant · 0,740 390×56
  box · fill onSurface, r2 · 141,830 108×4
```

## Tasks that no longer fit
Board `WorkHours-Check.dc.html`, state `check` of `WorkHours` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,372 390×472
  heading · "4 tasks need a new time" headlineSmall onSurface · 24,410 258×28
  text · "Work goes in your shifts. Sleep stays free." bodyMedium onSurfaceVariant · 24,446 259×16
  box · fill primaryContainer, r12 · 24,476 342×56
    text · "Finish slides" labelLarge onPrimaryContainer · 40,488 78×16
    text · "Tomorrow, 7:00 PM · was 10:00 AM" bodySmall onPrimaryContainer · 40,507 188×14
  box · fill primaryContainer, r12 · 24,540 342×56
    text · "Order a gift for Mom" labelLarge onPrimaryContainer · 40,552 128×16
    text · "Thu, Dec 31, 3:00 PM · was 9:30 AM" bodySmall onPrimaryContainer · 40,571 190×14
  box · fill primaryContainer, r12 · 24,604 342×56
    text · "Prepare the Q1 budget" labelLarge onPrimaryContainer · 40,616 141×16
    text · "Thu, Dec 31, 5:00 AM · was 10:30 AM" bodySmall onPrimaryContainer · 40,635 197×14
  box · fill primaryContainer, r12 · 24,668 342×56
    text · "Plan January" labelLarge onPrimaryContainer · 40,680 82×16
    text · "Tue, Jan 5, 7:00 AM · was Mon, Jan 4, 11:00 AM" bodySmall onPrimaryContainer · 40,699 253×14
  button · "Leave them" labelLarge primary · border 1 outline, r24 · 24,748 168×48
  button · "Move them" labelLarge white · fill primary, r24 · 200,748 166×48
  box · fill onSurface, r2 · 141,830 108×4
```

## Saved
Board `WorkHours-Saved.dc.html`, state `saved` of `WorkHours`

```text
Like "Rotating", with these changes
+ status · fill inverseSurface, r4 · 24,684 342×48
+   text · "Hours saved. 4 tasks moved" bodyMedium inverseOnSurface · 40,700 176×16
+   button · "Undo" labelLarge inversePrimary · 309,684 49×48
```

## Back without saving
Board `WorkHours-Discard.dc.html`, state `leave` of `WorkHours` · only the sheet or dialog, the page behind it is unchanged

```text
alertdialog · says "Discard changes?" · fill surfaceContainerHigh, r28 · 39,328 312×188
  heading · "Discard changes?" headlineSmall onSurface · 63,352 264×32
  text · "Your new hours won’t be saved." bodyMedium onSurfaceVariant · 63,400 264×20
  button · "Discard" labelLarge primary · 146,444 71×48
  button · "Keep editing" labelLarge primary · 225,444 102×48
```
