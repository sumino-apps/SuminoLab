# 11 · Task editor: "See where it lands"

**In one line:** the form shows at the top where the task will sit in the day, and the block moves while the user types.
**Question it answers:** "When will I do this, and does it fit?"

## 1. Where it starts and ends
Edit and More details in Today, Calendar and Tasks, "Add something new" in Plan your week, and from outside: widget +, shortcut, tile, text shared from another app. It closes back to where the user came from. The message with Undo is shown there. From outside it closes the app again.

## 2. Screens
| Screen | Board | State |
|---|---|---|
| New task | `TaskEdit.dc.html` | the component itself |
| Time from text | `TaskEdit-Typed.dc.html` | `typed` of `TaskEdit` |
| Set time, overlap | `TaskEdit-Clash.dc.html` | `clash` of `TaskEdit` |
| Waits for a time | `TaskEdit-Wait.dc.html` | `wait` of `TaskEdit` |
| Edit task | `TaskEdit-Edit.dc.html` | `edit` of `TaskEdit` |
| More details | `TaskEdit-More.dc.html` | `more` of `TaskEdit` |
| Steps and notes | `TaskEdit-Steps.dc.html` | `steps` of `TaskEdit` |
| Length | `TaskEdit-Length.dc.html` | `length` of `TaskEdit` |
| Due date | `TaskEdit-Due.dc.html` | `due` of `TaskEdit` |
| Pick a date | `TaskEdit-Date.dc.html` | `date` of `TaskEdit` |
| Repeat weekly | `TaskEdit-Repeat.dc.html` | `repeat` of `TaskEdit` |
| Repeat after done | `TaskEdit-After.dc.html` | `after` of `TaskEdit` |
| Reminder | `TaskEdit-Reminder.dc.html` | `reminder` of `TaskEdit` |
| Start time | `TaskEdit-Time.dc.html` | `time` of `TaskEdit` |
| Runs by itself | `TaskEdit-RunsItself.dc.html` | `selfrun` of `TaskEdit` |
| Discard | `TaskEdit-Discard.dc.html` | `leave` of `TaskEdit` |
| Delete repeating | `TaskEdit-Delete.dc.html` | `remove` of `TaskEdit` |
| Project | `TaskEdit-Project.dc.html` | `proj` of `TaskEdit` |
| Tags | `TaskEdit-Tags.dc.html` | `tags` of `TaskEdit` |
| Phone number in the notes | `TaskEdit-Call.dc.html` | `act` of `TaskEdit` |

Every text, icon, color and size on them: `../screens/11-task-editor.md`.

## 3. Layout, top to bottom
1. TopBar: X, "New task" or "Edit task", microphone (new) or bin (edit).
2. Name, large (28/36), grows over several lines. Hint "What do you need to do?".
3. Only if something was understood: "From your text: Tomorrow · 5:00 PM · 15 m" with Undo.
4. Segments: Find a time · Set time · Wait.
5. **The place card:** the day and "1 h 20 m free after", the block before, the task itself in primary, the block after. For Set time also "Change day" and "Change time", and a line if something is wrong.
6. Length: 15 m, 30 m, 1 h, Other.
7. Rows with values: Due date, Repeat, Reminder.
8. "More details" opens: Priority, Energy, Project, Tags, Hours, Runs by itself, Good until, Photo or file, Steps, Notes.
9. Bottom: Add or Save.

A value that was set is in primary, a default is in onSurfaceVariant.

## 4. Three ways
| Mode | What |
|---|---|
| Find a time | The app finds the first free gap. Default |
| Set time | The user picks the day and time. The task is fixed and Replan does not move it |
| Wait | Without a time, in Tasks > Waiting |

## 5. Step by step
- **Fast:** type "Call mom tomorrow 5pm 15m" → the card shows tomorrow, 5:00 PM → Add → "Planned tomorrow at 5:00 PM", Undo.
- **Let the app find it:** type a name, pick a length → the card shows the first gap → Add.
- **A fixed time:** Set time → Change time → "Over Doctor visit, 2:00 PM – 3:00 PM" → OK anyway, or "Use 5:00 PM".
- **Every Tuesday and Friday:** Repeat → Every week → tap the days → Done.
- **Laundry:** length 1 h → Runs by itself → 5 m hands-on → other tasks can go in the remaining 55 m.

