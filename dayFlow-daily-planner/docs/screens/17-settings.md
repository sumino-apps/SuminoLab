# Screen reference 17: Settings

> Made by a script from the finished boards. Behavior, logic and rules: `../features/17-settings.md`. How to read these lines: `README.md` in this folder.

## Settings
Board `SettingsHome.dc.html`

```text
button · icon arrow_back onSurface · says "Back" · 4,32 48×48
text · "Settings" titleLarge onSurface · 56,42 322×28
heading · "Planning" labelLarge primary · 24,96 342×40
button · "Hours" bodyLarge onSurface | "9:00 AM – 6:00 PM, weekdays" bodyMedium onSurfaceVariant · icon work onSurfaceVariant · 0,136 390×64
button · "New tasks" bodyLarge onSurface | "30 m long, 10 m apart" bodyMedium onSurfaceVariant · icon add_task onSurfaceVariant · 0,200 390×64
button · "Long tasks" bodyLarge onSurface | "In the morning" bodyMedium onSurfaceVariant · icon hourglass_empty onSurfaceVariant · 0,264 390×64
button · "Calendars" bodyLarge onSurface | "2 of 3 shown" bodyMedium onSurfaceVariant · icon calendar_month onSurfaceVariant · 0,328 390×64
heading · "Reminders and data" labelLarge primary · 24,408 342×40
button · "Reminders" bodyLarge onSurface | "On time" bodyMedium onSurfaceVariant · icon notifications onSurfaceVariant · 0,448 390×64
button · "Morning and evening" bodyLarge onSurface | "8:00 AM and 8:30 PM" bodyMedium onSurfaceVariant · icon routine onSurfaceVariant · 0,512 390×64
button · "Your data" bodyLarge onSurface | "Backed up today" bodyMedium onSurfaceVariant · icon save onSurfaceVariant · 0,576 390×64
heading · "App" labelLarge primary · 24,656 342×40
button · "Theme" bodyLarge onSurface | "Same as the phone" bodyMedium onSurfaceVariant · icon contrast onSurfaceVariant · 0,696 390×64
button · "Send feedback" bodyLarge onSurface · icon chat onSurfaceVariant · 0,760 390×56
button · "Share this app" bodyLarge onSurface · icon share onSurfaceVariant · 0,816 390×56
button · "Rate this app" bodyLarge onSurface · icon star onSurfaceVariant, open_in_new onSurfaceVariant · 0,872 390×56
button · "Privacy policy" bodyLarge onSurface · icon policy onSurfaceVariant, open_in_new onSurfaceVariant · 0,928 390×56
button · "Terms of service" bodyLarge onSurface · icon description onSurfaceVariant, open_in_new onSurfaceVariant · 0,984 390×56
button · "About" bodyLarge onSurface | "Version 1.0" bodyMedium onSurfaceVariant · icon info onSurfaceVariant · 0,1040 390×64
```

## Settings, the end
Board `SettingsHome-End.dc.html`, state `end` of `SettingsHome`

```text
Like "Settings", with these changes
```

## Something is missing
Board `SettingsHome-Fix.dc.html`, state `fix` of `SettingsHome`

```text
Like "Settings", with these changes
+ button · "Reminders" bodyLarge onSurface | "Can be late" bodyMedium onSurfaceVariant | "Fix" labelMedium onTertiaryContainer · icon notifications onSurfaceVariant · 0,448 390×64
+ button · "Your data" bodyLarge onSurface | "No backup yet" bodyMedium onSurfaceVariant | "Set up" labelMedium onTertiaryContainer · icon save onSurfaceVariant · 0,576 390×64
- button · "Reminders" | "On time" · icon notifications
- button · "Your data" | "Backed up today" · icon save
```

