# Screen reference 15: Reminders

> Made by a script from the finished boards. Behavior, logic and rules: `../features/15-reminders-and-permissions.md`. How to read these lines: `README.md` in this folder.

## On time
Board `ReminderHome.dc.html`

```text
button · icon arrow_back onSurface · says "Back" · 4,32 48×48
text · "Reminders" titleLarge onSurface · 56,42 322×28
heading · "Reminders are on time" headlineMedium onSurface · 24,97 280×33
text · "Next is Call the bank at 10:50 AM." bodyLarge onSurfaceVariant · 24,138 239×19
button · "Try one now" labelLarge onSecondaryContainer · icon notifications_active onSecondaryContainer · fill secondaryContainer, r20, drawn 144×40 · 24,176 144×48
heading · "Coming up today" titleMedium onSurface · 24,252 266×24
button · "Show all 8" labelLarge primary · 290,240 88×48
text · "10:50 AM" bodySmall onSurfaceVariant · 24,303 58×14
button · "Call the bank" labelLarge onPrimaryContainer | "In 10 m, starts 11:00 AM" bodySmall onPrimaryContainer · icon notifications onPrimaryContainer · says "Call the bank, In 10 m, starts 11:00 AM" · fill primaryContainer, r12 · 92,288 274×56
text · "11:05 AM" bodySmall onSurfaceVariant · 24,363 58×14
button · "Write project report" labelLarge onSurface | "10 m before 11:15 AM" bodySmall onSurface · icon notifications onSurface · says "Write project report, 10 m before 11:15 AM" · border 1 outlineVariant, r12 · 92,348 274×56
text · "1:00 PM" bodySmall onSurfaceVariant · 24,423 51×14
button · "Doctor visit" labelLarge onSurface | "1 h before 2:00 PM" bodySmall onSurface · icon notifications onSurface · says "Doctor visit, 1 h before 2:00 PM" · border 1 outlineVariant, r12 · 92,408 274×56
text · "2:00 PM" bodySmall onSurfaceVariant · 24,483 51×14
button · "Walk" labelLarge onSurface | "Habit, after Lunch" bodySmall onSurface · icon notifications onSurface · says "Walk, Habit, after Lunch" · border 1 outlineVariant, r12 · 92,468 274×56
heading · "For every reminder" titleMedium onSurface · 24,552 354×24
button · "When" bodyLarge onSurface | "10 m before" bodyMedium onSurfaceVariant · icon schedule onSurfaceVariant · 0,588 390×64
button · "Snooze" bodyLarge onSurface | "10 m" bodyMedium onSurfaceVariant · icon snooze onSurfaceVariant · 0,652 390×64
button · "Quiet hours" bodyLarge onSurface | "10:00 PM to 7:00 AM" bodyMedium onSurfaceVariant · icon bedtime onSurfaceVariant · 0,716 390×64
button · "Sound and vibration" bodyLarge onSurface | "In Android settings" bodyMedium onSurfaceVariant · icon volume_up onSurfaceVariant, open_in_new onSurfaceVariant · 0,780 390×64
```

## Exact time is off
Board `ReminderHome-Late.dc.html`, state `late` of `ReminderHome`

```text
Like "On time", with these changes
+ heading · "Reminders can be late" headlineMedium onSurface · 24,97 276×33
+ text · "Next is Call the bank at about 10:50 AM." bodyLarge onSurfaceVariant · 24,138 284×19
+ box · border 1 outlineVariant, r16 · 24,184 342×144
+   box · fill tertiaryContainer, r12 · 40,212 40×40
+     icon · icon alarm onTertiaryContainer · 48,220 24×24
+   text · "Exact time is off" titleMedium onSurface · 96,202 116×19
+   text · "Android can hold them back for 10 m or more." bodyMedium onSurfaceVariant · 96,226 246×36
+   button · "Allow exact time" labelLarge primary · 222,272 128×48
+ button · "Call the bank" labelLarge onPrimaryContainer | "In about 10 m, starts 11:00 AM" bodySmall onPrimaryContainer · icon notifications onPrimaryContainer · says "Call the bank, In about 10 m, starts 11:00 AM" · fill primaryContainer, r12 · 92,392 274×56
- heading · "Reminders are on time"
- text · "Next is Call the bank at 10:50 AM."
- button · "Try one now" · icon notifications_active
- button · "Call the bank" | "In 10 m, starts 11:00 AM" · icon notifications · says "Call the bank, In 10 m, starts 11:00 AM"
```

