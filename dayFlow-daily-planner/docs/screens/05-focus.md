# Screen reference 05: Focus

> Made by a script from the finished boards. Behavior, logic and rules: `../features/05-focus.md`. How to read these lines: `README.md` in this folder.

## Pick a task
Board `FocusTime.dc.html`

```text
button · icon arrow_back onSurface · says "Back to Today" · 4,32 48×48
text · "Focus" titleLarge onSurface · 56,43 59×25
button · icon tune onSurface · says "Focus options" · 330,32 48×48
heading · "What’s next?" headlineMedium onSurface · 24,96 342×36
button · "58 m of focus today. Your goal is 2 h." bodyLarge onSurfaceVariant · says "Focus goal, 58 m of 2 h" · 24,136 342×56
heading · "Today" titleMedium onSurface · 24,220 354×24
text · "11:00 AM" bodySmall onSurfaceVariant · 24,271 58×14
button · "Call the bank" labelLarge onPrimaryContainer | "15 m" bodySmall onPrimaryContainer · icon play_arrow(filled) primary · says "Start Call the bank" · fill primaryContainer, r12 · 92,256 274×56
text · "11:15 AM" bodySmall onSurfaceVariant · 24,331 58×14
button · "Write project report" labelLarge onPrimaryContainer | "1 h 30 m" bodySmall onPrimaryContainer · icon play_arrow(filled) primary · says "Start Write project report" · fill primaryContainer, r12 · 92,316 274×56
text · "3:00 PM" bodySmall onSurfaceVariant · 24,391 51×14
button · "Buy groceries" labelLarge onPrimaryContainer | "45 m" bodySmall onPrimaryContainer · icon play_arrow(filled) primary · says "Start Buy groceries" · fill primaryContainer, r12 · 92,376 274×56
text · "4:00 PM" bodySmall onSurfaceVariant · 24,451 51×14
button · "Gym" labelLarge onPrimaryContainer | "1 h" bodySmall onPrimaryContainer · icon play_arrow(filled) primary · says "Start Gym" · fill primaryContainer, r12 · 92,436 274×56
heading · "Just a timer" titleMedium onSurface · 24,520 354×24
button · "15 m" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 66×32 · 24,548 66×48
button · "25 m" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 66×32 · 98,548 66×48
button · "50 m" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 66×32 · 171,548 66×48
button · "No end" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 79×32 · 245,548 79×48
heading · "Done today" titleMedium onSurface · 24,624 280×24
button · "Insights" labelLarge primary · 304,612 74×48
text · "Reply to emails" bodyLarge onSurface · 24,668 108×19
text · "Planned 30 m" bodyMedium onSurfaceVariant · 24,692 86×16
text · "32 m" labelLarge onSurfaceVariant · 334,680 32×16
text · "Plan the week" bodyLarge onSurface · 24,724 99×19
text · "Planned 30 m" bodyMedium onSurfaceVariant · 24,748 86×16
text · "26 m" labelLarge onSurfaceVariant · 334,736 32×16
```

## Focus, started in Today
Board `FocusTime-FromToday.dc.html`, state `today` of `FocusTime`

```text
button · icon keyboard_arrow_down onSurface · says "Back to Today" · 4,32 48×48
button · icon tune onSurface · says "Focus options" · 330,32 48×48
text · "Call the bank" titleMedium onSurfaceVariant · 24,98 93×19
heading · "12 m left" displayMedium onSurface · 24,123 178×53
button · "+5 m" labelLarge onSecondaryContainer · says "5 minutes more" · fill secondaryContainer, r20, drawn 63×40 · 303,126 63×48
text · "Ends 11:15 AM, 1 h 45 m before Lunch" bodyLarge onSurfaceVariant · 24,180 273×24
box · border 1 outlineVariant, r12 · 92,228 274×428
  icon · icon check onSurfaceVariant · 109,241 20×20
  text · "3 m done" labelLarge onSurfaceVariant · 137,241 58×20
box · fill primaryContainer · 92,314 274×342
  text · "12 m left" labelLarge onPrimaryContainer · 109,327 56×20
text · "11:00 AM" bodySmall onSurfaceVariant · 24,229 58×14
text · "11:03 AM" bodySmall primary · 24,307 58×14
text · "11:15 AM" bodySmall onSurfaceVariant · 24,641 58×14
box · fill primary · 86,313 280×2
  box · fill primary, r5 · 86,309 10×10
text · "1:00 PM" bodySmall onSurfaceVariant · 24,675 51×14
box · fill surfaceContainerHighest, r12 · 92,660 274×56
  text · "Lunch" labelLarge onSurface · 108,672 38×16
  text · "1 h" bodySmall onSurface · 108,691 16×14
  icon · icon coffee onSurface · 330,678 20×20
button · "Pause" labelLarge primary · border 1 outline, r24 · 24,756 168×48
button · "Done" labelLarge white · fill primary, r24 · 200,756 166×48
```