## 6. Every tap
| Tap | Result |
|---|---|
| Name | Understands dates, times, #project. Undo takes that back |
| Microphone (new task only) | Android's voice input |
| Find a time, Set time, Wait | Changes how it is placed |
| Change day, Change time | Sheet, time dialog |
| Use 5:00 PM | Takes the free time |
| Length: Other | Sheet with a stepper |
| Due date, Priority, Energy, Project, Runs by itself, Good until | Sheet, one tap |
| Repeat, Reminder, Tags | Sheet with Done |
| Photo or file | Sheet, then Android's picker |
| Add / Save | Back to where the user came from. A new task says "Planned tomorrow at 5:00 PM", with Undo |
| Bin | Deletes at once, goes back, and shows Undo. A repeating task asks which ones |
| X | Back. With changes: dialog |

Back, sheets and dialogs follow `../INTERACTIONS.md` §2 and §3 unless it is written here.

## 7. Understanding text
"Call mom tomorrow 5pm 15m" → Tomorrow, 5:00 PM, 15 m. The name is saved as "Call mom". "Undo" keeps the full text as the name.

| Type | Meaning |
|---|---|
| today, tomorrow, friday, on fri | Day |
| 5pm, 5:30 pm, at 17:30 | Time. If there is no day and the time has passed, tomorrow |
| 15m, 1h 30m, for 45 min | Length, 5 m to 8 h |
| by friday, due fri | Due date |
| every day, every weekday, every monday | Repeat |
| #work, #home | Project |
| #phone, #any-other-word | Tag. A new one is made if it does not exist yet |

In "Buy sun cream", "sun" is not a day. Short names count only after "on", before a number, or at the end.

**How it works:** parts are looked for in this order, and each part that is found is cut out of the text: project, tags, repeat, due date, day, time, length. What is left is the name.

| Rule | Example |
|---|---|
| If nothing would be left as a name, the text is not touched | "tomorrow 5pm" stays the name |
| Unknown #word → tag. #work, #home, #study → project, if a project has that name | "#home" → project Home |
| Weekday names mean the next one, never today | On Tuesday, "tue" is next week |
| Short weekday names count only after "on", before a number, or at the end | "Buy sun cream" has no day |
| A time needs am, pm, or "at 17:30" | "Room 12" has no time |
| A time without a day: today, or tomorrow if it has passed | At 10:40, "9am" → tomorrow |
| A length outside 5 m to 8 h is ignored | "2 m" stays in the name |
| What the user set by hand is never changed by the text | |
| Undo next to "From your text" keeps the full text as the name | |

## 8. The other fields

| Field | Choices | Rule |
|---|---|---|
| Due date | None, Today, Tomorrow, in 3 days, Pick a date | Shows "Last day it still fits: Wed, Dec 30": the last date up to the due date that still has a gap of this length. "No gap left before it" if there is none |
| Repeat | Never, every day, every week (weekdays), every 2 weeks, every month, after I finish it (1 to 365 days). Ends: never or a date | See §9 |
| Reminder | Off, at the start, 5, 10, 30 m before · switch "Say it out loud" | The first one ever asks for the permission. Before that new tasks are off, after it they start with the setting "When" (10 m before). File 15 |
| Priority | High, Medium, Low | Order in Replan and Find times |
| Energy | Low "Easy, even when you are tired", Normal, High "Needs your best hours" | Up next, `../LOGIC.md` §13 |
| Project, Tags | List, and a field for a new one | |
| Hours | Work hours "9:00 AM – 6:00 PM", Personal hours "Before and after work" | `../LOGIC.md` §4 |
| Runs by itself | No, 5, 10, 15 m hands-on "Then 55 m on its own" | Only choices shorter than the length |
| Good until | Always, or a date | After it: Archive |
| Photo or file | Take a photo, choose a photo, choose a file, remove all | |
| Steps | One line each, circle, × | Finishing all steps does not finish the task ◆ |
| Notes | Free text | A number, address or link becomes a button |

