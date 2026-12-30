# 17 · Settings, Your data, Send feedback, About

**In one line:** one plain list. The name, below it the current value, nothing else.
**Question it answers:** "Is everything set, or is something missing?"

## 1. Where it starts and ends
Only from Today > ⋮ > Settings.

## 2. Screens
| Screen | Board | State |
|---|---|---|
| Settings | `SettingsHome.dc.html` | the component itself |
| Settings, the end | `SettingsHome-End.dc.html` | `end` of `SettingsHome` |
| Something is missing | `SettingsHome-Fix.dc.html` | `fix` of `SettingsHome` |
| New tasks | `SettingsHome-Tasks.dc.html` | `tasks` of `SettingsHome` |
| Long tasks | `SettingsHome-Long.dc.html` | `long` of `SettingsHome` |
| Calendars | `SettingsHome-Calendars.dc.html` | `cals` of `SettingsHome` |
| Morning and evening | `SettingsHome-Day.dc.html` | `day` of `SettingsHome` |
| Theme | `SettingsHome-Theme.dc.html` | `look` of `SettingsHome` |
| Your data | `SettingsHome-Data.dc.html` | `data` of `SettingsHome` |
| No backup yet | `SettingsHome-NoBackup.dc.html` | `nob` of `SettingsHome` |
| The folder is gone | `SettingsHome-FolderGone.dc.html` | `gone` of `SettingsHome` |
| Restore a backup | `SettingsHome-Restore.dc.html` | `restore` of `SettingsHome` |
| Restored | `SettingsHome-Restored.dc.html` | `restored` of `SettingsHome` |
| Delete everything | `SettingsHome-Delete.dc.html` | `del` of `SettingsHome` |
| Send feedback | `SendFeedback.dc.html` | the component itself |
| Ready to submit | `SendFeedback-Ready.dc.html` | `ready` of `SendFeedback` |
| No email app | `SendFeedback-NoEmail.dc.html` | `nomail` of `SendFeedback` |
| About | `AboutApp.dc.html` | the component itself |
| Update available | `AboutApp-Update.dc.html` | `update` of `AboutApp` |

Every text, icon, color and size on them: `../screens/17-settings.md`.

## 3. The list
| Group | Row | Shows | Opens |
|---|---|---|---|
| Planning | Hours | 9:00 AM – 6:00 PM, weekdays | The Hours page, with breaks |
| | New tasks | 30 m long, 10 m apart | A sheet with two blocks that change while you choose |
| | Long tasks | In the morning | A sheet: morning, afternoon, any time |
| | Calendars | 2 of 3 shown | The calendars sheet, here in Settings |
| Reminders and data | Reminders | On time | The Reminders page, with quiet hours and snooze |
| | Morning and evening | 8:00 AM and 8:30 PM | A sheet: the two notifications and their times |
| | Your data | Backed up today | Backup, restore, From another app, Delete everything |
| App | Theme | Same as the phone | A sheet |
| | Send feedback | | Send feedback, see below |
| | Share this app | | The share sheet of Android |
| | Rate this app ↗ | | The store page |
| | Privacy policy ↗, Terms of service ↗ | | A Custom Tab |
| | About | Version 1.0 | About, see below |

↗ marks a row that leaves the app.

A row is 64 high with a value, 56 without. A small blue heading above each group, an outlined icon, no arrows, no tiles, no headline. If something needs help, only that row gets a small label: Fix, Set up or Back up.

## 4. The sheets

| Sheet | Title and line | Content |
|---|---|---|
| New tasks | "Only a start. You can change each task." | A small picture with two blocks and the space between them that changes with the choice · Length 15, 30, 45 m, 1 h · Space after each task None, 5, 10, 15 m · Done |
| Long tasks | "An hour or more. Replan puts them here when there is room." | In the morning, In the afternoon, Any time |
| Calendars | | One switch for each calendar with its color · "Show my tasks in other calendars. Adds them to your phone calendar" · Done |
| Morning and evening | "One notification each. Not on days off." | Morning "Does today work?" with its time · Evening "What about the rest?" with its time · Morning with my alarm "Uses the alarm of your phone" · Done |
| Theme | | Same as the phone, Light, Dark |