## Notifications are off
Board `ReminderHome-Off.dc.html`, state `off` of `ReminderHome`

```text
button · icon arrow_back onSurface · says "Back" · 4,32 48×48
text · "Reminders" titleLarge onSurface · 56,42 322×28
heading · "Reminders are off" headlineMedium onSurface · 24,97 222×33
text · "8 reminders set, but nothing can ring." bodyLarge onSurfaceVariant · 24,138 264×19
box · border 1 outlineVariant, r16 · 24,184 342×144
  box · fill tertiaryContainer, r12 · 40,212 40×40
    icon · icon notifications_off onTertiaryContainer · 48,220 24×24
  text · "Notifications are off" titleMedium onSurface · 96,202 143×19
  text · "Your tasks are safe. Turn them on in Android." bodyMedium onSurfaceVariant · 96,226 223×36
  button · "Turn on" labelLarge primary · 278,272 72×48
heading · "Coming up today" titleMedium onSurface · 24,356 266×24
button · "Show all 8" labelLarge primary · 290,344 88×48
text · "10:50 AM" bodySmall onSurfaceVariant · 24,407 58×14
button · "Call the bank" labelLarge onSurfaceVariant | "Can’t ring" bodySmall onSurfaceVariant · icon notifications_off onSurfaceVariant · says "Call the bank, Can’t ring" · border 1 outlineVariant, r12 · 92,392 274×56
text · "11:05 AM" bodySmall onSurfaceVariant · 24,467 58×14
button · "Write project report" labelLarge onSurfaceVariant | "Can’t ring" bodySmall onSurfaceVariant · icon notifications_off onSurfaceVariant · says "Write project report, Can’t ring" · border 1 outlineVariant, r12 · 92,452 274×56
text · "1:00 PM" bodySmall onSurfaceVariant · 24,527 51×14
button · "Doctor visit" labelLarge onSurfaceVariant | "Can’t ring" bodySmall onSurfaceVariant · icon notifications_off onSurfaceVariant · says "Doctor visit, Can’t ring" · border 1 outlineVariant, r12 · 92,512 274×56
text · "2:00 PM" bodySmall onSurfaceVariant · 24,587 51×14
button · "Walk" labelLarge onSurfaceVariant | "Can’t ring" bodySmall onSurfaceVariant · icon notifications_off onSurfaceVariant · says "Walk, Can’t ring" · border 1 outlineVariant, r12 · 92,572 274×56
heading · "For every reminder" titleMedium onSurface · 24,656 354×24
button · "When" bodyLarge onSurface | "10 m before" bodyMedium onSurfaceVariant · icon schedule onSurfaceVariant · 0,692 390×64
button · "Snooze" bodyLarge onSurface | "10 m" bodyMedium onSurfaceVariant · icon snooze onSurfaceVariant · 0,756 390×64
button · "Quiet hours" bodyLarge onSurface | "10:00 PM to 7:00 AM" bodyMedium onSurfaceVariant · icon bedtime onSurfaceVariant · 0,820 390×64
button · "Sound and vibration" bodyLarge onSurface | "In Android settings" bodyMedium onSurfaceVariant · icon volume_up onSurfaceVariant, open_in_new onSurfaceVariant · 0,884 390×64
```

## Battery limit is on
Board `ReminderHome-Limit.dc.html`, state `limit` of `ReminderHome`

```text
Like "Exact time is off", with these changes
+     icon · icon battery_saver onTertiaryContainer · 48,220 24×24
+   text · "Battery limit is on" titleMedium onSurface · 96,202 125×19
+   text · "This phone can stop them to save battery." bodyMedium onSurfaceVariant · 96,226 210×36
+   button · "Fix it" labelLarge primary · 296,272 54×48
- icon · icon alarm
- text · "Exact time is off"
- text · "Android can hold them back for 10 m or more."
- button · "Allow exact time"
```

## Try one
Board `ReminderHome-Sent.dc.html`, state `sent` of `ReminderHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,628 390×216
  heading · "Did it ring?" headlineSmall onSurface · 24,666 113×28
  text · "It should be at the top of your screen." bodyMedium onSurfaceVariant · 24,702 231×16
  button · "No" labelLarge primary · border 1 outline, r24 · 24,748 168×48
  button · "Yes" labelLarge white · fill primary, r24 · 200,748 166×48
  box · fill onSurface, r2 · 141,830 108×4
```