## New tasks
Board `SettingsHome-Tasks.dc.html`, state `tasks` of `SettingsHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,286 390×558
  heading · "New tasks" headlineSmall onSurface · 24,324 112×28
  text · "Only a start. You can change each task." bodyMedium onSurfaceVariant · 24,360 244×16
  box · border 1 outlineVariant, r16 · 24,394 342×170
    text · "9:00 AM" bodySmall onSurfaceVariant · 40,410 60×56
    box · fill primaryContainer, r12 · 108,410 242×56
      text · "New task" labelLarge onPrimaryContainer · 124,428 58×20
      text · "30 m" bodySmall onPrimaryContainer · 307,431 27×14
    text · "10 m free" bodySmall onSurfaceVariant · 124,471 51×16
    text · "9:40 AM" bodySmall onSurfaceVariant · 40,495 51×14
    box · fill primaryContainer, r12 · 108,492 242×56
      text · "Next task" labelLarge onPrimaryContainer · 124,510 59×20
      text · "30 m" bodySmall onPrimaryContainer · 307,513 27×14
  text · "Length" labelLarge onSurfaceVariant · 0,580 390×28
  button · "15 m" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 66×32 · 24,608 66×48
  button [on] · "30 m" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 84×32 · 98,608 84×48
  button · "45 m" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 66×32 · 189,608 66×48
  button · "1 h" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 53×32 · 263,608 53×48
  text · "Space after each task" labelLarge onSurfaceVariant · 0,656 390×28
  button · "None" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 67×32 · 24,684 67×48
  button · "5 m" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 58×32 · 99,684 58×48
  button [on] · "10 m" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 84×32 · 165,684 84×48
  button · "15 m" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 66×32 · 256,684 66×48
  button · "Done" labelLarge white · fill primary, r24 · 24,748 342×48
  box · fill onSurface, r2 · 141,830 108×4
```

## Long tasks
Board `SettingsHome-Long.dc.html`, state `long` of `SettingsHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,504 390×340
  heading · "Long tasks" headlineSmall onSurface · 24,542 117×28
  text · "An hour or more. Replan puts them here when there is room." bodyMedium onSurfaceVariant · 24,578 333×36
  radio [on] · "In the morning" bodyLarge onSurface · icon radio_button_checked primary · 0,628 390×56
  radio · "In the afternoon" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant · 0,684 390×56
  radio · "Any time" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant · 0,740 390×56
  box · fill onSurface, r2 · 141,830 108×4
```

## Calendars
Board `SettingsHome-Calendars.dc.html`, state `cals` of `SettingsHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,400 390×444
  heading · "Calendars" headlineSmall onSurface · 24,438 108×28
  switch [on] · "Personal" bodyLarge onSurface · icon circle(filled) primary · 0,480 390×56
  switch [on] · "Work" bodyLarge onSurface · icon circle(filled) tertiary · 0,536 390×56
  switch · "Holidays" bodyLarge onSurface · icon circle(filled) secondary · 0,592 390×56
  switch · "Show my tasks in other calendars" bodyLarge onSurface | "Adds them to your phone calendar" bodyMedium onSurfaceVariant · icon sync_alt onSurfaceVariant · 0,648 390×84
  button · "Done" labelLarge white · fill primary, r24 · 24,748 342×48
  box · fill onSurface, r2 · 141,830 108×4
```

## Morning and evening
Board `SettingsHome-Day.dc.html`, state `day` of `SettingsHome` · only the sheet or dialog, the page behind it is unchanged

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

## Theme
Board `SettingsHome-Theme.dc.html`, state `look` of `SettingsHome` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,548 390×296
  heading · "Theme" headlineSmall onSurface · 24,586 74×28
  radio [on] · "Same as the phone" bodyLarge onSurface · icon radio_button_checked primary · 0,628 390×56
  radio · "Light" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant · 0,684 390×56
  radio · "Dark" bodyLarge onSurface · icon radio_button_unchecked onSurfaceVariant · 0,740 390×56
  box · fill onSurface, r2 · 141,830 108×4
