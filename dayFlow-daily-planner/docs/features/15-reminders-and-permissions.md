# 15 · Reminders and permissions: "Proof, not a promise"

**In one line:** the page says if reminders work right now, shows the next ones, and sends one to try.
**Question it answers:** "Will it really ring, and on time?"

Late or missing reminders are the biggest complaint about planner apps. This feature is worth extra time and tests on real phones.

## 1. Where it starts and ends
Settings > Reminders, and the message after a reminder was saved. The questions (`ReminderAsk`) come over the page the user is on. The notifications (`ReminderNote`) come from Android.

## 2. Screens
| Screen | Board | State |
|---|---|---|
| On time | `ReminderHome.dc.html` | the component itself |
| Exact time is off | `ReminderHome-Late.dc.html` | `late` of `ReminderHome` |
| Notifications are off | `ReminderHome-Off.dc.html` | `off` of `ReminderHome` |
| Battery limit is on | `ReminderHome-Limit.dc.html` | `limit` of `ReminderHome` |
| Try one | `ReminderHome-Sent.dc.html` | `sent` of `ReminderHome` |
| It did not ring | `ReminderHome-Why.dc.html` | `why` of `ReminderHome` |
| Fix the battery limit | `ReminderHome-Battery.dc.html` | `battery` of `ReminderHome` |
| Change one reminder | `ReminderHome-One.dc.html` | `one` of `ReminderHome` |
| When to remind you | `ReminderHome-Before.dc.html` | `before` of `ReminderHome` |
| Quiet hours | `ReminderHome-Quiet.dc.html` | `quiet` of `ReminderHome` |
| None today | `ReminderHome-Empty.dc.html` | `empty` of `ReminderHome` |
| First reminder: Android asks | `ReminderAsk.dc.html` | `edit` of `TaskEdit` |
| Exact time, Android 14 and up | `ReminderAsk-Exact.dc.html` | `exact` of `ReminderAsk` |
| The page in Android settings | `ReminderAsk-Page.dc.html` | `page` of `ReminderAsk` |
| Saved | `ReminderAsk-Saved.dc.html` | `saved` of `ReminderAsk` |
| Said no | `ReminderAsk-No.dc.html` | `mute` of `ReminderAsk` |
| Second and last time | `ReminderAsk-Again.dc.html` | `again` of `ReminderAsk` |
| Blocked | `ReminderAsk-Blocked.dc.html` | `blocked` of `ReminderAsk` |
| A task | `ReminderNote.dc.html` | the component itself |
| A habit | `ReminderNote-Habit.dc.html` | `habit` of `ReminderNote` |
| The phone was off | `ReminderNote-PhoneOff.dc.html` | `boot` of `ReminderNote` |
| After a button in the notification | `ReminderNote-After.dc.html` | `after` of `ReminderNote` |

Every text, icon, color and size on them: `../screens/15-reminders-and-permissions.md`.

## 3. The page

| State | Headline | Line | Card |
|---|---|---|---|
| All is well | Reminders are on time | Next is Call the bank at 10:50 AM. | Button "Try one now" |
| Exact time is off | Reminders can be late | Next is Call the bank at about 10:50 AM. | "Exact time is off. Android can hold them back for 10 m or more." Allow exact time |
| The phone limits the app | Reminders can be late | … at about … | "Battery limit is on. This phone can stop them to save battery." Fix it |
| Notifications are off | Reminders are off | 8 reminders set, but nothing can ring. | "Notifications are off. Your tasks are safe. Turn them on in Android." Turn on |
| None today | Reminders are on time | None are set for today. | |

Below: "Coming up today", the next 4 with "Show all 8". The next one is a blue block "In 10 m, starts 11:00 AM", the others are outlined: "10 m before 11:15 AM", "1 h before 2:00 PM", "Habit, after Lunch", "Without a sound, quiet hours", "Can't ring". Then "For every reminder": When, Snooze, Quiet hours, Sound and vibration ↗.

**Did it ring?** After Try one now: "It should be at the top of your screen." No / Yes. No → "Here is why. We checked 4 things on this phone." Notifications, Exact time, Do Not Disturb, Battery, each with its state and the cause highlighted. Fix it.

