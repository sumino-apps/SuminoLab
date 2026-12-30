# Screen reference 07: Calendar

> Made by a script from the finished boards. Behavior, logic and rules: `../features/07-calendar.md`. How to read these lines: `README.md` in this folder.

## Day
Board `CalendarHome.dc.html`

```text
button · "December 2026" titleLarge onSurface · icon expand_more onSurfaceVariant · says "Show the whole month" · 12,32 207×48
button · icon view_agenda onSurfaceVariant · says "Change view" · 290,32 48×48
button · icon more_vert onSurfaceVariant · says "More options" · 338,32 48×48
text · "S" labelMedium onSurfaceVariant · 38,92 7×16
text · "M" labelMedium onSurfaceVariant · 87,92 10×16
text · "T" labelMedium onSurfaceVariant · 140,92 7×16
text · "W" labelMedium onSurfaceVariant · 190,92 11×16
text · "T" labelMedium onSurfaceVariant · 242,92 7×16
text · "F" labelMedium onSurfaceVariant · 294,92 7×16
text · "S" labelMedium onSurfaceVariant · 345,92 7×16
button · "27" labelLarge onSurface · says "Sunday, December 27, rest day" · 16,112 51×56
button · "28" labelLarge onSurface · says "Monday, December 28, 38% planned" · 67,112 51×56
button [on] · "29" labelLarge white · says "Tuesday, December 29, 75% planned" · fill primary, r18, drawn 36×36 · 118,112 51×56
button · "30" labelLarge onSurface · says "Wednesday, December 30, 56% planned" · 169,112 51×56
button · "31" labelLarge onSurface · says "Thursday, December 31, 56% planned" · 221,112 51×56
button · "1" labelLarge onSurface · says "Friday, January 1, 9% planned" · 272,112 51×56
button · "2" labelLarge onSurface · says "Saturday, January 2, rest day" · 323,112 51×56
button · says "Show the whole month" · 16,168 358×24
box · border 1 surfaceContainerHighest · 0,192 390×548
  heading · "Today" headlineMedium onSurface · 24,214 75×33
  text · "1 h 50 m free · 4 tasks · 2 events" bodyLarge onSurfaceVariant · 24,255 229×19
  text · "9:00 AM" bodySmall onSurfaceVariant · 24,311 51×14
  box · border 1 outlineVariant, r12 · 92,297 274×56
    button · "Reply to emails" labelLarge onSurfaceVariant | "30 m" bodySmall onSurfaceVariant · says "Reply to emails, 9:00 AM, 30 m" · 93,298 224×54
    checkbox [on] · icon check_circle onSurfaceVariant · says "Mark not done: Reply to emails" · 317,298 48×54
  text · "9:30 AM" bodySmall onSurfaceVariant · 24,371 51×14
  box · border 1 outlineVariant, r12 · 92,357 274×56
    button · "Plan the week" labelLarge onSurfaceVariant | "30 m" bodySmall onSurfaceVariant · says "Plan the week, 9:30 AM, 30 m" · 93,358 224×54
    checkbox [on] · icon check_circle onSurfaceVariant · says "Mark not done: Plan the week" · 317,358 48×54
  text · "10:00 AM" bodySmall onSurfaceVariant · 24,431 58×14
  box · fill tertiaryContainer, r12 · 92,417 274×56
    button · "Team call" labelLarge onTertiaryContainer | "30 m · Work" bodySmall onTertiaryContainer · says "Team call, 10:00 AM, 30 m" · 93,418 224×54
    icon · icon event onTertiaryContainer · 331,435 20×20
  text · "11:00 AM" bodySmall onSurfaceVariant · 24,491 58×14
  box · fill primaryContainer, r12 · 92,477 274×56
    button · "Call the bank" labelLarge onPrimaryContainer | "15 m" bodySmall onPrimaryContainer · says "Call the bank, 11:00 AM, 15 m" · 93,478 224×54
    checkbox · icon radio_button_unchecked onPrimaryContainer · says "Mark done: Call the bank" · 317,478 48×54
  text · "11:15 AM" bodySmall onSurfaceVariant · 24,551 58×14
  box · fill primaryContainer, r12 · 92,537 274×80
    button · "Write project report" labelLarge onPrimaryContainer | "1 h 30 m · Work" bodySmall onPrimaryContainer · says "Write project report, 11:15 AM, 1 h 30 m" · 93,538 224×78
    checkbox · icon radio_button_unchecked onPrimaryContainer · says "Mark done: Write project report" · 317,538 48×54
  text · "1:00 PM" bodySmall onSurfaceVariant · 24,635 51×14
  box · fill surfaceContainerHighest, r12 · 92,621 274×68
    button · "Lunch" labelLarge onSurface | "1 h" bodySmall onSurface · says "Lunch, 1:00 PM, 1 h" · 93,622 224×66
    icon · icon coffee onSurface · 331,639 20×20
  text · "2:00 PM" bodySmall onSurfaceVariant · 24,707 51×14
  box · fill tertiaryContainer, r12 · 92,693 274×68
    button · "Doctor visit" labelLarge onTertiaryContainer | "1 h · Personal" bodySmall onTertiaryContainer · says "Doctor visit, 2:00 PM, 1 h" · 93,694 224×66
    icon · icon event onTertiaryContainer · 331,711 20×20
  text · "3:00 PM" bodySmall onSurfaceVariant · 24,779 51×14
  box · fill primaryContainer, r12 · 92,765 274×62
    button · "Buy groceries" labelLarge onPrimaryContainer | "45 m · Home" bodySmall onPrimaryContainer · says "Buy groceries, 3:00 PM, 45 m" · 93,766 224×60
    checkbox · icon radio_button_unchecked onPrimaryContainer · says "Mark done: Buy groceries" · 317,766 48×54
  text · "4:00 PM" bodySmall onSurfaceVariant · 24,845 51×14
  box · fill primaryContainer, r12 · 92,831 274×68
    button · "Gym" labelLarge onPrimaryContainer | "1 h" bodySmall onPrimaryContainer · says "Gym, 4:00 PM, 1 h" · 93,832 224×66
    checkbox · icon radio_button_unchecked onPrimaryContainer · says "Mark done: Gym" · 317,832 48×54
  text · "5:00 PM" bodySmall onSurfaceVariant · 24,920 51×14
  button · "1 h free" bodyMedium onSurfaceVariant · icon add onSurfaceVariant · says "Add a task at 5:00 PM" · 92,903 274×48
button · icon add onPrimaryContainer · says "Add a task" · fill primaryContainer, r16 · 310,668 56×56
box · says "Main" · fill surfaceContainer · 0,740 390×80
  button · "Today" labelMedium onSurfaceVariant · icon today onSurfaceVariant · 8,740 94×80
  button · "Calendar" labelMedium onSurface · icon calendar_month(filled) onSurface · 102,740 94×80
  button · "Tasks" labelMedium onSurfaceVariant · icon checklist onSurfaceVariant · 195,740 94×80
  button · "Insights" labelMedium onSurfaceVariant · icon bar_chart onSurfaceVariant · 288,740 94×80
```