## 5. Your data

| State | Headline | Line | Button |
|---|---|---|---|
| Backed up | Backed up today | 3:10 AM, in Documents. 214 tasks, 4 habits and 2 routines. | Back up now |
| None yet | No backup yet | 214 tasks, 4 habits and 2 routines are only on this phone. | Choose a folder |
| Folder gone | Backed up 6 days ago | In Documents. … and the card "The folder is gone. It was moved or deleted. Pick a new one." | Choose a folder |
| Nothing there | Nothing here | This phone has no tasks, habits or routines now. | |

Rows: Every day (switch, "At night. The last 7 files are kept") · Folder · Restore a backup "From a file" · From another app "A file or a pasted list" · Delete everything "Tasks, habits and routines" in error color.

**Dialogs**
- "Restore this backup?" "From yesterday: 209 tasks, 4 habits and 2 routines. It replaces what is on this phone now." Cancel · Restore. Then "Backup restored" with Undo.
- "Delete everything?" "214 tasks, 4 habits and 2 routines will be gone from this phone. This can't be undone. Your backup files stay." (or "You have no backup.") Delete in error color · Keep it. Then "Everything is deleted", no Undo.

## 6. Every tap
| Tap | Result |
|---|---|
| Hours, Reminders, Send feedback, About | Page |
| New tasks, Morning and evening, Calendars | Sheet with Done. The user stays in Settings |
| Calendars without access | Android's question first |
| Long tasks, Theme | Sheet, one tap |
| Your data | Page: Back up now, Every day, Folder, Restore, From another app, Delete everything |
| Folder, Restore a backup | Android's picker. Restore then asks in a dialog |
| Delete everything | Dialog. No Undo, and it says so |
| Share this app | Android's share sheet |
| Rate this app ↗, Privacy policy ↗, Terms of service ↗ | The store, Custom Tab |
| Feedback: topics, comment, Submit | The email app. No email app: Sheet with Copy message |
| About: Check for updates | "You have the latest version", or a sheet with Later and Update |
| About: Sumino Apps, Email support, Open source, the two links | The store, the email app, the list of licenses (from the Google library), Custom Tab |

Back, sheets and dialogs follow `../INTERACTIONS.md` §2 and §3 unless it is written here.

## 7. Send feedback
**File:** `SendFeedback` component and its boards. The same flow as in ScriptTake and Dual Camera: topics, comment, system information, Submit. Topics are chips, so the whole form fits on one screen.

| When | What happens |
|---|---|
| No topic is picked | "Select at least one topic." and Submit is off. A comment is not required |
| Submit | The email app opens with address, subject (the topics) and text filled in. The user sends it there |
| Back from the email app | The form is still filled in. Android does not say if the email was sent, so the app does not claim it |
| No email app | "No email app found" with "Copy message". The address is part of the copied text |
| System information is on | Phone model, Android version and app version are added at the end of the email, where they can be read before sending |
| Comment | Up to 1,000 characters. The field scrolls inside, and the form scrolls above the keyboard |

**Layout:** headline "Share your feedback", line "It helps us make the app better." "What is it about?" with chips: Planning, Replan, Calendar, Reminders, Focus, Habits, Crash or freeze, Idea, Other. "Your comment" with the hint "What happened, or what would you like to see?". Switch "Include system information". Line "Select at least one topic." or "Opens in your email app." Button "Submit feedback". Below: "By submitting, you agree to our Privacy Policy."

**The email:** to the support address, subject = app name and the topics, body = the comment, an empty line, then phone model, Android version and app version if the switch is on.

## 8. About
**File:** `AboutApp` component and its boards.

| When | What happens |
|---|---|
| Opened | Version, what is new in it, developer, support, licenses, Privacy policy, Terms of service |
| Check for updates | "Checking", then "You have the latest version" or the update sheet |
| Update available | The label turns to "Update available" and the button to "Update". The sheet has Later and Update |
| Update | Downloads in the background. When it is ready: "Restart to finish" with a Restart button |
| No connection, or not installed from the store | "Can't check right now". Nothing else changes |
| Sumino Apps ↗ | The developer page in the store |
| Email support | The email app with the address |
| Open source | The list of licenses |