## Task running
Board `FocusTime-Running.dc.html`, state `run` of `FocusTime`

```text
Like "Focus, started in Today", with these changes
+ text · "Write project report" titleMedium onSurfaceVariant · 24,98 139×19
+ heading · "52 m left" displayMedium onSurface · 24,123 178×53
+ text · "Ends 12:45 PM, 15 m before Lunch" bodyLarge onSurfaceVariant · 24,180 247×24
+   text · "38 m done" labelLarge onSurfaceVariant · 137,241 66×20
+   text · "52 m left" labelLarge onPrimaryContainer · 109,422 56×20
+ text · "11:53 AM" bodySmall primary · 24,402 58×14
+ text · "12:45 PM" bodySmall onSurfaceVariant · 24,641 58×14
- text · "Call the bank"
- heading · "12 m left"
- text · "Ends 11:15 AM, 1 h 45 m before Lunch"
- text · "3 m done"
- text · "12 m left"
- text · "11:00 AM"
- text · "11:03 AM"
```

## Paused
Board `FocusTime-Paused.dc.html`, state `paused` of `FocusTime`

```text
Like "Task running", with these changes
+ text · "Ends 12:52 PM if you go on now." bodyLarge onSurfaceVariant · 24,180 231×24
+   icon · icon pause onPrimaryContainer · 109,422 20×20
+   text · "Paused, 52 m left" labelLarge onPrimaryContainer · 137,422 109×20
+ text · "12:00 PM" bodySmall onSurfaceVariant · 24,402 58×14
+ text · "12:52 PM" bodySmall onSurfaceVariant · 24,641 58×14
+ box · fill outline · 86,408 280×2
+   box · fill outline, r5 · 86,404 10×10
+ button · "Stop" labelLarge primary · border 1 outline, r24 · 24,756 168×48
+ button · "Go on" labelLarge white · fill primary, r24 · 200,756 166×48
- text · "Ends 12:45 PM, 15 m before Lunch"
- text · "52 m left"
- text · "11:53 AM"
- text · "12:45 PM"
- box
- box
- button · "Pause"
- button · "Done"
```

## Time went over
Board `FocusTime-Over.dc.html`, state `over` of `FocusTime`

```text
Like "Task running", with these changes
+ heading · "3 m over" displayMedium onSurface · 24,123 173×53
+ text · "Planned 1 h 30 m. Lunch is in 12 m." bodyLarge onSurfaceVariant · 24,180 252×24
+   text · "1 h 30 m planned" labelLarge onSurfaceVariant · 137,241 108×20
+ box · fill tertiaryContainer, r12 · 92,616 274×40
+   icon · icon more_time onTertiaryContainer · 109,626 20×20
+   text · "3 m over" labelLarge onTertiaryContainer · 137,626 54×20
+ text · "12:48 PM" bodySmall primary · 24,649 58×14
- heading · "52 m left"
- text · "Ends 12:45 PM, 15 m before Lunch"
- text · "38 m done"
- box
- text · "52 m left"
- text · "11:53 AM"
- text · "12:45 PM"
```

## Done
Board `FocusTime-Done.dc.html`, state `done` of `FocusTime`