## Month
Board `CalendarHome-Month.dc.html`, state `month` of `CalendarHome`

```text
button [open] · "December 2026" titleLarge onSurface · icon expand_less onSurfaceVariant · says "Show one week" · 12,32 207×48
button · icon today onSurfaceVariant · says "Go to today" · 242,32 48×48
button · icon calendar_view_month onSurfaceVariant · says "Change view" · 290,32 48×48
button · icon more_vert onSurfaceVariant · says "More options" · 338,32 48×48
text · "S" labelMedium onSurfaceVariant · 38,92 7×16
text · "M" labelMedium onSurfaceVariant · 87,92 10×16
text · "T" labelMedium onSurfaceVariant · 140,92 7×16
text · "W" labelMedium onSurfaceVariant · 190,92 11×16
text · "T" labelMedium onSurfaceVariant · 242,92 7×16
text · "F" labelMedium onSurfaceVariant · 294,92 7×16
text · "S" labelMedium onSurfaceVariant · 345,92 7×16
button · "29" labelLarge onSurface · says "Sunday, November 29, rest day" · 16,112 51×52
button · "30" labelLarge onSurface · says "Monday, November 30, 25% planned" · 67,112 51×52
button · "1" labelLarge onSurface · says "Tuesday, December 1, 25% planned" · 118,112 51×52
button · "2" labelLarge onSurface · says "Wednesday, December 2, 19% planned" · 169,112 51×52
button · "3" labelLarge onSurface · says "Thursday, December 3, 47% planned" · 221,112 51×52
button · "4" labelLarge onSurface · says "Friday, December 4, 66% planned" · 272,112 51×52
button · "5" labelLarge onSurface · says "Saturday, December 5, rest day" · 323,112 51×52
button · "6" labelLarge onSurface · says "Sunday, December 6, rest day" · 16,164 51×52
button · "7" labelLarge onSurface · says "Monday, December 7, 38% planned" · 67,164 51×52
button · "8" labelLarge onSurface · says "Tuesday, December 8, 13% planned" · 118,164 51×52
button · "9" labelLarge onSurface · says "Wednesday, December 9, 44% planned" · 169,164 51×52
button · "10" labelLarge onSurface · says "Thursday, December 10, 47% planned" · 221,164 51×52
button · "11" labelLarge onSurface · says "Friday, December 11, 34% planned" · 272,164 51×52
button · "12" labelLarge onSurface · says "Saturday, December 12, rest day" · 323,164 51×52
button · "13" labelLarge onSurface · says "Sunday, December 13, rest day" · 16,216 51×52
button · "14" labelLarge onSurface · says "Monday, December 14, 19% planned" · 67,216 51×52
button · "15" labelLarge onSurface · says "Tuesday, December 15, 25% planned" · 118,216 51×52
button · "16" labelLarge onSurface · says "Wednesday, December 16, 53% planned" · 169,216 51×52
button · "17" labelLarge onSurface · says "Thursday, December 17, 38% planned" · 221,216 51×52
button · "18" labelLarge onSurface · says "Friday, December 18, 53% planned" · 272,216 51×52
button · "19" labelLarge onSurface · says "Saturday, December 19, rest day" · 323,216 51×52
button · "20" labelLarge onSurface · says "Sunday, December 20, rest day" · 16,268 51×52
button · "21" labelLarge onSurface · says "Monday, December 21, 25% planned" · 67,268 51×52
button · "22" labelLarge onSurface · says "Tuesday, December 22, 25% planned" · 118,268 51×52
button · "23" labelLarge onSurface · says "Wednesday, December 23, 19% planned" · 169,268 51×52
button · "24" labelLarge onSurface · says "Thursday, December 24, 47% planned" · 221,268 51×52
button · "25" labelLarge onSurface · says "Friday, December 25, 0% planned" · 272,268 51×52
button · "26" labelLarge onSurface · says "Saturday, December 26, rest day" · 323,268 51×52
button · "27" labelLarge onSurface · says "Sunday, December 27, rest day" · 16,320 51×52
button · "28" labelLarge onSurface · says "Monday, December 28, 38% planned" · 67,320 51×52
button · "29" labelLarge primary · says "Tuesday, December 29, 75% planned" · border 1 primary, r18, drawn 36×36 · 118,320 51×52
button [on] · "30" labelLarge white · says "Wednesday, December 30, 56% planned" · fill primary, r18, drawn 36×36 · 169,320 51×52
button · "31" labelLarge onSurface · says "Thursday, December 31, 56% planned" · 221,320 51×52
button · "1" labelLarge onSurface · says "Friday, January 1, 9% planned" · 272,320 51×52
button · "2" labelLarge onSurface · says "Saturday, January 2, rest day" · 323,320 51×52
button · says "Show one week" · 16,372 358×24
box · border 1 surfaceContainerHighest · 0,396 390×344
  heading · "Tomorrow" headlineMedium onSurface · 24,418 128×33
  text · "4 h free · 2 tasks · 3 events" bodyLarge onSurfaceVariant · 24,459 189×19
  text · "9:00 AM" bodySmall onSurfaceVariant · 24,515 51×14
  box · fill tertiaryContainer, r12 · 92,501 274×56
    button · "Weekly standup" labelLarge onTertiaryContainer | "30 m · Work" bodySmall onTertiaryContainer · says "Weekly standup, 9:00 AM, 30 m" · 93,502 224×54
    icon · icon event onTertiaryContainer · 331,519 20×20
  text · "9:30 AM" bodySmall onSurfaceVariant · 24,578 51×14
  button · "30 m free" bodyMedium onSurfaceVariant · icon add onSurfaceVariant · says "Add a task at 9:30 AM" · 92,561 274×48
  text · "10:00 AM" bodySmall onSurfaceVariant · 24,627 58×14
  box · fill primaryContainer, r12 · 92,613 274×80
    button · "Finish slides" labelLarge onPrimaryContainer | "1 h 30 m · Work" bodySmall onPrimaryContainer · says "Finish slides, 10:00 AM, 1 h 30 m" · 93,614 224×78
    checkbox · icon radio_button_unchecked onPrimaryContainer · says "Mark done: Finish slides" · 317,614 48×54
  text · "11:30 AM" bodySmall onSurfaceVariant · 24,714 58×14
  button · "1 h 30 m free" bodyMedium onSurfaceVariant · icon add onSurfaceVariant · says "Add a task at 11:30 AM" · 92,697 274×48
  text · "1:00 PM" bodySmall onSurfaceVariant · 24,763 51×14
  box · fill surfaceContainerHighest, r12 · 92,749 274×68
    button · "Lunch" labelLarge onSurface | "1 h" bodySmall onSurface · says "Lunch, 1:00 PM, 1 h" · 93,750 224×66
    icon · icon coffee onSurface · 331,767 20×20
  text · "2:00 PM" bodySmall onSurfaceVariant · 24,838 51×14
  button · "30 m free" bodyMedium onSurfaceVariant · icon add onSurfaceVariant · says "Add a task at 2:00 PM" · 92,821 274×48
  text · "2:30 PM" bodySmall onSurfaceVariant · 24,887 51×14
  box · fill tertiaryContainer, r12 · 92,873 274×68
    button · "Design review" labelLarge onTertiaryContainer | "1 h · Work" bodySmall onTertiaryContainer · says "Design review, 2:30 PM, 1 h" · 93,874 224×66
    icon · icon event onTertiaryContainer · 331,891 20×20
  text · "3:00 PM" bodySmall onSurfaceVariant · 24,959 51×14
  box · fill tertiaryContainer, r12 · 92,945 274×62
    button · "Supplier call" labelLarge onTertiaryContainer | "45 m · Work" bodySmall onTertiaryContainer · says "Supplier call, 3:00 PM, 45 m" · 93,946 224×60
    icon · icon event onTertiaryContainer · 331,963 20×20
  text · "3:45 PM" bodySmall onSurfaceVariant · 24,1028 51×14
  button · "45 m free" bodyMedium onSurfaceVariant · icon add onSurfaceVariant · says "Add a task at 3:45 PM" · 92,1011 274×48
  text · "4:30 PM" bodySmall onSurfaceVariant · 24,1077 51×14
  box · fill primaryContainer, r12 · 92,1063 274×62
    button · "Book flights to Denver" labelLarge onPrimaryContainer | "45 m" bodySmall onPrimaryContainer · says "Book flights to Denver, 4:30 PM, 45 m" · 93,1064 224×60
    checkbox · icon radio_button_unchecked onPrimaryContainer · says "Mark done: Book flights to Denver" · 317,1064 48×54
  text · "5:15 PM" bodySmall onSurfaceVariant · 24,1146 51×14
  button · "45 m free" bodyMedium onSurfaceVariant · icon add onSurfaceVariant · says "Add a task at 5:15 PM" · 92,1129 274×48
button · icon add onPrimaryContainer · says "Add a task" · fill primaryContainer, r16 · 310,668 56×56
box · says "Main" · fill surfaceContainer · 0,740 390×80
  button · "Today" labelMedium onSurfaceVariant · icon today onSurfaceVariant · 8,740 94×80
  button · "Calendar" labelMedium onSurface · icon calendar_month(filled) onSurface · 102,740 94×80
  button · "Tasks" labelMedium onSurfaceVariant · icon checklist onSurfaceVariant · 195,740 94×80
  button · "Insights" labelMedium onSurfaceVariant · icon bar_chart onSurfaceVariant · 288,740 94×80
```

