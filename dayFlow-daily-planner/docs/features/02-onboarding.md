# 02 · Onboarding: "Your first day"

**In one line:** the user builds their real first day, the app breaks it with a test call, and one tap on Replan repairs it.
**Question it answers:** "What will this do for me?" The user runs the biggest feature of the app in the first minute.

There is no form, no slide show, no permission and no account.

## 1. Where it starts and ends
From Privacy (01), only once. Ends in Today (03) with the hours and tasks the user picked. Skip ends in Today with 9:00 AM to 6:00 PM and Lunch.

## 2. Screens
| Screen | Board | State |
|---|---|---|
| Messy day | `FirstDay.dc.html` | the component itself |
| Tidy day | `FirstDay-Tidy.dc.html` | `tidy` of `FirstDay` |
| Your hours | `FirstDay-Hours.dc.html` | `hours` of `FirstDay` |
| Add tasks | `FirstDay-Add.dc.html` | `add` of `FirstDay` |
| Surprise | `FirstDay-Surprise.dc.html` | `surprise` of `FirstDay` |
| Sorted | `FirstDay-Sorted.dc.html` | `sorted` of `FirstDay` |
| Night hours | `FirstDay-Night.dc.html` | `night` of `FirstDay` |
| Nothing added yet | `FirstDay-Empty.dc.html` | `empty` of `FirstDay` |
| Your own task | `FirstDay-Own.dc.html` | `own` of `FirstDay` |
| Full day | `FirstDay-Full.dc.html` | `full` of `FirstDay` |

Every text, icon, color and size on them: `../screens/02-onboarding.md`.

## 3. Layout
All steps are **one screen**. Only the texts, the button and the places of the blocks change.
1. Top row: Back (from step 3 on), Skip on the right (until "Then this happens").
2. Headline and one line below it.
3. The day column, the biggest part. Hours on the left (24 from the edge), blocks 258 wide from x = 92. Height is real time here: a task of 1 h is twice as high as one of 30 m.
4. Step 4 only: chips, wrapping into rows. The column gets 48 smaller for each row.
5. The main button at the bottom.

Colors: tasks primaryContainer, Lunch surfaceContainerHighest, calls and appointments tertiaryContainer. In step 1 corners are 20 and blocks are tilted up to 7 degrees. From step 2 corners are 12.

## 4. Step by step

| # | Headline | Line below | Button | What the user can do |
|---|---|---|---|---|
| 1 | Days get messy. | Calls run over. Things pile up. | Tidy it up | Look at 6 scattered blocks: Gym, Team call, Report, Lunch, Groceries, Dentist |
| 2 | That's the idea. | Your day changes. Your plan keeps up. | Try it with my day | The same blocks slide into a column from 9 AM, with hours and lengths |
| 3 | When is your day? | Drag the edges to change it. | Continue | Drag the two ends. The total is in the middle ("9 h"). Chip "Night shift" |
| 4 | What's on today? | 5 h still free | Continue | Tap chips. Each task drops into the first free place. Lunch is already in |
| 5 | Then this happens. | A call lands on Report. | Replan | "Surprise call", 1 h, lies on top of a task, a little tilted. The hit task turns into an outline |
| 6 | Sorted. | 1 task moved. The call was only a test. | Open my day | The hit task is in a new place with "was 9:30 AM". A second button, Undo, shows step 5 again |

**The line in step 4 changes:** "Pick a few. Each one finds its own time." (no task picked) · "5 h still free" · "That's a full day." · "Fix the bike won't fit, so it waits for tomorrow."

**The line in step 6:** "1 task moved" or "2 tasks moved", and, if one did not fit any more, "…, Report waits for tomorrow", then always "The call was only a test."

**Chips in step 4:** Lunch 1 h (on), Emails 30 m, Gym 1 h, Groceries 45 m, Report 1 h 30 m, and "Add your own" first.