```

## Your data
Board `SettingsHome-Data.dc.html`, state `data` of `SettingsHome`

```text
button · icon arrow_back onSurface · says "Back to Settings" · 4,32 48×48
text · "Your data" titleLarge onSurface · 56,42 322×28
heading · "Backed up today" headlineMedium onSurface · 24,97 206×33
text · "3:10 AM, in Documents. 214 tasks, 4 habits and 2 routines." bodyLarge onSurfaceVariant · 24,138 337×43
button · "Back up now" labelLarge onSecondaryContainer · icon save onSecondaryContainer · fill secondaryContainer, r20, drawn 148×40 · 24,200 148×48
heading · "Backup" labelLarge primary · 24,264 342×40
switch [on] · "Every day" bodyLarge onSurface | "At night. The last 7 files are kept" bodyMedium onSurfaceVariant · icon schedule onSurfaceVariant · 0,304 390×60
button · "Folder" bodyLarge onSurface | "Documents" bodyMedium onSurfaceVariant · icon folder onSurfaceVariant · 0,364 390×64
heading · "Bring in" labelLarge primary · 24,444 342×40
button · "Restore a backup" bodyLarge onSurface | "From a file" bodyMedium onSurfaceVariant · icon settings_backup_restore onSurfaceVariant · 0,484 390×64
button · "From another app" bodyLarge onSurface | "A file or a pasted list" bodyMedium onSurfaceVariant · icon move_to_inbox onSurfaceVariant · 0,548 390×64
heading · "On this phone" labelLarge primary · 24,628 342×40
button · "Delete everything" bodyLarge error | "Tasks, habits and routines" bodyMedium onSurfaceVariant · icon delete error · 0,668 390×64
```

## No backup yet
Board `SettingsHome-NoBackup.dc.html`, state `nob` of `SettingsHome`

```text
button · icon arrow_back onSurface · says "Back to Settings" · 4,32 48×48
text · "Your data" titleLarge onSurface · 56,42 322×28
heading · "No backup yet" headlineMedium onSurface · 24,97 178×33
text · "214 tasks, 4 habits and 2 routines are only on this phone." bodyLarge onSurfaceVariant · 24,138 321×43
button · "Choose a folder" labelLarge white · icon create_new_folder white · fill primary, r20, drawn 167×40 · 24,200 167×48
heading · "Bring in" labelLarge primary · 24,264 342×40
button · "Restore a backup" bodyLarge onSurface | "From a file" bodyMedium onSurfaceVariant · icon settings_backup_restore onSurfaceVariant · 0,304 390×64
button · "From another app" bodyLarge onSurface | "A file or a pasted list" bodyMedium onSurfaceVariant · icon move_to_inbox onSurfaceVariant · 0,368 390×64
heading · "On this phone" labelLarge primary · 24,448 342×40
button · "Delete everything" bodyLarge error | "Tasks, habits and routines" bodyMedium onSurfaceVariant · icon delete error · 0,488 390×64
```

## The folder is gone
Board `SettingsHome-FolderGone.dc.html`, state `gone` of `SettingsHome`

```text
button · icon arrow_back onSurface · says "Back to Settings" · 4,32 48×48
text · "Your data" titleLarge onSurface · 56,42 322×28
heading · "Backed up 6 days ago" headlineMedium onSurface · 24,97 272×33
text · "In Documents. 214 tasks, 4 habits and 2 routines." bodyLarge onSurfaceVariant · 24,138 271×43
box · border 1 outlineVariant, r16 · 24,208 342×124
  box · fill tertiaryContainer, r12 · 40,226 40×40
    icon · icon folder_off onTertiaryContainer · 48,234 24×24
  text · "The folder is gone" titleMedium onSurface · 96,224 254×24
  text · "It was moved or deleted. Pick a new one." bodyMedium onSurfaceVariant · 96,248 254×20
  button · "Choose a folder" labelLarge primary · 227,276 123×48
heading · "Backup" labelLarge primary · 24,348 342×40
switch [on] · "Every day" bodyLarge onSurface | "At night. The last 7 files are kept" bodyMedium onSurfaceVariant · icon schedule onSurfaceVariant · 0,388 390×60
button · "Folder" bodyLarge onSurface | "Not found" bodyMedium onSurfaceVariant · icon folder onSurfaceVariant · 0,448 390×64
heading · "Bring in" labelLarge primary · 24,528 342×40
button · "Restore a backup" bodyLarge onSurface | "From a file" bodyMedium onSurfaceVariant · icon settings_backup_restore onSurfaceVariant · 0,568 390×64
button · "From another app" bodyLarge onSurface | "A file or a pasted list" bodyMedium onSurfaceVariant · icon move_to_inbox onSurfaceVariant · 0,632 390×64
heading · "On this phone" labelLarge primary · 24,712 342×40
button · "Delete everything" bodyLarge error | "Tasks, habits and routines" bodyMedium onSurfaceVariant · icon delete error · 0,752 390×64
```

## Restore a backup
Board `SettingsHome-Restore.dc.html`, state `restore` of `SettingsHome` · only the sheet or dialog, the page behind it is unchanged

```text
alertdialog · says "Restore this backup?" · fill surfaceContainerHigh, r28 · 39,308 312×228
  heading · "Restore this backup?" headlineSmall onSurface · 63,332 264×32
  text · "From yesterday: 209 tasks, 4 habits and 2 routines. It replaces what is on this phone now." bodyMedium onSurfaceVariant · 63,382 258×56
  button · "Cancel" labelLarge primary · 180,464 67×48
  button · "Restore" labelLarge primary · 255,464 72×48