## 4. Asking for permission, step by step
```text
User sets the first reminder and taps Done
  Android 7 to 12: nothing is asked
  Android 13 and up: Android asks for notifications
     Allow → Android 14 and up, exact time is off: "On the minute?"
                Late is fine → "It rings at about 11:05 AM"
                Open settings → "Alarms & reminders" → back → "It rings at 11:05 AM"
     Don't allow → "Saved, but it can't ring"
Next reminder after a no → "Turn on reminders?" with the reason → Android asks a second time
Said no twice → "Turn it on in Android" → Open settings
```
| Moment | What happens |
|---|---|
| Onboarding, first launch | Nothing is asked |
| The first reminder is set, Android 13 and up | Android's own question, without a screen before it |
| Android 7 to 12 | No question. Notifications are on after install |
| Allowed, Android 14 and up | "On the minute?" once, then the page "Alarms & reminders" in Android. "Late is fine" is a full answer |
| Android 12 and 13 | Exact time is on. Nothing is asked, unless it was switched off |
| "Don't allow" the first time | The reminder is saved: "It can't ring". Nothing else changes |
| The next reminder after that | "Turn on reminders?" with the reason, then Android's question for the second and last time |
| Said no twice | Android does not show the question again. Only Open settings, and only when a reminder is set or on this page |
| The question is swiped away | It does not count as a no |

| Sheet | Text | Buttons |
|---|---|---|
| On the minute? | To save battery, Android can hold a reminder back for 10 m or more. You can allow exact time for this app. "Rings at about 11:05 AM" | Late is fine · Open settings |
| Turn on reminders? | Without notifications nothing can ring. You said no last time, so we ask only this once more. "11:05 AM, can't ring yet" | No, thanks · Turn on |
| Turn it on in Android | Android does not let us ask again. Open settings and switch on notifications. | Not now · Open settings |

## 5. Every tap
| Tap | Result |
|---|---|
| Try one now | A real notification, then "Did it ring?" |
| No | Sheet: 4 checks and the cause, Fix it |
| Turn on, Allow exact time, Fix it | Android's question or settings. Checked again on return |
| A reminder | Sheet: when, for this one only. One tap |
| When, Snooze | Sheet, one tap |
| Quiet hours | Sheet with Done |
| Sound and vibration ↗ | Android's settings |

Back, sheets and dialogs follow `../INTERACTIONS.md` §2 and §3 unless it is written here.

## 6. Logic
**Which reminders exist** (one pure function over the next 48 hours ◆):

| For | Rings | Not sent when |
|---|---|---|
| Task with a time | See "Which value a task has" below | Done, deleted, waiting, being focused on right now, day off |
| Calendar event | 1 h before, can be changed for each one | The calendar is hidden, all-day events |
| Habit | At its moment, if it is still open | Done, skipped, not planned, day off |
| Routine | At its start | Already run today, day off |
| Morning, evening, Sunday | File 04 and 14 | |

- **Which value a task has** ◆: each task is *standard* (follows the setting "When", 10 m before), *own value*, or *off*. Until the user turns on the very first reminder, new tasks are off, so no permission is ever asked without a reason. From then on new tasks are standard. Changing "When" changes all standard tasks, new and old, and leaves own values alone.
- Times that have passed are not set. Two at the same minute are grouped with one sound.
- **Quiet hours** only take the sound away. The reminder still comes.
- **Snooze** rings again after the chosen minutes. The task does not move.
- **Say it out loud:** the phone's text to speech reads "Gym in 10 minutes." ◆ Only if exact time is allowed, not in quiet hours, not on silent, not during a call. If there is no voice for the language, only the normal sound.
- **After the phone was off:** all reminders that were missed become one notification, "Your phone was off".

## 7. Conditions on the page
| When | What happens |
|---|---|
| Everything is allowed | "Reminders are on time" and "Try one now" |
| Exact time is off, or the phone limits the app | "Reminders can be late", and all times say "about" |
| Notifications are off | "Reminders are off". The list stays, and says "Can't ring" |
| More than one problem | Only the first one is shown: notifications, then exact time, then battery |
| Back from Android's settings | Checked again, and the headline changes at once |
| Try one now | A real notification, then "Did it ring?" |
| No | The app checks 4 things and names the cause |
| Nothing is found, and a second No | The battery steps for this phone. Some brands do not tell apps about their limits |
| A reminder is tapped | It can be changed for this one only |
| In quiet hours | It comes without a sound |
| Events | 1 h before. Tasks: 10 m before. Habits and routines: at their moment |
| No reminders today | The list is hidden |