```text
text · "Focus" titleLarge onSurface · 24,43 59×25
heading · "Done in 1 h 22 m" headlineMedium onSurface · 24,97 209×33
text · "8 m less than planned. Lunch is in 23 m." bodyLarge onSurfaceVariant · 24,138 284×19
box · border 1 outlineVariant, r16 · 24,184 342×124
  box · fill tertiaryContainer, r12 · 40,202 40×40
    icon · icon schedule onTertiaryContainer · 48,210 24×24
  text · "Reports usually take you" titleMedium onSurface | "1 h 20 m" titleMedium onSurface · 96,200 254×24
  text · "From your last 3 times." bodyMedium onSurfaceVariant · 96,224 254×20
  button · "Keep" labelLarge primary | "1 h 30 m" labelLarge primary · 127,252 113×48
  button · "Plan" labelLarge primary | "1 h 20 m" labelLarge primary · 240,252 110×48
heading · "Fits before Lunch" titleMedium onSurface · 24,338 124×19
text · "12:37 PM" bodySmall onSurfaceVariant · 24,387 58×14
button · "Call the bank" labelLarge onPrimaryContainer | "15 m" bodySmall onPrimaryContainer · icon play_arrow(filled) primary · says "Start Call the bank" · fill primaryContainer, r12 · 92,372 274×56
heading · "Next" titleMedium onSurface · 24,456 354×24
text · "1:00 PM" bodySmall onSurfaceVariant · 24,511 51×14
box · fill surfaceContainerHighest, r12 · 92,496 274×56
  text · "Lunch" labelLarge onSurface · 108,508 38×16
  text · "1 h" bodySmall onSurface · 108,527 16×14
  icon · icon coffee onSurface · 330,514 20×20
text · "2:00 PM" bodySmall onSurfaceVariant · 24,571 51×14
box · fill tertiaryContainer, r12 · 92,556 274×56
  text · "Doctor visit" labelLarge onTertiaryContainer · 108,568 71×16
  text · "1 h" bodySmall onTertiaryContainer · 108,587 16×14
  icon · icon event onTertiaryContainer · 330,574 20×20
button · "Undo" labelLarge primary · border 1 outline, r24 · 24,756 168×48
button · "Back to Today" labelLarge white · fill primary, r24 · 200,756 166×48
```

## With breaks
Board `FocusTime-Breaks.dc.html`, state `breaks` of `FocusTime`

```text
Like "Task running", with these changes
+ heading · "57 m left" displayMedium onSurface · 24,123 178×53
+ text · "Ends 1:00 PM, right before Lunch" bodyLarge onSurfaceVariant · 24,180 234×24
+   text · "25 m" labelLarge onSurfaceVariant · 137,241 32×20
+   text · "5 m break" labelLarge onSurfaceVariant · 137,322 62×20
+   text · "17 m" labelLarge onPrimaryContainer · 109,394 32×20
+   text · "5 m break" labelLarge onSurface · 137,448 62×20
+   text · "25 m" labelLarge onPrimaryContainer · 109,493 32×20
+   text · "5 m break" labelLarge onSurface · 137,575 62×20
+   text · "15 m" labelLarge onPrimaryContainer · 109,620 32×20
- heading · "52 m left"
- text · "Ends 12:45 PM, 15 m before Lunch"
- text · "38 m done"
- text · "52 m left"
- text · "12:45 PM"
```

## Break
Board `FocusTime-Rest.dc.html`, state `rest` of `FocusTime`

```text
Like "With breaks", with these changes
+ heading · "3 m break" displayMedium onSurface · 24,123 198×53
+   text · "3 m left" labelLarge onSurface · 137,461 48×20
+ text · "12:12 PM" bodySmall primary · 24,442 58×14
+ button · "5 m more" labelLarge primary · border 1 outline, r24 · 24,756 168×48
+ button · "Go on now" labelLarge white · fill primary, r24 · 200,756 166×48
- heading · "57 m left"
- button · "+5 m" · says "5 minutes more"
- text · "17 m"
- text · "11:53 AM"
- button · "Pause"
- button · "Done"
```