## 3 days
Board `CalendarHome-3Days.dc.html`, state `three` of `CalendarHome`

```text
button · "December 2026" titleLarge onSurface · icon expand_more onSurfaceVariant · says "Show the whole month" · 12,32 207×48
button · icon view_column onSurfaceVariant · says "Change view" · 290,32 48×48
button · icon more_vert onSurfaceVariant · says "More options" · 338,32 48×48
box · fill surface · 0,88 390×73
  button · "Tue" labelMedium onSurfaceVariant | "29" labelLarge white · says "Tuesday, December 29, 75% planned" · 56,88 107×72
  button · "Wed" labelMedium onSurfaceVariant | "30" labelLarge onSurface · says "Wednesday, December 30, 56% planned" · 163,88 107×72
  button · "Thu" labelMedium onSurfaceVariant | "31" labelLarge onSurface · says "Thursday, December 31, 56% planned" · 271,88 107×72
button · "Reply to emails" labelMedium onSurfaceVariant · says "Reply to emails, Today, 9:00 AM, 30 m" · fill surface, border 1 outlineVariant, r10 · 56,178 103×34
button · "Plan the week" labelMedium onSurfaceVariant · says "Plan the week, Today, 9:30 AM, 30 m" · fill surface, border 1 outlineVariant, r10 · 56,214 103×34
button · "Team call" labelMedium onTertiaryContainer · says "Team call, Today, 10:00 AM, 30 m" · fill tertiaryContainer, r10 · 56,250 103×34
button · "Call the bank" labelMedium onPrimaryContainer · says "Call the bank, Today, 11:00 AM, 15 m" · fill primaryContainer, r5 · 56,322 103×16
button · "Write project report" labelMedium onPrimaryContainer | "1 h 30 m" bodySmall onPrimaryContainer · says "Write project report, Today, 11:15 AM, 1 h 30 m" · fill primaryContainer, r10 · 56,340 103×106
button · "Lunch" labelMedium onSurface | "1 h" bodySmall onSurface · says "Lunch, Today, 1:00 PM, 1 h" · fill surfaceContainerHighest, r10 · 56,466 103×70
button · "Doctor visit" labelMedium onTertiaryContainer | "1 h" bodySmall onTertiaryContainer · says "Doctor visit, Today, 2:00 PM, 1 h" · fill tertiaryContainer, r10 · 56,538 103×70
button · "Buy groceries" labelMedium onPrimaryContainer | "45 m" bodySmall onPrimaryContainer · says "Buy groceries, Today, 3:00 PM, 45 m" · fill primaryContainer, r10 · 56,610 103×52
button · "Gym" labelMedium onPrimaryContainer | "1 h" bodySmall onPrimaryContainer · says "Gym, Today, 4:00 PM, 1 h" · fill primaryContainer, r10 · 56,682 103×70
button · "Weekly standup" labelMedium onTertiaryContainer · says "Weekly standup, Tomorrow, 9:00 AM, 30 m" · fill tertiaryContainer, r10 · 163,178 103×34
button · "Finish slides" labelMedium onPrimaryContainer | "1 h 30 m" bodySmall onPrimaryContainer · says "Finish slides, Tomorrow, 10:00 AM, 1 h 30 m" · fill primaryContainer, r10 · 163,250 103×106
button · "Lunch" labelMedium onSurface | "1 h" bodySmall onSurface · says "Lunch, Tomorrow, 1:00 PM, 1 h" · fill surfaceContainerHighest, r10 · 163,466 103×70
button · "Design review" labelMedium onTertiaryContainer · says "Design review, Tomorrow, 2:30 PM, 1 h" · fill tertiaryContainer, r10 · 163,574 50×70
button · "Supplier call" labelMedium onTertiaryContainer · says "Supplier call, Tomorrow, 3:00 PM, 45 m" · fill tertiaryContainer, r10 · 215,610 50×52
button · "Book flights to Denver" labelMedium onPrimaryContainer | "45 m" bodySmall onPrimaryContainer · says "Book flights to Denver, Tomorrow, 4:30 PM, 45 m" · fill primaryContainer, r10 · 163,718 103×52
button · "Order a gift for Mom" labelMedium onPrimaryContainer · says "Order a gift for Mom, Thu, Dec 31, 9:30 AM, 30 m" · fill primaryContainer, r10 · 271,214 103×34
button · "Prepare the Q1 budget" labelMedium onPrimaryContainer | "2 h" bodySmall onPrimaryContainer · says "Prepare the Q1 budget, Thu, Dec 31, 10:30 AM, 2 h" · fill primaryContainer, r10 · 271,286 103×142
button · "Lunch" labelMedium onSurface | "1 h" bodySmall onSurface · says "Lunch, Thu, Dec 31, 1:00 PM, 1 h" · fill surfaceContainerHighest, r10 · 271,466 103×70
button · "Lunch with Ana" labelMedium onTertiaryContainer | "1 h" bodySmall onTertiaryContainer · says "Lunch with Ana, Thu, Dec 31, 2:00 PM, 1 h" · fill tertiaryContainer, r10 · 271,538 103×70
button · "Read chapter 3" labelMedium onPrimaryContainer | "1 h" bodySmall onPrimaryContainer · says "Read chapter 3, Thu, Dec 31, 3:30 PM, 1 h" · fill primaryContainer, r10 · 271,646 103×70
button · icon add onPrimaryContainer · says "Add a task" · fill primaryContainer, r16 · 310,668 56×56
box · says "Main" · fill surfaceContainer · 0,740 390×80
  button · "Today" labelMedium onSurfaceVariant · icon today onSurfaceVariant · 8,740 94×80
  button · "Calendar" labelMedium onSurface · icon calendar_month(filled) onSurface · 102,740 94×80
  button · "Tasks" labelMedium onSurfaceVariant · icon checklist onSurfaceVariant · 195,740 94×80
  button · "Insights" labelMedium onSurfaceVariant · icon bar_chart onSurfaceVariant · 288,740 94×80
```

