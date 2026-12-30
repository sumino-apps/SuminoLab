# 04 · Morning and evening: "One look, one tap"

**In one line:** in the morning one page says if today works, in the evening everything that is left already has a new time.
**Question it answers:** morning "Does today work?", evening "What happens to what is left?"

## 1. Where it starts and ends
Opens only from its notification. It never opens by itself and is not in any menu. Ends in Today, except "Pick tasks", which opens Tasks. Times and switches: here (icon `tune`) and in Settings > Morning and evening. Both show the same sheet and the same values.

## 2. Screens
| Screen | Board | State |
|---|---|---|
| Morning notification | `DayCheckNote.dc.html` | the component itself |
| Evening notification | `DayCheckNote-Evening.dc.html` | `pm` of `DayCheckNote` |
| After Move them | `DayCheckNote-Moved.dc.html` | `moved` of `DayCheckNote` |
| Morning | `DayCheck.dc.html` | the component itself |
| Morning, too full | `DayCheck-Full.dc.html` | `full` of `DayCheck` |
| Morning, nothing planned | `DayCheck-Free.dc.html` | `free` of `DayCheck` |
| Evening | `DayCheck-Evening.dc.html` | `pm` of `DayCheck` |
| Change one task | `DayCheck-Change.dc.html` | `change` of `DayCheck` |
| Tomorrow is ready | `DayCheck-Ready.dc.html` | `ready` of `DayCheck` |
| Evening, all done | `DayCheck-AllDone.dc.html` | `all` of `DayCheck` |
| Options | `DayCheck-Options.dc.html` | `opt` of `DayCheck` |

Every text, icon, color and size on them: `../screens/04-morning-and-evening.md`.

## 3. Layout
**Morning:** TopBar "Good morning" with `tune`. Headline "Today fits", line "6 tasks, 2 h free." If it does not fit: "Today is too full" with the pill "2 tasks don't fit" instead of the line. Then "How is your energy?" with Low, Normal, High and one line that explains the choice. Then the day in small: one column, start times on the left, blocks with 0.6 dp for each minute (at least 20 high), free time as a gap half as large. Tasks without a time are last, as outlines "45 m · no time yet". Bottom: one button, or two if it is too full.

**Evening:** TopBar "Good evening" with X while something is still open. Headline "4 of 6 done", line "We found new times for the rest." Section "Left from today": one card for each open task with its new time, "Tomorrow, 11:30 AM · 45 m". Section "Tomorrow" with the free time and the coming day, where moved tasks say "New". Bottom: "Move 2 tasks".

## 4. Step by step
**Morning:** notification "Today fits, 2 h free" → See the day → look → maybe one tap on energy → Start the day.
**Morning, too full:** → Make it fit → Today with the open preview → Apply. Or Leave it → Today as it is.
**Evening, without opening the app:** "2 tasks are left. There is room for both tomorrow." → Move them → the notification changes to "2 tasks moved to tomorrow", with Undo and Take a look.
**Evening on the page:** Take a look → tap a task only if its new time is wrong → Move 2 tasks → "Tomorrow is ready. First is Weekly standup at 9:00 AM." → Good night.

| State | Headline | Line | Button |
|---|---|---|---|
| Morning, fits | Today fits | 6 tasks, 2 h free. | Start the day |
| Morning, too full | Today is too full | (pill) 2 tasks don't fit | Leave it · Make it fit |
| Morning, no tasks | No tasks yet | 6 h 30 m free. | Pick tasks |
| Evening | 4 of 6 done | We found new times for the rest. | Move 2 tasks |
| Evening, nothing could be placed | 4 of 6 done | The rest waits for a time. | Save |
| Evening, moved | Tomorrow is ready | First is Weekly standup at 9:00 AM. | Good night |
| Evening, all done | All done today | Nothing is left. Enjoy your evening. | Good night |

## 5. Every tap
| Tap | Result |
|---|---|
| Energy | One tap, only shown when there are tasks |
| Start the day | Today |
| Too full: Leave it / Make it fit | Today as it is / the new plan |
| No tasks: Pick tasks / X | Tasks / Today |
| Evening: a task | Sheet: tomorrow, Waiting, It is done. One tap |
| Move 2 tasks | "Tomorrow is ready", with Undo |
| Evening: X | Today. Nothing is moved |
| Good night | Today |
| Settings icon | Sheet: both notifications and their times. The same as in Settings |