## Break is over
Board `FocusTime-Ready.dc.html`, state `ready` of `FocusTime`

```text
Like "Break", with these changes
+ heading · "Break is over" displayMedium onSurface · 24,123 256×53
+ text · "Go on now and it ends 1:01 PM." bodyLarge onSurfaceVariant · 24,180 225×24
+   text · "Break is over" labelLarge onSurfaceVariant · 137,446 81×20
+ text · "12:16 PM" bodySmall primary · 24,485 58×14
+ button · "Go on" labelLarge white · fill primary, r24 · 200,756 166×48
- heading · "3 m break"
- text · "Ends 1:00 PM, right before Lunch"
- text · "3 m left"
- text · "12:12 PM"
- button · "Go on now"
```

## Stop early
Board `FocusTime-Stop.dc.html`, state `stop` of `FocusTime` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,396 390×448
  heading · "52 m are left" headlineSmall onSurface · 24,434 134×28
  text · "38 m saved. Where does the rest go?" bodyMedium onSurfaceVariant · 24,470 229×16
  radio [on] · "Today, 5:00 PM" bodyLarge onSurface · icon radio_button_checked primary · 0,500 390×56
  radio · "Tomorrow, 11:30 AM" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant · 0,556 390×56
  radio · "Waiting" bodyLarge onSurface | "Pick a time later" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,612 390×60
  radio · "Nothing is left" bodyLarge onSurface | "Mark it done" bodyMedium onSurfaceVariant · icon radio_button_unchecked onSurfaceVariant · 0,672 390×60
  button · "Keep going" labelLarge primary · border 1 outline, r24 · 24,748 168×48
  button · "Stop here" labelLarge white · fill primary, r24 · 200,748 166×48
  box · fill onSurface, r2 · 141,830 108×4
```

## Took longer
Board `FocusTime-Longer.dc.html`, state `long` of `FocusTime`

```text
text · "Focus" titleLarge onSurface · 24,43 59×25
heading · "Done in 58 m" headlineMedium onSurface · 24,97 164×33
text · "13 m more than planned. Gym is in 2 m." bodyLarge onSurfaceVariant · 24,138 282×19
heading · "Next" titleMedium onSurface · 24,212 354×24
text · "4:00 PM" bodySmall onSurfaceVariant · 24,267 51×14
box · fill primaryContainer, r12 · 92,252 274×56
  text · "Gym" labelLarge onPrimaryContainer · 108,264 29×16
  text · "1 h" bodySmall onPrimaryContainer · 108,283 16×14
  icon · icon schedule onPrimaryContainer · 330,270 20×20
button · "Undo" labelLarge primary · border 1 outline, r24 · 24,756 168×48
button · "Back to Today" labelLarge white · fill primary, r24 · 200,756 166×48
```

## Runs into Lunch
Board `FocusTime-Late.dc.html`, state `late` of `FocusTime`

```text
button · icon keyboard_arrow_down onSurface · says "Back to Today" · 4,32 48×48
button · icon tune onSurface · says "Focus options" · 330,32 48×48
text · "Buy groceries" titleMedium onSurfaceVariant · 24,98 98×19
heading · "33 m left" displayMedium onSurface · 24,123 178×53
button · "+5 m" labelLarge onSecondaryContainer · says "5 minutes more" · fill secondaryContainer, r20, drawn 63×40 · 303,126 63×48
text · "Ends 1:15 PM" bodyLarge onSurfaceVariant · 24,180 98×24
box · fill tertiaryContainer, r12 · 130,180 110×24
  text · "15 m into Lunch" labelMedium onTertiaryContainer · 142,184 86×16
box · border 1 outlineVariant, r12 · 92,228 274×488
  icon · icon check onSurfaceVariant · 109,241 20×20
  text · "12 m done" labelLarge onSurfaceVariant · 137,241 66×20
box · fill primaryContainer · 92,358 274×195
  text · "33 m left" labelLarge onPrimaryContainer · 109,371 56×20