## Week
Board `CalendarHome-Week.dc.html`, state `week` of `CalendarHome`

```text
button · "Dec 27 – Jan 2" titleLarge onSurface · icon expand_more onSurfaceVariant · says "Show the whole month" · 12,32 199×48
button · icon calendar_view_week onSurfaceVariant · says "Change view" · 290,32 48×48
button · icon more_vert onSurfaceVariant · says "More options" · 338,32 48×48
box · fill surface · 0,88 390×101
  button · "S" labelMedium onSurfaceVariant | "27" labelLarge onSurface · says "Sunday, December 27, rest day" · 56,88 46×72
  button · "M" labelMedium onSurfaceVariant | "28" labelLarge onSurface · says "Monday, December 28, 38% planned" · 102,88 46×72
  button · "T" labelMedium onSurfaceVariant | "29" labelLarge white · says "Tuesday, December 29, 75% planned" · fill primary, r18, drawn 36×36 · 148,88 46×72
  button · "W" labelMedium onSurfaceVariant | "30" labelLarge onSurface · says "Wednesday, December 30, 56% planned" · 194,88 46×72
  button · "T" labelMedium onSurfaceVariant | "31" labelLarge onSurface · says "Thursday, December 31, 56% planned" · 240,88 46×72
  button · "F" labelMedium onSurfaceVariant | "1" labelLarge onSurface · says "Friday, January 1, 9% planned" · 286,88 46×72
  button · "S" labelMedium onSurfaceVariant | "2" labelLarge onSurface · says "Saturday, January 2, rest day" · 332,88 46×72
  box · fill tertiaryContainer, r6 · 286,162 44×20
    text · "New Year’s Day" labelSmall onTertiaryContainer · 289,165 75×13
button · "Weekly review" labelSmall onSurfaceVariant · says "Weekly review, Mon, Dec 28, 9:00 AM, 1 h" · fill surface, border 1 outlineVariant, r6 · 102,206 44×70
button · "Clean up" labelSmall onSurfaceVariant · says "Clean up, Mon, Dec 28, 11:00 AM, 30 m" · fill surface, border 1 outlineVariant, r6 · 102,350 44×34
button [disabled] · says "Lunch, Mon, Dec 28, 1:00 PM, 1 h" · fill surfaceContainerHighest, r6 · 102,494 44×70
button · "Reply to emails" labelSmall onSurfaceVariant · says "Reply to emails, Mon, Dec 28, 2:30 PM, 30 m" · fill surface, border 1 outlineVariant, r6 · 102,602 44×34
button · "Gym" labelSmall onSurfaceVariant · says "Gym, Mon, Dec 28, 4:45 PM, 1 h" · fill surface, border 1 outlineVariant, r6 · 102,764 44×70
button · "Reply to emails" labelSmall onSurfaceVariant · says "Reply to emails, Today, 9:00 AM, 30 m" · fill surface, border 1 outlineVariant, r6 · 148,206 44×34
button · "Plan the week" labelSmall onSurfaceVariant · says "Plan the week, Today, 9:30 AM, 30 m" · fill surface, border 1 outlineVariant, r6 · 148,242 44×34
button · "Team call" labelSmall onTertiaryContainer · says "Team call, Today, 10:00 AM, 30 m" · fill tertiaryContainer, r6 · 148,278 44×34
button · "Call the bank" labelSmall onPrimaryContainer · says "Call the bank, Today, 11:00 AM, 15 m" · fill primaryContainer, r5 · 148,350 44×16
button · "Write project report" labelSmall onPrimaryContainer · says "Write project report, Today, 11:15 AM, 1 h 30 m" · fill primaryContainer, r6 · 148,368 44×106
button · says "Lunch, Today, 1:00 PM, 1 h" · fill surfaceContainerHighest, r6 · 148,494 44×70
button · "Doctor visit" labelSmall onTertiaryContainer · says "Doctor visit, Today, 2:00 PM, 1 h" · fill tertiaryContainer, r6 · 148,566 44×70
button · "Buy groceries" labelSmall onPrimaryContainer · says "Buy groceries, Today, 3:00 PM, 45 m" · fill primaryContainer, r6 · 148,638 44×52
button · "Gym" labelSmall onPrimaryContainer · says "Gym, Today, 4:00 PM, 1 h" · fill primaryContainer, r6 · 148,710 44×70
button · "Weekly standup" labelSmall onTertiaryContainer · says "Weekly standup, Tomorrow, 9:00 AM, 30 m" · fill tertiaryContainer, r6 · 194,206 44×34
button · "Finish slides" labelSmall onPrimaryContainer · says "Finish slides, Tomorrow, 10:00 AM, 1 h 30 m" · fill primaryContainer, r6 · 194,278 44×106
button · says "Lunch, Tomorrow, 1:00 PM, 1 h" · fill surfaceContainerHighest, r6 · 194,494 44×70
button · "Design review" labelSmall onTertiaryContainer · says "Design review, Tomorrow, 2:30 PM, 1 h" · fill tertiaryContainer, r6 · 194,602 20×70
button · "Supplier call" labelSmall onTertiaryContainer · says "Supplier call, Tomorrow, 3:00 PM, 45 m" · fill tertiaryContainer, r6 · 216,638 20×52
button · "Book flights to Denver" labelSmall onPrimaryContainer · says "Book flights to Denver, Tomorrow, 4:30 PM, 45 m" · fill primaryContainer, r6 · 194,746 44×52
button · "Order a gift for Mom" labelSmall onPrimaryContainer · says "Order a gift for Mom, Thu, Dec 31, 9:30 AM, 30 m" · fill primaryContainer, r6 · 240,242 44×34
button · "Prepare the Q1 budget" labelSmall onPrimaryContainer · says "Prepare the Q1 budget, Thu, Dec 31, 10:30 AM, 2 h" · fill primaryContainer, r6 · 240,314 44×142
button · says "Lunch, Thu, Dec 31, 1:00 PM, 1 h" · fill surfaceContainerHighest, r6 · 240,494 44×70
button · "Lunch with Ana" labelSmall onTertiaryContainer · says "Lunch with Ana, Thu, Dec 31, 2:00 PM, 1 h" · fill tertiaryContainer, r6 · 240,566 44×70
button · "Read chapter 3" labelSmall onPrimaryContainer · says "Read chapter 3, Thu, Dec 31, 3:30 PM, 1 h" · fill primaryContainer, r6 · 240,674 44×70
button · "Fix the bike" labelSmall onPrimaryContainer · says "Fix the bike, Fri, Jan 1, 10:00 AM, 45 m" · fill primaryContainer, r6 · 286,278 44×52
button · says "Lunch, Fri, Jan 1, 1:00 PM, 1 h" · fill surfaceContainerHighest, r6 · 286,494 44×70
button · icon add onPrimaryContainer · says "Add a task" · fill primaryContainer, r16 · 310,668 56×56
box · says "Main" · fill surfaceContainer · 0,740 390×80
  button · "Today" labelMedium onSurfaceVariant · icon today onSurfaceVariant · 8,740 94×80
  button · "Calendar" labelMedium onSurface · icon calendar_month(filled) onSurface · 102,740 94×80
  button · "Tasks" labelMedium onSurfaceVariant · icon checklist onSurfaceVariant · 195,740 94×80
  button · "Insights" labelMedium onSurfaceVariant · icon bar_chart onSurfaceVariant · 288,740 94×80
```