## 5. Every tap
| Tap | Result |
|---|---|
| Skip (on every step until "Then this happens") | Today, 9 AM to 6 PM with Lunch |
| Tidy it up, Try it with my day, Continue, Replan | The next step |
| The edges of the day | Drag, in steps of 15 m |
| Night shift | 10 PM to 6 AM, tap again for the day |
| A task | Goes into the day, tap again to take it out |
| Add your own | Sheet: name, length, Add |
| Sorted: Undo | Shows the problem again |
| Open my day | Today, and onboarding never comes back |

Back, sheets and dialogs follow `../INTERACTIONS.md` §2 and §3 unless it is written here.

## 6. Logic
- **Hours:** steps of 15 m, at least 4 h, at most a day of 19 h (5:00 AM to midnight). Night shift switches to a view from 5:00 PM to noon with 10:00 PM to 6:00 AM.
- **Lunch:** 1:00 PM if the day covers noon to 2:00 PM. Otherwise in the middle of the hours, rounded to 30 m.
- **Placing:** in the order of the taps, each task into the first gap that holds it completely. It is the gap finder of `../LOGIC.md` §5, with "now" at the start of the day.
- **A task without room** stays selected, its chip gets the icon `event_upcoming`, and it is planned for the next work day.
- **The surprise call:** 1 h, on the second task of the day (or the first, if there is only one), never past the end of the day.
- **Sorted:** tasks under the call move to the first gap after the call, then to any gap, then to tomorrow. It is the real Replan with one fixed block added.

## 7. Conditions
| When | What happens |
|---|---|
| The day is shorter than 4 hours | The end stops there |
| Night shift | "Night shift" chip: 10 PM to 6 AM, the column runs from evening to noon |
| The user cannot drag | Each end is a slider: moves by 15 m with a keyboard or TalkBack |
| No task picked | Continue is off |
| A task does not fit | Calendar icon on the chip, and "waits for tomorrow" appears at the top. Nothing is lost |
| The day is longer than 10 hours | The column shows the first part, with "Open until 10:00 PM" below |
| Own task | "Add your own" opens a bottom sheet: name and length. At most 3 in onboarding, the rest in Today |
| Many chips | A new row is added and the day card gets that much smaller |
| Long name | Shortened with "…" |
| Skip | Today with 9 AM to 6 PM and Lunch |
| Animations are off | Blocks go straight to their new places |

## 8. Data
Until the last button everything is only in memory (`SavedStateHandle`). "Open my day" writes in one transaction: the hours as mode Same, the break Lunch if it is on, and the tasks as FIND with the times from step 4, **not** the times after the test call. The test call is never saved. "Onboarding finished" is set last.

If the first start is in the afternoon, the tasks are planned from now on, and what no longer fits goes to the next work day ◆.

## 9. Android and Compose notes
- One Compose screen, no `AnimatedContent`: animate the offset, size and rotation of the blocks.
- The test call is only in memory. Never write it to the database. On "Open my day", save the user's tasks at their original times.
- Onboarding and the real Replan use the same engine.
- Save state after every step (`SavedStateHandle`), so it opens at the same place if the process is killed.
- No notification permission here.

**Where the old setup questions went**
| Before | Now |
|---|---|
| Breaks screen | Lunch is a block, tap to remove it. More breaks are in Settings |
| Work days | In Settings. Ask the first time a task is added on a weekend |
| Default task length | In Settings |
| Calendar permission | Not in onboarding. On Today, when the user wants to see events |

## 10. Done when
- [ ] From the first screen to Today it takes 6 buttons and one tapped task, without any typing.
- [ ] Blocks move, they never blink. With animations off they jump to the right place.
- [ ] Both ends of the day can be changed with TalkBack and with a keyboard in steps of 15 m.
- [ ] The call is not in the database, in no case, also when the app is killed on step 5.
- [ ] The process is killed on every step, and the app opens on the same step.
- [ ] Skip on every step leads to a working Today.

## 11. Not in this version
A question about goals or work, a login, a language choice, a question about notifications or the calendar.