## It did not ring
Board `ReminderHome-Why.dc.html`, state `why` of `ReminderHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,396 390×448
  heading · "Here is why" headlineSmall onSurface · 24,434 123×28
  text · "We checked 4 things on this phone." bodyMedium onSurfaceVariant · 24,470 220×16
  box · fill primaryContainer, r12 · 24,508 40×40
    icon · icon notifications onPrimaryContainer · 34,518 20×20
  text · "Notifications" bodyLarge onSurface · 80,518 91×19
  text · "On" bodyMedium onSurfaceVariant · 349,520 17×16
  box · fill primaryContainer, r12 · 24,564 40×40
    icon · icon alarm onPrimaryContainer · 34,574 20×20
  text · "Exact time" bodyLarge onSurface · 80,574 75×19
  text · "On" bodyMedium onSurfaceVariant · 349,576 17×16
  box · fill tertiaryContainer, r12 · 24,620 40×40
    icon · icon do_not_disturb_on onTertiaryContainer · 34,630 20×20
  text · "Do Not Disturb" bodyLarge onSurface · 80,630 104×19
  text · "On, it mutes them" bodyMedium onSurfaceVariant · 256,632 110×16
  box · fill primaryContainer, r12 · 24,676 40×40
    icon · icon battery_saver onPrimaryContainer · 34,686 20×20
  text · "Battery" bodyLarge onSurface · 80,686 51×19
  text · "No limit" bodyMedium onSurfaceVariant · 317,688 49×16
  button · "Not now" labelLarge primary · border 1 outline, r24 · 24,748 168×48
  button · "Fix it" labelLarge white · fill primary, r24 · 200,748 166×48
  box · fill onSurface, r2 · 141,830 108×4
```

## Fix the battery limit
Board `ReminderHome-Battery.dc.html`, state `battery` of `ReminderHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,500 390×344
  heading · "Let it run in the background" headlineSmall onSurface · 24,538 291×28
  text · "This phone stops apps to save battery." bodyMedium onSurfaceVariant · 24,574 239×16
  box · fill secondaryContainer, r12 · 24,612 24×24
    text · "1" labelMedium onSecondaryContainer · 33,616 7×16
  text · "Open the battery settings of this app." bodyLarge onSurface · 64,614 262×19
  box · fill secondaryContainer, r12 · 24,652 24×24
    text · "2" labelMedium onSecondaryContainer · 33,656 7×16
  text · "Pick Unrestricted." bodyLarge onSurface · 64,654 126×19
  box · fill secondaryContainer, r12 · 24,692 24×24
    text · "3" labelMedium onSecondaryContainer · 33,696 7×16
  text · "Come back and try again." bodyLarge onSurface · 64,694 180×19
  button · "Not now" labelLarge primary · border 1 outline, r24 · 24,748 168×48
  button · "Open settings" labelLarge white · fill primary, r24 · 200,748 166×48
  box · fill onSurface, r2 · 141,830 108×4
```

## Change one reminder
Board `ReminderHome-One.dc.html`, state `one` of `ReminderHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,356 390×488
  heading · "Doctor visit" headlineSmall onSurface · 24,394 121×28
  text · "Starts at 2:00 PM" bodyMedium onSurfaceVariant · 24,430 108×16
  radio · "Off" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant · 0,460 390×56
  radio · "At the start" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant · 0,516 390×56
  radio · "5 m before" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant · 0,572 390×56
  radio · "10 m before" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant · 0,628 390×56
  radio · "30 m before" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant · 0,684 390×56
  radio [on] · "1 h before" bodyLarge onSurface · icon radio_button_checked primary · 0,740 390×56
  box · fill onSurface, r2 · 141,830 108×4
```

## When to remind you
Board `ReminderHome-Before.dc.html`, state `before` of `ReminderHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,412 390×432
  heading · "When to remind you" headlineSmall onSurface · 24,450 212×28
  text · "For new and old tasks. You can change it for one task." bodyMedium onSurfaceVariant · 24,486 335×16
  radio · "At the start" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant · 0,516 390×56
  radio · "5 m before" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant · 0,572 390×56
  radio [on] · "10 m before" bodyLarge onSurface · icon radio_button_checked primary · 0,628 390×56
  radio · "30 m before" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant · 0,684 390×56
  radio · "1 h before" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant · 0,740 390×56
  box · fill onSurface, r2 · 141,830 108×4
```

