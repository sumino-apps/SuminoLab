# 05 · Focus: "The task is the timer"

**In one line:** the block of the task opens up, fills the screen, and empties from the top while time passes.
**Question it answers:** "How long do I still have, and what comes after?"

There is no ring, no seconds and no setup before the start.

## 1. Where it starts and ends
| Opens from | Shows |
|---|---|
| Today > ⋮ > Focus, widget, shortcut | "What's next?" |
| Today > ▶ on the Up next card | Starts in Today, without opening Focus |
| Today > the Up next card, while something runs | The running timer |
| The notification | The running timer |

The arrow goes back. While a timer runs, the icon is a chevron down, because the timer goes on. After Done: Back to Today.

## 2. Screens
| Screen | Board | State |
|---|---|---|
| Pick a task | `FocusTime.dc.html` | the component itself |
| Focus, started in Today | `FocusTime-FromToday.dc.html` | `today` of `FocusTime` |
| Task running | `FocusTime-Running.dc.html` | `run` of `FocusTime` |
| Paused | `FocusTime-Paused.dc.html` | `paused` of `FocusTime` |
| Time went over | `FocusTime-Over.dc.html` | `over` of `FocusTime` |
| Done | `FocusTime-Done.dc.html` | `done` of `FocusTime` |
| With breaks | `FocusTime-Breaks.dc.html` | `breaks` of `FocusTime` |
| Break | `FocusTime-Rest.dc.html` | `rest` of `FocusTime` |
| Break is over | `FocusTime-Ready.dc.html` | `ready` of `FocusTime` |
| Stop early | `FocusTime-Stop.dc.html` | `stop` of `FocusTime` |
| Took longer | `FocusTime-Longer.dc.html` | `long` of `FocusTime` |
| Runs into Lunch | `FocusTime-Late.dc.html` | `late` of `FocusTime` |
| Just a timer, no end | `FocusTime-NoEnd.dc.html` | `open` of `FocusTime` |
| Options | `FocusTime-Options.dc.html` | `opt` of `FocusTime` |
| Quiet phone | `FocusTime-Quiet.dc.html` | `dnd` of `FocusTime` |
| Focus goal | `FocusTime-Goal.dc.html` | `goal` of `FocusTime` |
| Notification | `FocusNote.dc.html` | the component itself |
| Time is up | `FocusNote-Up.dc.html` | `up` of `FocusNote` |
| Break is over, alert | `FocusNote-Rest.dc.html` | `rest` of `FocusNote` |

Every text, icon, color and size on them: `../screens/05-focus.md`.

In the design one second is one minute, and time only runs after a tap. In the app it is real time.

## 3. Layout
**What's next?** Headline, a text button "58 m of focus today. Your goal is 2 h." with a thin bar below it (only with a goal). "Today": the open tasks of today with time, length and ▶. "Just a timer": chips 15 m, 25 m, 50 m, No end. "Done today" with planned and real time, and a link to Insights.

**Running.** Name of the task, the time left in displayMedium, "Ends 12:45 PM, 15 m before Lunch", button "+5 m" on the right. Then the block, about 430 high, from the start to the planned end:
- done time at the top: outline only, "38 m done" with a check
- time left below it: primaryContainer, "52 m left"
- a line in primary between them, the clock time of now on the left, start and end time at the edges
- breaks cut the block into pieces: grey, with `coffee`, "5 m break"
- over time: a strip of 40 in tertiaryContainer under the block, "3 m over"
- runs into the next event or break: that part of the block is grey and has the name of what comes next, and the pill "15 m into Lunch" is next to the end time

Below the block: the next event or break as one row. Bottom: Pause and Done.

**Done.** Headline "Done in 1 h 22 m", line "8 m less than planned. Lunch is in 23 m." Then at most one suggestion about the length, at most one task that still fits, and "Next" with up to two rows. Bottom: Undo and Back to Today.

## 4. The states of a timer