**Layout:** icon, name, "Daily planner", "Version 1.0 (1)" with the label "Up to date" or "Update available", button Check for updates. "What's new" with 3 lines for this version. "App information": Developer, Support, Licenses. The two links. The line with the year.

## 9. Conditions
| When | What happens |
|---|---|
| Reminders are fine and the backup is 7 days old or newer | No label anywhere |
| Reminders can be late | "Can be late" and a "Fix" label on that row |
| No backup, the folder is gone, or the backup is older than 7 days | The label says what to do: "Set up", "Fix" or "Back up" |
| New length or space | For new tasks and the next Replan. Tasks that are planned stay where they are |
| Long tasks | 1 h or more. Replan prefers this half of the day, but never lets a task miss its due date for it |
| No backup yet | "Choose a folder" makes the first one right away. Never forced, and no pop-up in Today |
| Every day | At night, when the phone is not busy. The last 7 files are kept |
| The folder was moved or deleted | "The folder is gone", and the last good date stays visible |
| Restore | A dialog says what is in the file and from when. Then it replaces everything, with Undo |
| The file is broken, or from a newer app version | Nothing is changed: "This file can't be read" or "Update the app first" |
| Delete everything | A dialog says what will be gone, and if there is a backup. Delete is red, "Keep it" comes last. No Undo |
| Nothing to delete | The row does nothing |
| Rate this app | Opens the store page |

### What is not in Settings, and why
| Old row | Where it is now |
|---|---|
| Week starts on | From the phone's region |
| Snooze, sound, permissions | On the Reminders page. Sound is in Android's settings |
| Focus length, break length | In Focus. The length comes from the task |
| Breaks | On the Hours page |
| Morning plan, evening review | One row: Morning and evening |

## 10. Data
**Reads and writes:** all settings of `../DATA_MODEL.md` §6. Backup and Restore: `../DATA_MODEL.md` §8.

## 11. Android and Compose notes
- Settings: DataStore. Backup file: one ZIP with JSON and a `schema_version`. Attachments are in it too.
- Folder: `ACTION_OPEN_DOCUMENT_TREE` with `takePersistableUriPermission()`. No storage permission. Write a temporary file first, then rename it, so a half-written file never counts.
- Every day: `WorkManager`, once a day, battery not low.
- Restore: read and check the whole file first, then one Room transaction. Keep the old data as a file until the next day for Undo. Set alarms and widgets again.
- Android's own backup stays on as well (up to 25 MB, in the user's Google account). The app cannot see if it worked, so the page does not mention it as a fact.
- Theme: the option stays in Settings (owner). The dark color scheme is set up in the code, not on the canvas. Until it exists, a release build must not offer "Dark".
- Feedback: `ACTION_SENDTO` with a `mailto:` address. No server and no permission. Catch `ActivityNotFoundException` instead of asking which apps are installed.
- Updates: Play In-App Updates (`AppUpdateManager`, flexible). "What's new" is text in the app, changed with every version.
- Licenses: the open source licenses plugin of Google Play services.
- **Needed from the owner:** the support email address.
- Rating: the in-app review card is asked for after the first applied Replan and 3 days of use, never from this button.

## 12. Done when
- [ ] Every value on the list is the real one, also right after a change in Android's settings.
- [ ] A backup from one phone can be restored on another one with a newer Android.
- [ ] A backup that was cut off half way is refused, and nothing is lost.
- [ ] After Restore: alarms, widgets and the phone calendar are right.
- [ ] Delete everything leaves settings and backup files, and Today shows an empty day.
- [ ] Feedback works without an email app.
- [ ] "Dark" is not offered in a release before it exists.

## 13. Not in this version
"Need quick support" on the feedback form (in ScriptTake it opens a chat in a messaging app). "More apps" and "Reset all settings", which Dual Camera and ScriptTake have. Reset makes no sense here: there are only a few choices, and each is one tap. A language row (Android 13 and up has one for each app), wallpaper colors, app icons.