## Quiet hours
Board `ReminderHome-Quiet.dc.html`, state `quiet` of `ReminderHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,444 390×400
  heading · "Quiet hours" headlineSmall onSurface · 24,482 123×28
  text · "Reminders still come, but without a sound." bodyMedium onSurfaceVariant · 24,518 264×16
  switch [on] · "Quiet hours" bodyLarge onSurface · icon bedtime onSurfaceVariant · 0,548 390×56
  text · "From" bodyLarge onSurface · 24,624 170×24
  button · icon remove onSurface · says "From earlier or less" · 194,612 48×48
  text · "10:00 PM" labelLarge onSurface · 256,628 60×16
  button · icon add onSurface · says "From later or more" · 330,612 48×48
  text · "Until" bodyLarge onSurface · 24,688 170×24
  button · icon remove onSurface · says "Until earlier or less" · 194,676 48×48
  text · "7:00 AM" labelLarge onSurface · 260,692 53×16
  button · icon add onSurface · says "Until later or more" · 330,676 48×48
  button · "Done" labelLarge white · fill primary, r24 · 24,748 342×48
  box · fill onSurface, r2 · 141,830 108×4
```

## None today
Board `ReminderHome-Empty.dc.html`, state `empty` of `ReminderHome`

```text
button · icon arrow_back onSurface · says "Back" · 4,32 48×48
text · "Reminders" titleLarge onSurface · 56,42 322×28
heading · "Reminders are on time" headlineMedium onSurface · 24,97 280×33
text · "None are set for today." bodyLarge onSurfaceVariant · 24,138 161×19
button · "Try one now" labelLarge onSecondaryContainer · icon notifications_active onSecondaryContainer · fill secondaryContainer, r20, drawn 144×40 · 24,176 144×48
heading · "For every reminder" titleMedium onSurface · 24,252 354×24
button · "When" bodyLarge onSurface | "10 m before" bodyMedium onSurfaceVariant · icon schedule onSurfaceVariant · 0,288 390×64
button · "Snooze" bodyLarge onSurface | "10 m" bodyMedium onSurfaceVariant · icon snooze onSurfaceVariant · 0,352 390×64
button · "Quiet hours" bodyLarge onSurface | "10:00 PM to 7:00 AM" bodyMedium onSurfaceVariant · icon bedtime onSurfaceVariant · 0,416 390×64
button · "Sound and vibration" bodyLarge onSurface | "In Android settings" bodyMedium onSurfaceVariant · icon volume_up onSurfaceVariant, open_in_new onSurfaceVariant · 0,480 390×64
```

## First reminder: Android asks
Board `ReminderAsk.dc.html`, state `edit` of `TaskEdit` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerHigh, r28 · 39,284 312×276
  icon · icon notifications primary · 183,308 24×24
  text · "Allow" bodyLarge onSurface | "Dayshift" titleMedium onSurface | "to send you notifications?" bodyLarge onSurface · 63,348 264×48
  button · "Allow" labelLarge onPrimaryContainer · fill primaryContainer, r20 · 63,420 264×56
  button · "Don’t allow" labelLarge onPrimaryContainer · fill primaryContainer, r4 · 63,480 264×56
```

## Exact time, Android 14 and up
Board `ReminderAsk-Exact.dc.html`, state `exact` of `ReminderAsk` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,540 390×304
  heading · "On the minute?" headlineSmall onSurface · 24,578 161×28
  text · "To save battery, Android can hold a reminder back for 10 m or more. You can allow exact time for this app." bodyMedium onSurfaceVariant · 24,614 330×36
  box · fill primaryContainer, r12 · 24,664 342×60
    text · "Write project report" labelLarge onPrimaryContainer · 40,676 278×20
    text · "Rings at about 11:05 AM" bodySmall onPrimaryContainer · 40,697 131×14
    icon · icon alarm onPrimaryContainer · 330,684 20×20
  button · "Late is fine" labelLarge primary · border 1 outline, r24 · 24,748 168×48
  button · "Open settings" labelLarge white · fill primary, r24 · 200,748 166×48
```

## The page in Android settings
Board `ReminderAsk-Page.dc.html`, state `page` of `ReminderAsk`