## Rest day
Board `CalendarHome-Rest.dc.html`, state `rest` of `CalendarHome`

```text
button · "January 2027" titleLarge onSurface · icon expand_more onSurfaceVariant · says "Show the whole month" · 12,32 185×48
button · icon today onSurfaceVariant · says "Go to today" · 242,32 48×48
button · icon view_agenda onSurfaceVariant · says "Change view" · 290,32 48×48
button · icon more_vert onSurfaceVariant · says "More options" · 338,32 48×48
text · "S" labelMedium onSurfaceVariant · 38,92 7×16
text · "M" labelMedium onSurfaceVariant · 87,92 10×16
text · "T" labelMedium onSurfaceVariant · 140,92 7×16
text · "W" labelMedium onSurfaceVariant · 190,92 11×16
text · "T" labelMedium onSurfaceVariant · 242,92 7×16
text · "F" labelMedium onSurfaceVariant · 294,92 7×16
text · "S" labelMedium onSurfaceVariant · 345,92 7×16
button · "27" labelLarge onSurface · says "Sunday, December 27, rest day" · 16,112 51×56
button · "28" labelLarge onSurface · says "Monday, December 28, 38% planned" · 67,112 51×56
button · "29" labelLarge primary · says "Tuesday, December 29, 75% planned" · border 1 primary, r18, drawn 36×36 · 118,112 51×56
button · "30" labelLarge onSurface · says "Wednesday, December 30, 56% planned" · 169,112 51×56
button · "31" labelLarge onSurface · says "Thursday, December 31, 56% planned" · 221,112 51×56
button · "1" labelLarge onSurface · says "Friday, January 1, 9% planned" · 272,112 51×56
button [on] · "2" labelLarge white · says "Saturday, January 2, rest day" · fill primary, r18, drawn 36×36 · 323,112 51×56
button · says "Show the whole month" · 16,168 358×24
box · border 1 surfaceContainerHighest · 0,192 390×548
  heading · "Sat, Jan 2" headlineMedium onSurface · 24,214 122×33
  text · "A rest day. Nothing planned." bodyLarge onSurfaceVariant · 24,255 199×19
button · icon add onPrimaryContainer · says "Add a task" · fill primaryContainer, r16 · 310,668 56×56
box · says "Main" · fill surfaceContainer · 0,740 390×80
  button · "Today" labelMedium onSurfaceVariant · icon today onSurfaceVariant · 8,740 94×80
  button · "Calendar" labelMedium onSurface · icon calendar_month(filled) onSurface · 102,740 94×80
  button · "Tasks" labelMedium onSurfaceVariant · icon checklist onSurfaceVariant · 195,740 94×80
  button · "Insights" labelMedium onSurfaceVariant · icon bar_chart onSurfaceVariant · 288,740 94×80
```

## Moving a task
Board `CalendarHome-Drag.dc.html`, state `drag` of `CalendarHome`

```text
Like "3 days", with these changes
+ button · "Goes here" labelMedium primary | "45 m" bodySmall primary · says "Goes here, Tomorrow, 3:45 PM, 45 m" · fill surface, border 2 primary dashed, r10 · 163,664 103×52
+ button · "Buy groceries" labelMedium white | "45 m" bodySmall white · says "Buy groceries, Tomorrow, 2:30 PM, 45 m" · fill primary, r10 · 163,574 103×52
+ box · fill primary, r6 · 2,663 53×24
+   text · "3:45 PM" labelMedium white · 6,667 45×16
- button · "Buy groceries" | "45 m" · says "Buy groceries, Today, 3:00 PM, 45 m"
- button · icon add · says "Add a task"
```

## Moved
Board `CalendarHome-Moved.dc.html`, state `moved` of `CalendarHome`