```

## Restored
Board `SettingsHome-Restored.dc.html`, state `restored` of `SettingsHome`

```text
Like "Your data", with these changes
+ text · "3:10 AM, in Documents. 209 tasks, 4 habits and 2 routines." bodyLarge onSurfaceVariant · 24,138 337×43
+ status · fill inverseSurface, r4 · 24,756 342×48
+   text · "Backup restored" bodyMedium inverseOnSurface · 40,772 101×16
+   button · "Undo" labelLarge inversePrimary · 309,756 49×48
- text · "3:10 AM, in Documents. 214 tasks, 4 habits and 2 routines."
```

## Delete everything
Board `SettingsHome-Delete.dc.html`, state `del` of `SettingsHome` · only the sheet or dialog, the page behind it is unchanged

```text
alertdialog · says "Delete everything?" · fill surfaceContainerHigh, r28 · 39,308 312×228
  heading · "Delete everything?" headlineSmall onSurface · 63,332 264×32
  text · "214 tasks, 4 habits and 2 routines will be gone from this phone. This can’t be undone. Your backup files stay." bodyMedium onSurfaceVariant · 63,382 252×56
  button · "Delete" labelLarge error · 188,464 64×48
  button · "Keep it" labelLarge primary · 260,464 67×48
```

## Send feedback
Board `SendFeedback.dc.html`

```text
button · icon arrow_back onSurface · says "Back" · 4,32 48×48
text · "Send feedback" titleLarge onSurface · 56,42 322×28
heading · "Share your feedback" headlineMedium onSurface · 24,96 342×36
text · "It helps us make the app better." bodyLarge onSurfaceVariant · 24,136 342×24
heading · "What is it about?" titleMedium onSurface · 24,184 342×24
button · "Planning" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 89×32 · 24,212 89×48
button · "Replan" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 77×32 · 121,212 77×48
button · "Calendar" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 90×32 · 206,212 90×48
button · "Reminders" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 101×32 · 24,260 101×48
button · "Focus" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 72×32 · 133,260 72×48
button · "Habits" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 75×32 · 213,260 75×48
button · "Crash or freeze" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 129×32 · 24,308 129×48
button · "Idea" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 61×32 · 161,308 61×48
button · "Other" labelLarge onSurfaceVariant · border 1 outline, r8, drawn 69×32 · 230,308 69×48
label · "Your comment" titleMedium onSurface · 24,372 342×24
text field · hint "What happened, or what would you like to see?" · border 1 outline, r12 · 24,404 342×146
switch [on] · "Include system information" bodyLarge onSurface | "Phone, Android and app version" bodyMedium onSurfaceVariant · icon info onSurfaceVariant · 0,566 390×60
text · "Select at least one topic." bodyMedium onSurfaceVariant · 119,706 153×16
button [disabled] · "Submit feedback" labelLarge onSurface 38% · fill onSurface 12%, r24 · 24,732 342×48
text · "By submitting, you agree to our" bodySmall onSurfaceVariant | "." bodySmall onSurfaceVariant · 24,788 342×16
  button · "Privacy Policy" labelMedium primary struck · 240,789 75×14