```text
button · icon close onSurface · says "Close" · 4,32 48×48
text · "Edit task" titleLarge onSurface · 56,43 84×25
button · icon delete onSurfaceVariant · says "Delete" · 338,32 48×48
text field · "Write project report" headlineMedium onSurface · value "Write project report" · hint "What do you need to do?" · says "Task name" · 24,88 342×36
box · border 1 outline, r20 · 24,140 342×40
  radio [on] · "Find a time" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer · 25,141 113×38
  radio · "Set time" labelLarge onSurface · 138,141 114×38
  radio · "Wait" labelLarge onSurface · 251,141 114×38
box · border 1 outlineVariant, r16 · 24,196 342×246
  heading · "Today" titleMedium onSurface · 41,215 43×19
  text · "1 h 50 m free after" bodyMedium onSurfaceVariant · 234,217 115×16
  text · "11:00 AM" bodySmall onSurfaceVariant · 41,263 58×14
  box · fill primaryContainer, r12 · 109,249 240×56
    text · "Call the bank" labelLarge onPrimaryContainer · 125,261 81×16
    text · "15 m" bodySmall onPrimaryContainer · 125,280 27×14
  text · "11:15 AM" bodySmall primary · 41,323 58×14
  box · fill primary, r12 · 109,309 240×56
    text · "Write project report" labelLarge white · 125,321 121×16
    text · "1 h 30 m" bodySmall white · 125,340 46×14
  text · "1:00 PM" bodySmall onSurfaceVariant · 41,383 51×14
  box · fill surfaceContainerHighest, r12 · 109,369 240×56
    text · "Lunch" labelLarge onSurface · 125,381 38×16
    text · "1 h" bodySmall onSurface · 125,400 16×14
text · "Length" labelLarge onSurfaceVariant · 24,464 43×16
button · "15 m" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 66×32 · 24,482 66×48
button · "30 m" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 66×32 · 98,482 66×48
button · "1 h" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 53×32 · 171,482 53×48
button [on] · "1 h 30 m" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 106×32 · 232,482 106×48
button · "Due date" bodyLarge onSurface | "Today" bodyMedium primary · icon flag onSurfaceVariant · 0,538 390×56
button · "Repeat" bodyLarge onSurface | "Never" bodyMedium onSurfaceVariant · icon repeat onSurfaceVariant · 0,594 390×56
button · "Reminder" bodyLarge onSurface | "10 m before" bodyMedium primary · icon notifications onSurfaceVariant · 0,650 390×56
button · "More details" labelLarge primary · icon expand_more primary · 12,706 130×48
button · "Save" labelLarge white · fill primary, r24 · 24,748 342×48
button · icon arrow_back onSurface · says "Back" · 4,32 48×48
text · "Alarms & reminders" titleLarge onSurface · 56,42 193×28
box · fill primary, r24 · 24,104 48×48
  icon · icon event_available white · 36,116 24×24
text · "Dayshift" titleLarge onSurface · 88,114 80×28
switch · "Allow setting alarms and reminders" bodyLarge onPrimaryContainer · fill primaryContainer, r28 · 24,176 342×72
text · "Allow this app to set alarms and schedule time-sensitive actions. This lets the app run in the background, which may use more battery." bodyMedium onSurfaceVariant · 0,256 390×76
```

## Saved
Board `ReminderAsk-Saved.dc.html`, state `saved` of `ReminderAsk`

```text
Like "The page in Android settings", with these changes
+ status · fill inverseSurface, r4 · 24,684 342×48
+   text · "It rings at 11:05 AM" bodyMedium inverseOnSurface · 40,700 122×16
+   button · "Reminders" labelLarge inversePrimary · 275,684 83×48
- button · icon arrow_back · says "Back"
- text · "Alarms & reminders"
- icon · icon event_available
- text · "Dayshift"
- switch · "Allow setting alarms and reminders"
- text · "Allow this app to set alarms and schedule time-sensitive actions. This lets the app run in the background, which may use more battery."
```

## Said no
Board `ReminderAsk-No.dc.html`, state `mute` of `ReminderAsk`

```text
Like "Saved", with these changes
+   text · "Saved, but it can’t ring" bodyMedium inverseOnSurface · 40,700 136×16
- text · "It rings at 11:05 AM"
```

## Second and last time
Board `ReminderAsk-Again.dc.html`, state `again` of `ReminderAsk` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,540 390×304
  heading · "Turn on reminders?" headlineSmall onSurface · 24,578 206×28
  text · "Without notifications nothing can ring. You said no last time, so we ask only this once more." bodyMedium onSurfaceVariant · 24,614 339×36
  box · fill primaryContainer, r12 · 24,664 342×60
    text · "Write project report" labelLarge onPrimaryContainer · 40,676 278×20
    text · "11:05 AM, can’t ring yet" bodySmall onPrimaryContainer · 40,697 124×14
    icon · icon notifications_off onPrimaryContainer · 330,684 20×20
  button · "No, thanks" labelLarge primary · border 1 outline, r24 · 24,748 168×48
  button · "Turn on" labelLarge white · fill primary, r24 · 200,748 166×48