```text
Like "3 days", with these changes
+   button · "Tue" labelMedium onSurfaceVariant | "29" labelLarge white · says "Tuesday, December 29, 66% planned" · 56,88 107×72
+   button · "Wed" labelMedium onSurfaceVariant | "30" labelLarge onSurface · says "Wednesday, December 30, 66% planned" · 163,88 107×72
+ button · "Buy groceries" labelMedium onPrimaryContainer | "45 m" bodySmall onPrimaryContainer · says "Buy groceries, Tomorrow, 3:45 PM, 45 m" · fill primaryContainer, r10 · 163,664 103×52
+ status · fill inverseSurface, r4 · 24,608 342×48
+   text · "Moved to tomorrow, 3:45 PM" bodyMedium inverseOnSurface · 40,624 179×16
+   button · "Undo" labelLarge inversePrimary · 309,608 49×48
- button · "Tue" | "29" · says "Tuesday, December 29, 75% planned"
- button · "Wed" | "30" · says "Wednesday, December 30, 56% planned"
- button · "Buy groceries" | "45 m" · says "Buy groceries, Today, 3:00 PM, 45 m"
```

## All-day event
Board `CalendarHome-Holiday.dc.html`, state `holiday` of `CalendarHome`

```text
Like "Rest day", with these changes
+ button [on] · "1" labelLarge white · says "Friday, January 1, 9% planned" · fill primary, r18, drawn 36×36 · 272,112 51×56
+ button · "2" labelLarge onSurface · says "Saturday, January 2, rest day" · 323,112 51×56
+   heading · "Fri, Jan 1" headlineMedium onSurface · 24,214 113×33
+   text · "7 h 15 m free · 1 task" bodyLarge onSurfaceVariant · 24,255 149×19
+   text · "All day" bodySmall onSurfaceVariant · 24,297 60×40
+   box · fill tertiaryContainer, r12 · 92,297 274×40
+     text · "New Year’s Day" labelLarge onTertiaryContainer · 108,309 96×16
+   text · "9:00 AM" bodySmall onSurfaceVariant · 24,366 51×14
+   button · "1 h free" bodyMedium onSurfaceVariant · icon add onSurfaceVariant · says "Add a task at 9:00 AM" · 92,349 274×48
+   text · "10:00 AM" bodySmall onSurfaceVariant · 24,415 58×14
+   box · fill primaryContainer, r12 · 92,401 274×62
+     button · "Fix the bike" labelLarge onPrimaryContainer | "45 m · Home" bodySmall onPrimaryContainer · says "Fix the bike, 10:00 AM, 45 m" · 93,402 224×60
+     checkbox · icon radio_button_unchecked onPrimaryContainer · says "Mark done: Fix the bike" · 317,402 48×54
+   text · "10:45 AM" bodySmall onSurfaceVariant · 24,484 58×14
+   button · "2 h 15 m free" bodyMedium onSurfaceVariant · icon add onSurfaceVariant · says "Add a task at 10:45 AM" · 92,467 274×48
+   text · "1:00 PM" bodySmall onSurfaceVariant · 24,533 51×14
+   box · fill surfaceContainerHighest, r12 · 92,519 274×68
+     button · "Lunch" labelLarge onSurface | "1 h" bodySmall onSurface · says "Lunch, 1:00 PM, 1 h" · 93,520 224×66
+     icon · icon coffee onSurface · 331,537 20×20
+   text · "2:00 PM" bodySmall onSurfaceVariant · 24,608 51×14
+   button · "4 h free" bodyMedium onSurfaceVariant · icon add onSurfaceVariant · says "Add a task at 2:00 PM" · 92,591 274×48
- button · "1" · says "Friday, January 1, 9% planned"
- button [on] · "2" · says "Saturday, January 2, rest day"
- heading · "Sat, Jan 2"
- text · "A rest day. Nothing planned."
```

## Calendar event
Board `CalendarHome-Event.dc.html`, state `event` of `CalendarHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,512 390×332
  heading · "Doctor visit" headlineSmall onSurface · 24,550 121×28
  text · "Today, 2:00 – 3:00 PM · Personal" bodyMedium onSurfaceVariant · 24,586 203×16
  menuitem · "Directions" bodyLarge onSurface | "120 Main St" bodyMedium onSurfaceVariant · icon directions onSurfaceVariant · 0,616 390×60
  menuitem · "Open in Calendar" bodyLarge onSurface | "Change it or its reminder there" bodyMedium onSurfaceVariant · icon open_in_new onSurfaceVariant · 0,676 390×60
  switch [on] · "Plan around it" bodyLarge onSurface | "No task lands here" bodyMedium onSurfaceVariant · icon event_busy onSurfaceVariant · 0,736 390×60
  box · fill onSurface, r2 · 141,830 108×4
```

## Task options
Board `CalendarHome-Task.dc.html`, state `task` of `CalendarHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,464 390×380
  heading · "Buy groceries" headlineSmall onSurface · 24,502 145×28
  text · "Today, 3:00 – 3:45 PM" bodyMedium onSurfaceVariant · 24,538 138×16
  button · "Edit" bodyLarge onSurface · icon edit onSurfaceVariant · 0,568 390×56
  menuitem · "Change time" bodyLarge onSurface · icon schedule onSurfaceVariant · 0,624 390×56
  menuitem · "Move to tomorrow" bodyLarge onSurface | "11:30 AM" bodyMedium onSurfaceVariant · icon event_upcoming onSurfaceVariant · 0,680 390×60
  menuitem · "Delete" bodyLarge onSurface · icon delete onSurfaceVariant · 0,740 390×56
  box · fill onSurface, r2 · 141,830 108×4
```

## Change time
Board `CalendarHome-PickTime.dc.html`, state `pick` of `CalendarHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,332 390×512
  heading · "Pick a time" headlineSmall onSurface · 24,370 118×28
  text · "Buy groceries · 45 m" bodyMedium onSurfaceVariant · 24,406 127×16
  radio [on] · "Today, 3:00 PM" bodyLarge onSurface | "Until 3:45 PM" bodyMedium onSurfaceVariant · icon radio_button_checked primary · 0,436 390×60
  radio · "Today, 5:00 PM" bodyLarge onSurface | "Until 5:45 PM" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,496 390×60
  radio · "Tomorrow, 11:30 AM" bodyLarge onSurface | "Until 12:15 PM" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,556 390×60
  radio · "Thu, Dec 31, 4:30 PM" bodyLarge onSurface | "Until 5:15 PM" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,616 390×60
  radio · "Fri, Jan 1, 9:00 AM" bodyLarge onSurface | "Until 9:45 AM" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,676 390×60
  radio · "Waiting" bodyLarge onSurface | "Without a time, in Tasks" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,736 390×60
  box · fill onSurface, r2 · 141,830 108×4
```

## Tap a done task
Board `CalendarHome-DoneTask.dc.html`, state `did` of `CalendarHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,520 390×324
  heading · "Reply to emails" headlineSmall onSurface · 24,558 162×28
  text · "Done · Today, 9:00 – 9:30 AM" bodyMedium onSurfaceVariant · 24,594 181×16
  menuitem · "Not done" bodyLarge onSurface · icon undo onSurfaceVariant · 0,624 390×56
  menuitem · "Do it again" bodyLarge onSurface | "A new task with the same details" bodyMedium onSurfaceVariant · icon content_copy onSurfaceVariant · 0,680 390×60
  menuitem · "Delete" bodyLarge onSurface · icon delete onSurfaceVariant · 0,740 390×56
  box · fill onSurface, r2 · 141,830 108×4
```