## 9. Logic
- **Find a time** shows the first free place in the next 60 days. If the text or the user named a day: on that day, or the next one that has room. When editing, the task keeps its time as long as it is still free.
- **Set time** is fixed: Replan never moves it. It may overlap something, or be outside the hours or in the past. The card says which: "Over Lunch." / "Outside your hours." / "That time has passed." and offers the next free time.
- **Free after** = free time of that day minus this task.
- **Repeat, how the next one is made:** there is one open copy at a time. When it is done (or its day is over), the next one is made from the rule: the next matching date after the date of this one, but never in the past. "After I finish it" counts from the day it was done. It keeps length, project, tags, reminder, steps (open again) and, for Set time, the time. A FIND copy gets the first gap on that date. No copy after the end date.
- **Every month:** the same day of the month. If the month is shorter: its last day ◆.
- **Delete a repeating task:** "Only this one" makes the next one at once. "This and all later ones" ends the rule. Finished ones stay in Done.
- **Edit a repeating task** changes this one and all later ones ◆.
- **Runs by itself:** the block takes only the hands-on time in the plan, and says "5 m hands-on · runs until 11:40 AM". ◆ At the end of the full time comes one quiet notification with the name of the task.

## 10. Conditions
| When | What happens |
|---|---|
| The name is empty | Add is off |
| Set time is on top of something else | "Over Lunch." and "Use 5:00 PM". It can still be saved |
| The time has passed, or is outside working hours | It says so right there |
| Little room before the due date | "Last day it still fits: Wed", or "No gap left before it" |
| Runs by itself | Only the hands-on time takes up the day. "runs until 11:40 AM" |
| Repeat: After I finish it | Counts from the day it was done |
| Repeat ends | Never, or a date. No new task is made after that day |
| Good until | The task leaves the list by itself after that day |
| Something was typed and the user closes | "Discard this task?" |
| Delete | At once, with Undo on the page the user goes back to |
| Delete a repeating task | It asks: Only this one, or This and all later ones |

### Projects, tags and buttons
| When | What happens |
|---|---|
| Project | The list, and a field for a new one right below |
| Tags | Any number. A field for a new one. Spaces become a hyphen |
| Notes or name with a phone number, an address or a link | "The task gets a button: Call 303-555-0142". Only the first one that is found: number, link, address |
| An email address | No button, so nothing is mistaken for a link |

## 11. Data
**Writes:** `Task` with steps, tags, attachments and repeat rule, in one transaction. New projects and tags are saved with the task, not before.

## 12. Android and Compose notes
- The text parser is one pure Kotlin function with unit tests. English only in V1. Keep it off in other languages, that is better than getting it wrong.
- Parse on every key, with a 100 ms debounce. Text does not change anything the user set by hand.
- Mic: the phone's `RecognizerIntent`, so the app needs no microphone permission. Hide the icon if it is missing.
- Photo: Photo Picker. File: SAF. Neither needs a permission. Copy the file into the app's folder, do not keep a link.
- The draft is in `SavedStateHandle`. The back button also shows the Discard dialog (`PredictiveBackHandler`).
- The next repeating task is made when this one is done, not a year ahead.

## 13. Done when
- [ ] The parser passes every row of §7, and 2,000 random texts without losing a word.
- [ ] The card and the saved task always show the same time.
- [ ] Rotating the text size to 200% keeps Add visible above the keyboard.
- [ ] X without changes closes at once, with changes it asks.
- [ ] Repeat is right for weekdays, the 31st, February, and the change of the clocks.
- [ ] Photos can be added without any permission.
- [ ] In a phone language other than English no text is changed.

## 14. Not in this version
A start and an end instead of a length, several reminders, a place with a map, templates for tasks, a rule such as "the second Tuesday of the month", reading texts in other languages.