```

## Blocked
Board `ReminderAsk-Blocked.dc.html`, state `blocked` of `ReminderAsk` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,540 390×304
  heading · "Turn it on in Android" headlineSmall onSurface · 24,578 215×28
  text · "Android does not let us ask again. Open settings and switch on notifications." bodyMedium onSurfaceVariant · 24,614 327×36
  box · fill primaryContainer, r12 · 24,664 342×60
    text · "Write project report" labelLarge onPrimaryContainer · 40,676 278×20
    text · "11:05 AM, can’t ring yet" bodySmall onPrimaryContainer · 40,697 124×14
    icon · icon notifications_off onPrimaryContainer · 330,684 20×20
  button · "Not now" labelLarge primary · border 1 outline, r24 · 24,748 168×48
  button · "Open settings" labelLarge white · fill primary, r24 · 200,748 166×48
```

## A task
Board `ReminderNote.dc.html`

```text
text · "10:50" displayMedium onSurface · 24,63 112×53
text · "Tue, Dec 29" bodyLarge onSurfaceVariant · 24,116 342×24
box · fill surface, r28 · 12,164 366×148
  box · fill primary, r12 · 28,180 24×24
    icon · icon notifications white · 32,184 16×16
  text · "Reminder · now" bodySmall onSurfaceVariant · 60,185 83×14
  text · "Call the bank in 10 m" titleMedium onSurface · 28,214 150×19
  text · "11:00 AM, 15 m" bodyMedium onSurfaceVariant · 28,238 97×16
  button · "Start" labelLarge primary · 16,260 55×48
  button · "Snooze 10 m" labelLarge primary · 71,260 106×48
  button · "Done" labelLarge primary · 176,260 56×48
```

## A habit
Board `ReminderNote-Habit.dc.html`, state `habit` of `ReminderNote`

```text
text · "2:00" displayMedium onSurface · 24,63 87×53
text · "Tue, Dec 29" bodyLarge onSurfaceVariant · 24,116 342×24
box · fill surface, r28 · 12,164 366×148
  box · fill primary, r12 · 28,180 24×24
    icon · icon notifications white · 32,184 16×16
  text · "Habit · now" bodySmall onSurfaceVariant · 60,185 60×14
  text · "Walk" titleMedium onSurface · 28,214 35×19
  text · "After Lunch, 1 of 5 this week" bodyMedium onSurfaceVariant · 28,238 176×16
  button · "Done" labelLarge primary · 16,260 56×48
  button · "Snooze 10 m" labelLarge primary · 72,260 106×48
  button · "Skip today" labelLarge primary · 178,260 89×48
```

## The phone was off
Board `ReminderNote-PhoneOff.dc.html`, state `boot` of `ReminderNote`

```text
text · "11:40" displayMedium onSurface · 24,63 112×53
text · "Tue, Dec 29" bodyLarge onSurfaceVariant · 24,116 342×24
box · fill surface, r28 · 12,164 366×148
  box · fill primary, r12 · 28,180 24×24
    icon · icon notifications white · 32,184 16×16
  text · "Reminder · now" bodySmall onSurfaceVariant · 60,185 83×14
  text · "Your phone was off" titleMedium onSurface · 28,214 138×19
  text · "Call the bank was at 11:00 AM." bodyMedium onSurfaceVariant · 28,238 192×16
  button · "Find a new time" labelLarge primary · 16,260 123×48
  button · "Done" labelLarge primary · 139,260 56×48
```

## After a button in the notification
Board `ReminderNote-After.dc.html`, state `after` of `ReminderNote`

```text
text · "10:50" displayMedium onSurface · 24,63 112×53
text · "Tue, Dec 29" bodyLarge onSurfaceVariant · 24,116 342×24
box · fill surface, r28 · 12,164 366×148
  box · fill primary, r12 · 28,180 24×24
    icon · icon notifications white · 32,184 16×16
  text · "Reminder · now" bodySmall onSurfaceVariant · 60,185 83×14
  text · "Call the bank done" titleMedium onSurface · 28,214 132×19
  text · "It is out of your day." bodyMedium onSurfaceVariant · 28,238 121×16
  button · "Undo" labelLarge primary · 16,260 57×48
```