box · fill surfaceContainerHighest · 92,553 274×163
  icon · icon coffee onSurface · 109,625 20×20
  text · "Lunch, 1 h" labelLarge onSurface · 137,625 64×20
text · "1:00 PM" bodySmall onSurfaceVariant · 24,546 51×14
text · "12:30 PM" bodySmall onSurfaceVariant · 24,229 58×14
text · "12:42 PM" bodySmall primary · 24,351 58×14
text · "1:15 PM" bodySmall onSurfaceVariant · 24,701 51×14
box · fill primary · 86,357 280×2
  box · fill primary, r5 · 86,353 10×10
button · "Pause" labelLarge primary · border 1 outline, r24 · 24,756 168×48
button · "Done" labelLarge white · fill primary, r24 · 200,756 166×48
```

## Just a timer, no end
Board `FocusTime-NoEnd.dc.html`, state `open` of `FocusTime`

```text
Like "Task running", with these changes
+ text · "Focus" titleMedium onSurfaceVariant · 24,98 43×19
+ heading · "13 m" displayMedium onSurface · 24,123 101×53
+ text · "No end set. Lunch is at 1:00 PM." bodyLarge onSurfaceVariant · 24,180 229×24
+   text · "13 m done" labelLarge onSurfaceVariant · 137,241 66×20
+   text · "1 h 7 m until Lunch" labelLarge onPrimaryContainer · 109,311 119×20
+ text · "11:40 AM" bodySmall onSurfaceVariant · 24,229 58×14
- text · "Write project report"
- heading · "52 m left"
- button · "+5 m" · says "5 minutes more"
- text · "Ends 12:45 PM, 15 m before Lunch"
- text · "38 m done"
- text · "52 m left"
- text · "11:15 AM"
- text · "12:45 PM"
```

## Options
Board `FocusTime-Options.dc.html`, state `opt` of `FocusTime` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,296 390×548
  heading · "Focus options" headlineSmall onSurface · 24,334 151×28
  text · "Take a break" labelLarge onSurfaceVariant · 0,376 390×28
  button · "None" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 67×32 · 24,404 67×48
  button [on] · "Every 25 m" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 121×32 · 99,404 121×48
  button · "Every 50 m" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 103×32 · 228,404 103×48
  text · "Break length" labelLarge onSurfaceVariant · 0,452 390×28
  button [on] · "5 m" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 76×32 · 24,480 76×48
  button · "10 m" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 66×32 · 108,480 66×48
  button · "15 m" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 66×32 · 181,480 66×48
  text · "Ends 1:00 PM, right before Lunch." bodyMedium onSurfaceVariant · 24,534 209×16
  switch · "Quiet phone" bodyLarge onSurface | "Turns on Do Not Disturb" bodyMedium onSurfaceVariant · icon do_not_disturb_on onSurfaceVariant · 0,560 390×60
  switch [on] · "Sound at the end" bodyLarge onSurface · icon notifications_active onSurfaceVariant · 0,620 390×56
  switch · "Keep the screen on" bodyLarge onSurface · icon light_mode onSurfaceVariant · 0,676 390×56
  button · "Done" labelLarge white · fill primary, r24 · 24,748 342×48
  box · fill onSurface, r2 · 141,830 108×4
```

## Quiet phone
Board `FocusTime-Quiet.dc.html`, state `dnd` of `FocusTime` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,588 390×256
  heading · "Allow Do Not Disturb" headlineSmall onSurface · 24,626 222×28
  text · "Android asks for this once. The people and alarms you allow there still come through. It turns off when you stop." bodyMedium onSurfaceVariant · 24,662 337×56
  button · "Not now" labelLarge primary · border 1 outline, r24 · 24,748 168×48
  button · "Open settings" labelLarge white · fill primary, r24 · 200,748 166×48
  box · fill onSurface, r2 · 141,830 108×4
