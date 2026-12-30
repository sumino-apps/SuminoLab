# Screen reference 16: Widgets

> Made by a script from the finished boards. Behavior, logic and rules: `../features/16-widgets.md`. How to read these lines: `README.md` in this folder.

## All sizes
Board `WidgetHome.dc.html`

```text
text · "10:40" labelLarge onSurface · 20,4 36×16
icon · icon signal_wifi_4_bar onSurface · 318,4 16×16
icon · icon signal_cellular_4_bar onSurface · 338,4 16×16
icon · icon battery_full onSurface · 358,4 16×16
box · fill surface, r28 · 16,48 358×196
  button · "1 h 50 m free" titleMedium onSurface · 32,60 282×24
  button · icon add primary · says "Add a task" · 322,48 48×48
  text · "11:00 AM" bodySmall onSurfaceVariant · 32,113 58×14
  box · fill primaryContainer, r12 · 100,96 262×48
    text · "Call the bank" labelLarge onPrimaryContainer · 113,104 81×16
    text · "15 m" bodySmall onPrimaryContainer · 113,123 27×14
    button · icon radio_button_unchecked onPrimaryContainer · says "Mark done: Call the bank" · 313,97 48×46
  text · "11:15 AM" bodySmall onSurfaceVariant · 32,165 58×14
  box · fill primaryContainer, r12 · 100,148 262×48
    text · "Write project report" labelLarge onPrimaryContainer · 113,156 121×16
    text · "1 h 30 m" bodySmall onPrimaryContainer · 113,175 46×14
    button · icon radio_button_unchecked onPrimaryContainer · says "Mark done: Write project report" · 313,149 48×46
  text · "1:00 PM" bodySmall onSurfaceVariant · 32,217 51×14
  box · fill surfaceContainerHighest, r12 · 100,200 262×48
    text · "Lunch" labelLarge onSurface · 113,208 38×16
    text · "1 h" bodySmall onSurface · 113,227 16×14
    icon · icon coffee onSurface · 327,214 20×20
  text · "2:00 PM" bodySmall onSurfaceVariant · 32,269 51×14
  box · fill tertiaryContainer, r12 · 100,252 262×48
    text · "Doctor visit" labelLarge onTertiaryContainer · 113,260 71×16
    text · "1 h" bodySmall onTertiaryContainer · 113,279 16×14
    icon · icon event onTertiaryContainer · 327,266 20×20
  text · "3:00 PM" bodySmall onSurfaceVariant · 32,321 51×14
  box · fill primaryContainer, r12 · 100,304 262×48
    text · "Buy groceries" labelLarge onPrimaryContainer · 113,312 86×16
    text · "45 m" bodySmall onPrimaryContainer · 113,331 27×14
    button · icon radio_button_unchecked onPrimaryContainer · says "Mark done: Buy groceries" · 313,305 48×46
  text · "4:00 PM" bodySmall onSurfaceVariant · 32,373 51×14
  box · fill primaryContainer, r12 · 100,356 262×48
    text · "Gym" labelLarge onPrimaryContainer · 113,364 29×16
    text · "1 h" bodySmall onPrimaryContainer · 113,383 16×14
    button · icon radio_button_unchecked onPrimaryContainer · says "Mark done: Gym" · 313,357 48×46
box · fill surface, r28 · 16,260 175×196
  button · "Up next" labelMedium onSurfaceVariant | "Call the bank" titleMedium onSurface | "11:00 AM, 15 m" bodyMedium onSurfaceVariant · 16,260 175×136
  button · icon play_arrow(filled) white · says "Start Call the bank" · fill primary, r20, drawn 40×40 · 131,396 48×48
box · fill surface, r28 · 207,260 167×92
  button · "Up next" labelMedium onSurfaceVariant | "Call the bank" labelLarge onSurface · 223,288 83×36
  button · icon play_arrow(filled) white · says "Start Call the bank" · fill primary, r20, drawn 40×40 · 314,282 48×48
box · fill surface, r28 · 207,364 80×92
  button · "Task" labelMedium onPrimaryContainer · icon add onPrimaryContainer · says "Add a task" · fill primaryContainer · 207,364 80×92
4 × box 56×56, r28 · fills white 50% ×4 · from 24,740 to 310,740
box · fill onSurface, r2 · 141,830 108×4
```

## Today, large
Board `WidgetHome-Large.dc.html`, state `large` of `WidgetHome`

```text
Like "All sizes", with these changes
- button · "Up next" | "Call the bank" | "11:00 AM, 15 m"
- button · "Task" · icon add · says "Add a task"
```

## Too full
Board `WidgetHome-Full.dc.html`, state `full` of `WidgetHome`

```text
Like "All sizes", with these changes
+   button · "2 tasks don’t fit" titleMedium onSurface · 32,60 183×24
+   button · "Replan" labelLarge onTertiaryContainer · fill tertiaryContainer, r16, drawn 75×32 · 223,48 91×48
+   box · border 1 outline, r12 · 100,96 262×48
+     text · "45 m · needs a new time" bodySmall onSurface · 113,123 130×14
+   box · border 1 outline, r12 · 100,148 262×48
+     text · "1 h · needs a new time" bodySmall onSurface · 113,175 119×14
- button · "1 h 50 m free"
- text · "3:00 PM"
- text · "45 m"
- text · "4:00 PM"
```