## Tap a break
Board `CalendarHome-Break.dc.html`, state `brk` of `CalendarHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,520 390×324
  heading · "Lunch" headlineSmall onSurface · 24,558 65×28
  text · "Tomorrow, 1:00 – 2:00 PM · Only this day changes" bodyMedium onSurfaceVariant · 24,594 310×16
  menuitem · "Change time" bodyLarge onSurface · icon schedule onSurfaceVariant · 0,624 390×56
  menuitem · "Skip it tomorrow" bodyLarge onSurface · icon event_busy onSurfaceVariant · 0,680 390×56
  button · "Breaks on other days" bodyLarge onSurface | "In Hours" bodyMedium onSurfaceVariant · icon work onSurfaceVariant · 0,736 390×60
  box · fill onSurface, r2 · 141,830 108×4
```

## Move a break, one day only
Board `CalendarHome-BreakTime.dc.html`, state `brkT` of `CalendarHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,392 390×452
  heading · "Move lunch" headlineSmall onSurface · 24,430 123×28
  text · "Only tomorrow changes. Free times only." bodyMedium onSurfaceVariant · 24,466 253×16
  radio · "11:30 AM" bodyLarge onSurface | "Until 12:30 PM" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,496 390×60
  radio · "12:00 PM" bodyLarge onSurface | "Until 1:00 PM" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,556 390×60
  radio · "12:30 PM" bodyLarge onSurface | "Until 1:30 PM" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,616 390×60
  radio [on] · "1:00 PM" bodyLarge onSurface | "Until 2:00 PM" bodyMedium onSurfaceVariant · icon radio_button_checked primary · 0,676 390×60
  radio · "1:30 PM" bodyLarge onSurface | "Until 2:30 PM" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,736 390×60
  box · fill onSurface, r2 · 141,830 108×4
```

## The + button or a free row
Board `CalendarHome-Add.dc.html`, state `add` of `CalendarHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,420 390×424
  heading · "New task" headlineSmall onSurface · 24,458 99×28
  label · "Name" bodySmall onSurfaceVariant · border 1 outline, r4, drawn 342×56 · 24,508 342×56
    text field · value "Pick up the parcel" · border 1 outline, r4 · 24,508 342×56
  text · "Length" labelLarge onSurfaceVariant · 0,580 390×20
  button · "15 m" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 66×32 · 24,600 66×48
  button [on] · "30 m" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 84×32 · 98,600 84×48
  button · "1 h" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 53×32 · 189,600 53×48
  button · "1 h 30 m" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 88×32 · 250,600 88×48
  icon · icon info primary · 24,656 24×24
  text · "Thu, Dec 31 at 4:30 PM" bodyMedium onSurface · 60,660 144×16
  button · "Add" labelLarge white · fill primary, r24 · 24,696 342×48
  button · "More details" labelLarge primary · 0,748 390×48
  box · fill onSurface, r2 · 141,830 108×4
```

## Views
Board `CalendarHome-Views.dc.html`, state `views` of `CalendarHome` · only the menu, the page behind it is unchanged

```text
menu · fill surfaceContainer, r4 · 110,76 232×208
  menuitem · "Day" bodyLarge onSurface · icon view_agenda onSurfaceVariant · fill secondaryContainer · 110,84 232×48
  menuitem · "3 days" bodyLarge onSurface · icon view_column onSurfaceVariant · 110,132 232×48
  menuitem · "Week" bodyLarge onSurface · icon calendar_view_week onSurfaceVariant · 110,180 232×48
  menuitem · "Month" bodyLarge onSurface · icon calendar_view_month onSurfaceVariant · 110,228 232×48
```

## More options
Board `CalendarHome-Menu.dc.html`, state `more` of `CalendarHome` · only the menu, the page behind it is unchanged

```text
menu · fill surfaceContainer, r4 · 150,76 232×352
  menuitem · "When am I free?" bodyLarge onSurface · icon schedule onSurfaceVariant · 150,84 232×48
  menuitem · "Copy this day" bodyLarge onSurface · icon content_copy onSurfaceVariant · 150,132 232×48
  menuitem · "Day templates" bodyLarge onSurface · icon dashboard onSurfaceVariant · 150,180 232×48
  menuitem · "New calendar event" bodyLarge onSurface · icon event onSurfaceVariant · 150,228 232×48
  menuitem · "Calendars" bodyLarge onSurface · icon calendar_month onSurfaceVariant · 150,276 232×48
  menuitem · "Plan your week" bodyLarge onSurface · icon date_range onSurfaceVariant · 150,324 232×48
  menuitem · "Hours" bodyLarge onSurface · icon work_history onSurfaceVariant · 150,372 232×48
```

## When am I free?
Board `CalendarHome-Free.dc.html`, state `free` of `CalendarHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,426 390×418
  heading · "When am I free?" headlineSmall onSurface · 24,464 172×28
  text · "Free times of 1 hour or more. Your plans stay private." bodyMedium onSurfaceVariant · 24,500 328×16
  button · "Today" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 72×32 · 24,530 72×48
  button [on] · "This week" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 115×32 · 104,530 115×48
  button · "Next week" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 99×32 · 227,530 99×48
  box · border 1 outlineVariant, r12 · 24,586 342×146
    text · "Today: 5:00 – 6:00 PM Tomorrow: 11:30 AM – 1:00 PM Thu, Dec 31: 4:30 – 6:00 PM Fri, Jan 1: 9:00 – 10:00 AM, 10:45 AM – 1:00 PM, 2:00 – 6:00 PM" bodyLarge onSurface · 41,601 280×115
  button · "Copy" labelLarge primary · border 1 outline, r24 · 24,748 168×48
  button · "Share" labelLarge white · fill primary, r24 · 200,748 166×48
  box · fill onSurface, r2 · 141,830 108×4
```

## Copy this day
Board `CalendarHome-Copy.dc.html`, state `copy` of `CalendarHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,296 390×548
  heading · "Copy this day" headlineSmall onSurface · 24,334 143×28
  text · "6 tasks from today" bodyMedium onSurfaceVariant · 24,370 116×16
  radio [on] · "Tomorrow" bodyLarge onSurface | "4 h free" bodyMedium onSurfaceVariant · icon radio_button_checked primary · 0,400 390×60
  radio · "Thu, Dec 31" bodyLarge onSurface | "3 h 30 m free" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,460 390×60
  radio · "Fri, Jan 1" bodyLarge onSurface | "7 h 15 m free" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,520 390×60
  radio · "Mon, Jan 4" bodyLarge onSurface | "6 h 30 m free" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,580 390×60
  radio · "Tue, Jan 5" bodyLarge onSurface | "7 h 15 m free" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,640 390×60
  icon · icon info primary · 24,708 24×24
  text · "2 tasks don’t fit and will wait" bodyMedium onSurface · 60,712 175×16
  button · "Copy" labelLarge white · fill primary, r24 · 24,748 342×48
  box · fill onSurface, r2 · 141,830 108×4
```