| State | Headline | Line | Buttons |
|---|---|---|---|
| Running | 52 m left | Ends 12:45 PM, 15 m before Lunch | Pause · Done, and +5 m |
| Running, time is up | Time is up, then 3 m over | Planned 1 h 30 m. Lunch is in 12 m. | Pause · Done, and +5 m |
| Running, no end | 13 m | No end set. Lunch is at 1:00 PM. | Pause · Done |
| Paused | 52 m left | Ends 12:52 PM if you go on now. | Stop · Go on |
| Break | 3 m break | Ends 1:00 PM, right before Lunch | 5 m more · Go on now |
| Break is over | Break is over | Go on now and it ends 1:01 PM. | 5 m more · Go on |
| Done | Done in 1 h 22 m | 8 m less than planned. Lunch is in 23 m. | Undo · Back to Today |

**The line after the end time:** "…, 15 m before Lunch" · "…, right before Lunch" · "…, 15 m into Lunch" (then as the pill) · "…, during Lunch". The next event or break counts, never a task, because tasks can move.

```text
Start → Running ⇄ Paused → Stop here
Running → Break → Break is over → Running
Running → (time is up, keeps counting) → Done
any → Done → Undo → the same state as before
```

## 5. Every tap
| Tap | Result |
|---|---|
| A task, or 15 m, 25 m, 50 m, No end | It runs. Another one that was running is stopped, and its time is saved |
| The goal | Sheet: hours a day, or off |
| Insights | Insights |
| Options | Sheet: breaks, Quiet phone, sound, screen. Quiet phone explains first, then opens Android's settings |
| Chevron | Back, and it keeps running. Today shows it as "Now" |
| +5 m, Pause, Go on | At once |
| Stop (while paused) | Sheet: where the rest goes. Keep going or Stop here |
| Done | "Done in 1 h 22 m". Undo puts the timer back |
| Keep / Plan 1 h 20 m | Answers the suggestion, and the card is gone |
| A task under "Fits before Lunch" | Starts it |
| Back to Today | Today |

Back, sheets and dialogs follow `../INTERACTIONS.md` §2 and §3 unless it is written here.

## 6. Logic
Everything on the screen is worked out from saved facts, nothing is counted in the background.

- **Worked minutes** = now − started − all paused time − all break time.
- **Time left** = target length − worked. Target length = planned + every "+5 m".
- **+5 m when it is already over:** target = worked + 5, so there are 5 minutes from now.
- **Breaks:** after every 25 or 50 worked minutes, counted from the start or from the moment breaks were switched on. No break if less than 10 minutes would be left after it. A break ends by itself, then the state is "Break is over" and it waits for the user. Work never starts by itself.
- **Ends at** = now + time left + all breaks that are still to come + the rest of the running break. While paused it moves with the clock.
- **Stop here** saves the worked time. "Where does the rest go?" offers: the first gap today after the next event or break, the first gap on the next date, Waiting, "Nothing is left". The rest is rounded up to 5 m, at least 5. If something is left, the task stays open with the new length.
- **Done** sets the task to done with its real time and adds the time to today's focus.
- **The suggestion** "Reports usually take you 1 h 20 m": from the last 3 timed runs of tasks with the same name ◆ (small letters, numbers removed), average rounded to 5 m, and at least 10 m away from the plan. It is asked once for each name. "Plan 1 h 20 m" sets the length for the next tasks with this name. "Keep" never asks again.
- **"Fits before Lunch":** one open task that is shorter than the time until the next event or break. First one from earlier today that was not done, then from Waiting.
- **Another task is started:** the running one is stopped, its time is saved, and it stays open in the day.
- **The goal** counts all worked minutes of today, timers without a task too. No message when it is missed or reached.