## All done
Board `WidgetHome-Done.dc.html`, state `all` of `WidgetHome`

```text
text · "5:15" labelLarge onSurface · 20,4 28×16
icon · icon signal_wifi_4_bar onSurface · 318,4 16×16
icon · icon signal_cellular_4_bar onSurface · 338,4 16×16
icon · icon battery_full onSurface · 358,4 16×16
box · fill surface, r28 · 16,48 358×196
  button · "All done today" titleMedium onSurface · 32,60 282×24
  button · icon add primary · says "Add a task" · 322,48 48×48
  text · "9:00 AM" bodySmall onSurfaceVariant · 32,113 51×14
  box · fill tertiaryContainer, r12 · 100,96 262×48
    text · "Weekly standup" labelLarge onTertiaryContainer · 113,104 99×16
    text · "Tomorrow, 30 m" bodySmall onTertiaryContainer · 113,123 86×14
    icon · icon event onTertiaryContainer · 327,110 20×20
  text · "10:00 AM" bodySmall onSurfaceVariant · 32,165 58×14
  box · fill primaryContainer, r12 · 100,148 262×48
    text · "Finish slides" labelLarge onPrimaryContainer · 113,156 78×16
    text · "Tomorrow, 1 h 30 m" bodySmall onPrimaryContainer · 113,175 106×14
    icon · icon schedule onPrimaryContainer · 327,162 20×20
box · fill surface, r28 · 16,260 175×196
  button · "Tomorrow" labelMedium onSurfaceVariant | "Weekly standup" titleMedium onSurface | "9:00 AM" bodyMedium onSurfaceVariant · 16,260 175×184
box · fill surface, r28 · 207,260 167×92
  button · "Tomorrow" labelMedium onSurfaceVariant | "Weekly standup" labelLarge onSurface · 223,288 139×36
box · fill surface, r28 · 207,364 80×92
  button · "Task" labelMedium onPrimaryContainer · icon add onPrimaryContainer · says "Add a task" · fill primaryContainer · 207,364 80×92
4 × box 56×56, r28 · fills white 50% ×4 · from 24,740 to 310,740
box · fill onSurface, r2 · 141,830 108×4
```

## Before the first day
Board `WidgetHome-New.dc.html`, state `fresh` of `WidgetHome`

```text
text · "10:40" labelLarge onSurface · 20,4 36×16
icon · icon signal_wifi_4_bar onSurface · 318,4 16×16
icon · icon signal_cellular_4_bar onSurface · 338,4 16×16
icon · icon battery_full onSurface · 358,4 16×16
box · fill surface, r28 · 16,48 358×196
  text · "Build your first day" titleMedium onSurface · 32,64 315×24
  text · "It takes about a minute. Then your day shows here." bodyMedium onSurfaceVariant · 32,92 315×20
  button · "Start" labelLarge white · fill primary, r24 · 32,180 79×48
4 × box 56×56, r28 · fills white 50% ×4 · from 24,740 to 310,740
box · fill onSurface, r2 · 141,830 108×4
```

## App icon shortcuts
Board `WidgetHome-Shortcuts.dc.html`, state `quick` of `WidgetHome`

```text
text · "10:40" labelLarge onSurface · 20,4 36×16
icon · icon signal_wifi_4_bar onSurface · 318,4 16×16
icon · icon signal_cellular_4_bar onSurface · 338,4 16×16
icon · icon battery_full onSurface · 358,4 16×16
box · fill surface, r28 · 24,484 232×240
  button · "Add a task" bodyLarge onSurface · icon add onPrimaryContainer · 24,492 232×56
  button · "Focus" bodyLarge onSurface · icon timer onPrimaryContainer · 24,548 232×56
  button · "Habits" bodyLarge onSurface · icon repeat onPrimaryContainer · 24,604 232×56
  button · "Calendar" bodyLarge onSurface · icon calendar_month onPrimaryContainer · 24,660 232×56
box · fill primaryContainer, r28 · 24,740 56×56
box · fill onSurface, r2 · 141,830 108×4
```

## Quick Settings tile
Board `WidgetHome-Tile.dc.html`, state `tile` of `WidgetHome`

```text
text · "10:40" labelLarge onSurface · 20,4 36×16
icon · icon signal_wifi_4_bar onSurface · 318,4 16×16
icon · icon signal_cellular_4_bar onSurface · 338,4 16×16
icon · icon battery_full onSurface · 358,4 16×16
box · fill surfaceContainerHighest · 0,24 390×212
  text · "Tue, Dec 29" labelLarge onSurface · 24,40 73×20
  box · fill primaryContainer, r32 · 16,76 175×64
    icon · icon wifi onPrimaryContainer · 36,96 24×24
    text · "Internet" labelLarge onPrimaryContainer · 72,98 49×20
  box · fill surface, r32 · 199,76 175×64
    icon · icon bluetooth onSurface · 219,96 24×24
    text · "Bluetooth" labelLarge onSurface · 255,98 61×20
  box · fill surface, r32 · 16,148 175×64
    icon · icon do_not_disturb_on onSurface · 36,168 24×24
    text · "Do Not Disturb" labelLarge onSurface · 72,170 92×20
  button · "New task" labelLarge onSurface | "Dayshift" bodySmall onSurfaceVariant · icon add_task onSurface · fill surface, r32 · 199,148 175×64
box · fill onSurface, r2 · 141,830 108×4
```