## Day templates
Board `CalendarHome-Templates.dc.html`, state `templates` of `CalendarHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,516 390×328
  heading · "Day templates" headlineSmall onSurface · 24,554 153×28
  text · "Tasks go into the free time of today." bodyMedium onSurfaceVariant · 24,590 222×16
  menuitem · "Work day" bodyLarge onSurface | "Reply to emails, Deep work, Follow-ups" bodyMedium onSurfaceVariant · icon dashboard onSurfaceVariant · 0,620 390×60
  menuitem · "Study day" bodyLarge onSurface | "Read, Practice, Review notes" bodyMedium onSurfaceVariant · icon dashboard onSurfaceVariant · 0,680 390×60
  menuitem · "Save this day as a template" bodyLarge onSurface · icon add onSurfaceVariant · 0,740 390×56
  box · fill onSurface, r2 · 141,830 108×4
```

## Day templates with your own
Board `CalendarHome-MyTemplates.dc.html`, state `tplMine` of `CalendarHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,456 390×388
  heading · "Day templates" headlineSmall onSurface · 24,494 153×28
  text · "Tasks go into the free time of today." bodyMedium onSurfaceVariant · 24,530 222×16
  menuitem · "Work day" bodyLarge onSurface | "Reply to emails, Deep work, Follow-ups" bodyMedium onSurfaceVariant · icon dashboard onSurfaceVariant · 0,560 390×60
  menuitem · "Study day" bodyLarge onSurface | "Read, Practice, Review notes" bodyMedium onSurfaceVariant · icon dashboard onSurfaceVariant · 0,620 390×60
  menuitem · "Gym day" bodyLarge onSurface | "Gym, Buy groceries" bodyMedium onSurfaceVariant · icon dashboard onSurfaceVariant · 0,680 330×60
  button · icon delete onSurfaceVariant · says "Delete Gym day" · 330,686 48×48
  menuitem · "Save this day as a template" bodyLarge onSurface · icon add onSurfaceVariant · 0,740 390×56
  box · fill onSurface, r2 · 141,830 108×4
```

## Save this day as a template
Board `CalendarHome-NewTemplate.dc.html`, state `tplName` of `CalendarHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,548 390×296
  heading · "Save as a template" headlineSmall onSurface · 24,586 202×28
  text · "6 tasks from today. Events are left out." bodyMedium onSurfaceVariant · 24,622 238×16
  label · "Name" bodySmall onSurfaceVariant · border 1 outline, r4, drawn 342×56 · 24,660 342×56
    text field · value "Gym day" · border 1 outline, r4 · 24,660 342×56
  button · "Save" labelLarge white · fill primary, r24 · 24,748 342×48
  box · fill onSurface, r2 · 141,830 108×4
```

## Calendars
Board `CalendarHome-Calendars.dc.html`, state `calendars` of `CalendarHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,400 390×444
  heading · "Calendars" headlineSmall onSurface · 24,438 108×28
  switch [on] · "Personal" bodyLarge onSurface · icon circle(filled) primary · 0,480 390×56
  switch [on] · "Work" bodyLarge onSurface · icon circle(filled) tertiary · 0,536 390×56
  switch [on] · "Holidays" bodyLarge onSurface · icon circle(filled) secondary · 0,592 390×56
  switch · "Show my tasks in other calendars" bodyLarge onSurface | "Adds them to your phone calendar" bodyMedium onSurfaceVariant · icon sync_alt onSurfaceVariant · 0,648 390×84
  button · "Done" labelLarge white · fill primary, r24 · 24,748 342×48
  box · fill onSurface, r2 · 141,830 108×4
```

## Calendar not connected
Board `CalendarHome-Off.dc.html`, state `off` of `CalendarHome`

```text
Like "Day", with these changes
+ button [on] · "29" labelLarge white · says "Tuesday, December 29, 56% planned" · fill primary, r18, drawn 36×36 · 118,112 51×56
+ button · "30" labelLarge onSurface · says "Wednesday, December 30, 28% planned" · 169,112 51×56
+ button · "31" labelLarge onSurface · says "Thursday, December 31, 44% planned" · 221,112 51×56
+   text · "2 h 50 m free · 4 tasks" bodyLarge onSurfaceVariant · 24,255 157×19
+     text · "Show your calendar events" titleMedium onSurface · 81,314 268×24
+     text · "So no task lands on top of a meeting." bodyMedium onSurfaceVariant · 81,342 268×20
+     button · "Not now" labelLarge primary · 161,370 76×48
+     button · "Show events" labelLarge primary · 246,370 104×48
+   button · "1 h free" bodyMedium onSurfaceVariant · icon add onSurfaceVariant · says "Add a task at 2:00 PM" · 92,779 274×48
- button [on] · "29" · says "Tuesday, December 29, 75% planned"
- button · "30" · says "Wednesday, December 30, 56% planned"
- button · "31" · says "Thursday, December 31, 56% planned"
- text · "1 h 50 m free · 4 tasks · 2 events"
- text · "10:00 AM"
- box
- button · "Team call" | "30 m · Work" · says "Team call, 10:00 AM, 30 m"
- box
- button · "Doctor visit" | "1 h · Personal" · says "Doctor visit, 2:00 PM, 1 h"
```

## Permission
Board `CalendarHome-Permission.dc.html`, state `dialog` of `CalendarHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerHigh, r28 · 39,282 312×280
  icon · icon calendar_today primary · 183,304 24×28
  text · "Allow" bodyLarge onSurface | "Dayshift" titleMedium onSurface | "to access your calendar?" bodyLarge onSurface · 63,350 264×48
  button · "Allow" labelLarge onPrimaryContainer · fill primaryContainer, r20 · 63,422 264×56
  button · "Don’t allow" labelLarge onPrimaryContainer · fill primaryContainer, r4 · 63,482 264×56
```

## Calendar blocked
Board `CalendarHome-Blocked.dc.html`, state `blocked` of `CalendarHome`

```text
Like "Calendar not connected", with these changes
+     icon · icon lock onSurfaceVariant · 41,314 24×68
+     text · "Calendar is blocked" titleMedium onSurface · 81,314 268×24
+     text · "Allow Calendar in your phone settings to see events here." bodyMedium onSurfaceVariant · 81,342 268×40
+     button · "Open settings" labelLarge primary · 238,390 111×48
- icon · icon event
- text · "Show your calendar events"
- text · "So no task lands on top of a meeting."
- button · "Show events"
```