## 7. Conditions
| When | What happens |
|---|---|
| Start is tapped | The timer runs right away with the length of the task. No setup |
| +5 m | The task gets longer. The end time and the block change at once |
| It would run into an event or break | A small pill says "15 m into Lunch", and that part of the block turns grey. It is not blocked |
| The time is up | "Time is up", one alert, and it counts on: "3 m over" |
| +5 m when it is over | 5 m from now, not from the old end |
| Pause | Paused time is not counted. The end time moves: "Ends 12:52 PM if you go on now" |
| Paused for more than 15 m | One quiet notification. Never a second one |
| Breaks are switched on while it runs | Counted from now. No breaks are added to the past |
| The last piece would be under 10 m | No break before it |
| A break is over | One alert, then it waits. It never goes on by itself |
| Stop, before the time is up | "Where does the rest go?": the next free time today, tomorrow, Waiting, or nothing is left. The time so far is saved |
| Nothing is free today | That row is not shown |
| Done | The task is done with its real time. Undo puts the timer back as it was |
| A kind of task took 10 m more or less than its plan, 3 times | "Reports usually take you 1 h 20 m". Keep, or plan that next time. Asked once |
| A small task fits before the next event | One suggestion. Never a list |
| No end | Counts up. The block is the time until the next event |
| Quiet phone, the first time | Explained first, then Android's settings. If the answer is no, everything else works |
| No goal | The bar is hidden |
| Another task is started | The first one stops, and its time is saved |
| The phone restarts, or the app is closed | The time is worked out from the saved start, so nothing is lost |

## 8. The notification
| Moment | Title | Text | Buttons |
|---|---|---|---|
| Running | 52 m left (Android counts down) | Write project report, ends 12:45 PM | Pause · +5 m · Done |
| Paused | Paused, 52 m left | Write project report | Go on · Done |
| Time is up (alert) | Time is up | Write project report. Lunch is in 15 m. | Done · +5 m |
| Break | 5 m break | Write project report goes on at 12:20 PM | Go on |
| Break is over (alert) | Break is over | Write project report, 40 m left | Go on · 5 m more |
| After Done | Write project report done | The time is saved. | Undo |

A tap on the text opens the timer. The buttons work without opening the app.

## 9. Data
**Reads:** open tasks of today, events and breaks, sessions of today, earlier real times.
**Writes:** `FocusSession`, status and real length of the task, a new place for the rest, `LearnedLength`, the focus settings.

## 10. Android and Compose notes
- **Do not count seconds in the app.** Save `startedAt`, `pausedTotal`, `plannedLength` and `breaks` in Room. Time left is worked out from these. This survives a restart and a closed app.
- **State:** one `FocusSession` in a repository, shown by the screen, Today, the widget and the notification. Update the screen once a minute.
- **The block:** a pure function `(session, now) -> List<Piece>`, drawn with one `Layout`. The canvas demo was checked with 3,000 random sessions: the shown end time was always right.
- **Notification:** ongoing, low importance, `setUsesChronometer(true)` with `setChronometerCountDown(true)` (API 24). Android counts down by itself, so no foreground service is needed. Actions: Pause, +5 m, Done.
- **The alert at the end:** a second channel with sound, and an exact alarm. It needs the exact alarm permission (off by default on Android 14 and up). Without it, use `setWindow()`, and say on the options sheet that the alert can be late.
- **Status bar chip:** on Android 16 and up, ask for a Live Update (`setRequestPromotedOngoing`). Google's rule is an ongoing activity, started by the user, and time-sensitive. A timer fits that, but focus timers are not in Google's examples, so the normal notification must be enough by itself.
- **Quiet phone:** `ACCESS_NOTIFICATION_POLICY`, given on a settings screen. On Android 15 and up use an `AutomaticZenRule`. Always turn it off at Done, Stop, and after a restart.
- **Screen on:** `FLAG_KEEP_SCREEN_ON`, off by default. It costs battery.
- **TalkBack:** the block is one element, "38 of 90 minutes done". The headline is a polite live region, at most every 5 minutes.
- No ads here, also not in V2.

## 11. Done when
- [ ] Kill the app, wait 20 minutes, open it: the time is right. The same after a restart of the phone.
- [ ] The end alert comes with the screen off. Without the exact alarm permission it may be a few minutes late, and the options sheet says so.
- [ ] Today, the widget, the notification and this page show the same minutes.
- [ ] "Ends at" is right with breaks, after +5 m, after a pause and after midnight.
- [ ] Quiet phone is always switched off again: Done, Stop, app killed, phone restarted.
- [ ] Only one timer can run.
- [ ] With TalkBack the headline is not read every minute.

## 12. Not in this version
Sounds or music, a list of apps to block, trees or points, a full-screen clock, statistics here (they are in Insights), naming what "Just a timer" was for, starting the timer inside the widget.