## 8. The notifications
| When | What happens |
|---|---|
| Snooze, Done or Skip today is tapped | The app stays closed. The notification says what happened, with Undo for 10 seconds |
| Task | Start (opens Focus), Snooze 10 m, Done |
| Habit | Done, Snooze 10 m, Skip today. Not sent if it is already done |
| The phone was off at that time | One message: "Your phone was off", with Find a new time |
| The task was moved, done or deleted | The alarm is moved or canceled in the same transaction |
| Day off | No reminders, except for events |
| Focus is running | A reminder for the same task is not sent |
| Several at the same minute | Grouped, and only one sound |
| Snoozed | It rings again, also after a restart. The start time of the task does not change |

| Kind | Title | Text | Buttons | After a tap on a button |
|---|---|---|---|---|
| Task | Call the bank in 10 m | 11:00 AM, 15 m | Start · Snooze 10 m · Done | "Rings again at 11:00 AM" / "Call the bank done. It is out of your day." with Undo |
| Habit | Walk | After Lunch, 1 of 5 this week | Done · Snooze 10 m · Skip today | "Walk done, 2 of 5 this week" / "Walk is skipped today. It does not count as missed." with Undo |
| Phone was off | Your phone was off | Call the bank was at 11:00 AM. | Find a new time · Done | |

## 9. Data
**Reads:** tasks, events, habits, routines, windows, days off, settings. **Writes:** `ReminderChange`, settings, how often was asked, when the last alarm really rang (to find out about late ones ◆).

## 10. Android notes
- **One source:** a pure function `(tasks, habits, routines, events, settings, now) -> List<Reminder>`. Only the next one is set as an alarm. When it rings, the next one is set. The demo was checked with 4,000 random settings.
- **Alarm:** `setExactAndAllowWhileIdle()` if `canScheduleExactAlarms()`, else `setAndAllowWhileIdle()`. Check before every alarm, or it throws a `SecurityException`.
- **Permission:** `SCHEDULE_EXACT_ALARM`. Play allows `USE_EXACT_ALARM` only for alarm, timer and calendar apps, with a declaration and a review. We show calendar events, but planning is the main thing, so do not count on it.
- **Set again** after `BOOT_COMPLETED`, `MY_PACKAGE_REPLACED`, `TIME_SET`, `TIMEZONE_CHANGED` and `ACTION_SCHEDULE_EXACT_ALARM_PERMISSION_STATE_CHANGED`.
- **A second net:** a `WorkManager` job once a day sets the next alarm again if it is missing.
- **Checks:** `areNotificationsEnabled()` and the importance of the channel, `canScheduleExactAlarms()` (API 31), `getCurrentInterruptionFilter()`, `isBackgroundRestricted()` (API 28). Being on Android's normal battery setting is not a problem and is not shown as one.
- **Battery steps:** a small local table by `Build.MANUFACTURER`, with Android's own steps as the default. Do not use `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` before its Play rules are checked.
- **Channels:** Reminders, Habits and routines, Focus. Quiet hours use a second, silent channel, because the sound of a channel cannot be changed later.
- **Asked count** is saved by us. `shouldShowRequestPermissionRationale()` is false both before the first question and after the last one.
- No full-screen alarm. That is for alarm and call apps.

**The 4 checks**
| Check | Good | Not good |
|---|---|---|
| Notifications | On | Off |
| Exact time | On | Off |
| Do Not Disturb | Off | On, it mutes them |
| Battery | No limit | Limits this app |

## 11. Done when
- [ ] Tested on real phones of at least three brands, with the screen off for an hour.
- [ ] After a restart, an app update, a new time zone and a changed clock the next reminder still comes.
- [ ] Moving, finishing or deleting a task changes its alarm in the same moment.
- [ ] Every button of a notification works while the app is closed, and Undo too.
- [ ] No crash when the exact alarm permission is taken away while the app runs.
- [ ] Permission is asked at most twice in the life of the app.
- [ ] The page never says "on time" if one of the 4 checks fails.

## 12. Not in this version
Reminders by place, reminders that repeat until done, a sound for each task.