```

## Ready to submit
Board `SendFeedback-Ready.dc.html`, state `ready` of `SendFeedback`

```text
Like "Send feedback", with these changes
+ button [on] · "Replan" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 95×32 · 121,212 95×48
+ button [on] · "Idea" labelLarge onSecondaryContainer · icon check onSecondaryContainer · fill secondaryContainer, border 1 secondaryContainer, r8, drawn 79×32 · 161,308 79×48
+ text field · "It would be great if Replan could keep my gym in the morning." bodyLarge onSurface · value "It would be great if Replan could keep my gym in the morning." · hint "What happened, or what would you like to see?" · border 1 outline, r12 · 24,404 342×146
+ text · "Opens in your email app." bodyMedium onSurfaceVariant · 118,706 153×16
+ button · "Submit feedback" labelLarge white · fill primary, r24 · 24,732 342×48
- button · "Replan"
- button · "Idea"
- text field · hint "What happened, or what would you like to see?"
- text · "Select at least one topic."
- button [disabled] · "Submit feedback"
```

## No email app
Board `SendFeedback-NoEmail.dc.html`, state `nomail` of `SendFeedback` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,608 390×236
  heading · "No email app found" headlineSmall onSurface · 24,646 209×28
  text · "Copy your message and send it from any other place. The address is in it." bodyMedium onSurfaceVariant · 24,682 330×36
  button · "Cancel" labelLarge primary · border 1 outline, r24 · 24,748 168×48
  button · "Copy message" labelLarge white · fill primary, r24 · 200,748 166×48
  box · fill onSurface, r2 · 141,830 108×4
```

## About
Board `AboutApp.dc.html`

```text
button · icon arrow_back onSurface · says "Back" · 4,32 48×48
text · "About" titleLarge onSurface · 56,42 322×28
box · fill primaryContainer, r40 · 155,96 80×80
  box · fill inversePrimary, r4 · 180,115 30×12
  box · fill primary, r4 · 180,130 30×12
  box · fill tertiaryFixedDim, r4 · 180,145 19×12
heading · "Dayshift" titleLarge onSurface · 155,192 80×28
text · "Daily planner" bodyMedium onSurfaceVariant · 155,220 80×20
text · "Version 1.0 (1)" bodyMedium onSurfaceVariant | "Up to date" labelMedium onPrimaryContainer · 106,248 178×24
button · "Check for updates" labelLarge onSecondaryContainer · icon update onSecondaryContainer · fill secondaryContainer, r20, drawn 182×40 · 104,284 182×48
box · fill surfaceContainerLow, r16 · 24,348 342×180
  heading · "What’s new" titleMedium onSurface · 40,364 81×24
  text · "1.0 · Dec 2026" bodySmall onSurfaceVariant · 274,369 76×16
  icon · icon check primary · 40,396 20×40
  text · "Replan moves what no longer fits, and shows you first" bodyMedium onSurfaceVariant · 72,398 236×36
  icon · icon check primary · 40,444 20×40
  text · "Plan your week around the 3 things that matter most" bodyMedium onSurfaceVariant · 72,446 245×36
  icon · icon check primary · 40,492 20×20
  text · "Focus timer, habits and routines" bodyMedium onSurfaceVariant · 72,494 198×16
box · fill surfaceContainerLow, r16 · 24,544 342×206
  heading · "App information" titleMedium onSurface · 40,560 310×24
  text · "Developer" bodyMedium onSurfaceVariant · 40,602 62×20
  button · "Sumino Apps" labelLarge primary · icon open_in_new primary · 241,588 109×48
  text · "Support" bodyMedium onSurfaceVariant · 40,651 49×20
  button · "Email support" labelLarge primary · icon mail primary · 237,637 113×48
  text · "Licenses" bodyMedium onSurfaceVariant · 40,700 55×20
  button · "Open source" labelLarge primary · icon chevron_right primary · 245,686 105×48
button · "Privacy policy" labelLarge primary · 79,758 103×48
button · "Terms of service" labelLarge primary · 190,758 121×48
text · "Dayshift · © 2026 Sumino Apps" bodySmall onSurfaceVariant · 24,806 342×16
```

## Update available
Board `AboutApp-Update.dc.html`, state `update` of `AboutApp` · only the sheet or dialog, the page behind it is unchanged

```text
dialog · fill surfaceContainerLow, r28 · 0,608 390×236
  heading · "Update available" headlineSmall onSurface · 24,646 176×28
  text · "Version 1.1 is ready. You can keep using the app while it downloads." bodyMedium onSurfaceVariant · 24,682 335×36
  button · "Later" labelLarge primary · border 1 outline, r24 · 24,748 168×48
  button · "Update" labelLarge white · fill primary, r24 · 200,748 166×48
  box · fill onSurface, r2 · 141,830 108×4
```