```

## Focus goal
Board `FocusTime-Goal.dc.html`, state `goal` of `FocusTime` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,564 390×280
  heading · "Focus goal" headlineSmall onSurface · 24,602 117×28
  text · "Only for you. Nothing happens if you miss it." bodyMedium onSurfaceVariant · 24,638 274×16
  text · "Every day" bodyLarge onSurface · 24,688 170×24
  button · icon remove onSurface · says "Every day earlier or less" · 194,676 48×48
  text · "2 h" labelLarge onSurface · 276,692 19×16
  button · icon add onSurface · says "Every day later or more" · 330,676 48×48
  button · "Done" labelLarge white · fill primary, r24 · 24,748 342×48
  box · fill onSurface, r2 · 141,830 108×4
```

## Notification
Board `FocusNote.dc.html`

```text
text · "11:53" labelLarge onSurface · 20,4 36×16
box · fill primary, r10 · 64,2 58×20
  icon · icon timer white · 72,5 14×14
  text · "52m" labelMedium white · 90,4 24×16
icon · icon signal_wifi_4_bar onSurface · 310,4 16×16
icon · icon signal_cellular_4_bar onSurface · 334,4 16×16
icon · icon battery_full onSurface · 358,4 16×16
text · "11:53" displayMedium onSurface · 24,63 112×53
text · "Tue, Dec 29" bodyLarge onSurfaceVariant · 24,116 342×24
box · fill surface, r28 · 12,164 366×164
  box · fill primary, r12 · 28,180 24×24
    icon · icon timer white · 32,184 16×16
  text · "Focus" bodySmall onSurfaceVariant · 60,185 32×14
  text · "52 m left" titleMedium onSurface · 28,214 64×19
  text · "Write project report, ends 12:45 PM" bodyMedium onSurfaceVariant · 28,238 219×16
  box · fill primaryContainer, r2 · 28,268 334×4
    box · fill primary, r2 · 28,268 141×4
  button · "Pause" labelLarge primary · 16,276 63×48
  button · "+5 m" labelLarge primary · 79,276 55×48
  button · "Done" labelLarge primary · 134,276 56×48
```

## Time is up
Board `FocusNote-Up.dc.html`, state `up` of `FocusNote`

```text
text · "12:45" labelLarge onSurface · 20,4 36×16
icon · icon signal_wifi_4_bar onSurface · 310,4 16×16
icon · icon signal_cellular_4_bar onSurface · 334,4 16×16
icon · icon battery_full onSurface · 358,4 16×16
text · "12:45" displayMedium onSurface · 24,63 112×53
text · "Tue, Dec 29" bodyLarge onSurfaceVariant · 24,116 342×24
box · fill surface, r28 · 12,164 366×148
  box · fill primary, r12 · 28,180 24×24
    icon · icon timer white · 32,184 16×16
  text · "Focus · now" bodySmall onSurfaceVariant · 60,185 64×14
  text · "Time is up" titleMedium onSurface · 28,214 74×19
  text · "Write project report. Lunch is in 15 m." bodyMedium onSurfaceVariant · 28,238 232×16
  button · "Done" labelLarge primary · 16,260 56×48
  button · "+5 m" labelLarge primary · 72,260 55×48
```

## Break is over, alert
Board `FocusNote-Rest.dc.html`, state `rest` of `FocusNote`

```text
text · "12:15" labelLarge onSurface · 20,4 36×16
icon · icon signal_wifi_4_bar onSurface · 310,4 16×16
icon · icon signal_cellular_4_bar onSurface · 334,4 16×16
icon · icon battery_full onSurface · 358,4 16×16
text · "12:15" displayMedium onSurface · 24,63 112×53
text · "Tue, Dec 29" bodyLarge onSurfaceVariant · 24,116 342×24
box · fill surface, r28 · 12,164 366×148
  box · fill primary, r12 · 28,180 24×24
    icon · icon timer white · 32,184 16×16
  text · "Focus · now" bodySmall onSurfaceVariant · 60,185 64×14
  text · "Break is over" titleMedium onSurface · 28,214 92×19
  text · "Write project report, 40 m left" bodyMedium onSurfaceVariant · 28,238 182×16
  button · "Go on" labelLarge primary · 16,260 61×48
  button · "5 m more" labelLarge primary · 77,260 84×48
```