Back, sheets and dialogs follow `../INTERACTIONS.md` §2 and §3 unless it is written here.

## 6. Logic
- **Morning** uses the headline of `../LOGIC.md` §6 for the whole day, from the start of the window. Energy is the same value as in Today.
- **Evening:** every open task of today, in the order of the day, gets the first gap on the next date with a window that is long enough. No gap there: Waiting. The user can set each one to tomorrow, Waiting or done.
- "4 of 6 done" counts tasks only, no events, no breaks, no small jobs one by one.
- "Move" writes everything in one transaction, with cause EVENING, and does not count as a Replan move.

## 7. Conditions: morning
| When | What happens |
|---|---|
| The day fits | "Today fits", number of tasks and free time. "Start the day" opens Today |
| It does not fit | "Today is too full", and the tasks without a time are listed last. "Make it fit" opens the Replan preview, "Leave it" opens Today |
| No tasks | "No tasks yet" with the free time. "Pick tasks" opens Tasks |
| Something was left yesterday and the evening was skipped | It is among the tasks without a time. Nothing is ever lost |
| Energy | Changes only what comes up next, as in Today. The plan stays |
| Day off, vacation | No notification |

## 8. Conditions: evening
| When | What happens |
|---|---|
| Tasks are left | Each has the first free place tomorrow that is long enough. "Move 2 tasks" does it, with Undo |
| A time is wrong | Tap the task: tomorrow, Waiting, or "It is done" |
| Tomorrow has no room | The task goes to Waiting, and the row says so |
| Tomorrow is a day off | The next day with work hours is used, and its name is shown instead of "Tomorrow" |
| A focus timer is running | The notification waits until it ends |
| All done | "All done today", and what is on for tomorrow |
| The evening is ignored | Nothing moves by itself. The morning shows it |
| Both notifications are turned off | Nothing is lost: Today shows the same plan, and Replan moves what is left |

## 9. The notifications
| When | What happens |
|---|---|
| Notifications are not allowed | The switch asks for the permission first, as in Reminders |
| Morning with my alarm | It comes at the time of the next alarm of the phone. No alarm before noon: at the set time |
| Quiet hours | A time inside quiet hours still works, because the user chose it. It makes no sound |
| "Move them" | Moves them without opening the app, and the notification says so, with Undo |

| Notification | Title | Text | Buttons |
|---|---|---|---|
| Morning, fits | Today fits, 2 h free | First is Reply to emails at 9:00 AM. | See the day |
| Morning, too full ◆ | 2 tasks don't fit today | The app can find new times. | See the day |
| Morning, no tasks ◆ | Nothing planned yet | 6 h 30 m free today. | See the day |
| Evening | 2 tasks are left | There is room for both tomorrow. | Move them · Take a look |
| After Move them | 2 tasks moved to tomorrow | First tomorrow is Weekly standup at 9:00 AM. | Undo · Take a look |
| Evening, all done | No notification ◆ | | |

## 10. Data
**Reads:** the day, the next day with a window, energy, the two times and switches, the next alarm of the phone.
**Writes:** energy, the moves, the settings.

## 11. Android and Compose notes
- The same pure function as Replan finds the new times, so the page and the notification always agree.
- Alarm: `setWindow()` with 10 minutes. It does not need the exact alarm permission.
- Alarm of the phone: `AlarmManager.getNextAlarmClock()`, and the broadcast `ACTION_NEXT_ALARM_CLOCK_CHANGED`. Some clock apps do not tell Android about their alarms. Then the set time is used.
- One notification channel, "Morning and evening", so it can also be muted in Android.

## 12. Done when
- [ ] Moving from the notification and moving on the page give the same times.
- [ ] Undo in the notification works while the app is closed.
- [ ] No notification on days off, and none if there is nothing to say in the evening.
- [ ] With "Morning with my alarm" it comes at the alarm, without one at the set time.
- [ ] The page is right if it is opened an hour after the notification.

## 13. Not in this version
Notes about the day, a mood question, weekly review steps, a score.
