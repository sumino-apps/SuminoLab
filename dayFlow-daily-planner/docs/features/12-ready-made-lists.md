# 12 · Ready-made lists: "A countdown to the big day"

**In one line:** pick a big thing such as moving, set the date, and every small task gets its own due date.
**Question it answers:** "What do I have to do, and by when?"

## 1. Where it starts and ends
Tasks > ⋮ > Add many tasks > Ready-made lists. After adding, the user stays on the page with all lists. The tasks are in Tasks > Waiting.

## 2. Screens
| Screen | Board | State |
|---|---|---|
| All lists | `ReadyLists.dc.html` | the component itself |
| One list | `ReadyLists-Moving.dc.html` | `one` of `ReadyLists` |
| Pick the date | `ReadyLists-Date.dc.html` | `date` of `ReadyLists` |
| Only some tasks | `ReadyLists-Some.dc.html` | `some` of `ReadyLists` |
| The date is close | `ReadyLists-Soon.dc.html` | `soon` of `ReadyLists` |
| Tax time | `ReadyLists-Tax.dc.html` | `tax` of `ReadyLists` |
| Added | `ReadyLists-Added.dc.html` | `added` of `ReadyLists` |
| Your own list | `ReadyLists-Own.dc.html` | `own` of `ReadyLists` |
| Own list saved | `ReadyLists-Mine.dc.html` | `mine` of `ReadyLists` |
| Your list: edit or delete | `ReadyLists-OwnOptions.dc.html` | `ownOpt` of `ReadyLists` |

Every text, icon, color and size on them: `../screens/12-ready-made-lists.md`.

## 3. Layout
**All lists:** headline "Big things, ready to plan", line "Pick one and set a date. Every task gets its own due date." Eight cards in two columns with icon, name and number of tasks. Fills alternate between primaryContainer and surfaceContainer like a chessboard. Below "Your lists" with your own lists and "Make your own list".

**One list:** TopBar with the name and "Clear all" / "Select all". A small label ("Moving day"), the date as headline, and the button "Change" (the one highlight). Line "14 tasks, 9 h 30 m. 3 should start now." Then groups with the date on the left and "4 weeks before" as a heading, tasks as outlined rows with a checkbox. Tasks that should have started are first, with a "Now" pill and the heading "Start now, these take time". Bottom: "Add 14 tasks".

## 4. The lists

| List | Date is called | Tasks: name (length, days before) |
|---|---|---|
| Moving (`local_shipping`) | Moving day | Compare moving companies (1 h, 56) · Book the movers (30 m, 42) · Book internet for the new place (20 m, 42) · Give notice on your current place (30 m, 30) · Order boxes and tape (15 m, 28) · Set up mail forwarding (15 m, 28) · Move power, gas and water (45 m, 21) · Tell your bank and employer (30 m, 21) · Pack things you rarely use (2 h, 14) · Confirm the movers (10 m, 7) · Refill medicine (15 m, 7) · Pack a first-night bag (30 m, 5) · Pack the kitchen (2 h, 3) · Empty and defrost the freezer (30 m, 2) |
| Tax time (`receipt_long`) | Filing deadline | Collect W-2 and 1099 forms (30 m, 60) · Gather receipts and donations (1 h, 45) · Find last year’s return (15 m, 45) · Pick how you will file (30 m, 40) · Fill in the return (2 h, 21) · Check bank details for the refund (10 m, 14) · File the return (30 m, 10) · Pay what you owe (15 m, 3) · Save a copy (10 m, 0) |
| Trip (`flight`) | You leave | Check passport and ID (10 m, 40) · Book flights (45 m, 35) · Book a place to stay (45 m, 30) · Ask someone to watch the house (10 m, 14) · Tell your bank you are traveling (10 m, 7) · Refill medicine (15 m, 7) · Pack (1 h, 1) · Check in online (10 m, 1) |
| Back to school (`school`) | First day | Fill in school forms (30 m, 28) · Book a checkup (15 m, 28) · Buy supplies (1 h, 14) · Try on clothes and shoes (45 m, 14) · Plan the ride to school (20 m, 7) · Move bedtime earlier (10 m, 7) · Pack the bag (15 m, 1) |
| New job (`badge`) | First day | Send signed papers (20 m, 14) · Set up direct deposit (15 m, 7) · Plan the commute (15 m, 5) · Pick clothes for the week (20 m, 2) · Set your alarm (5 m, 1) · Write down questions (15 m, 1) |
| Holiday hosting (`celebration`) | The day | Send invites (20 m, 28) · Plan the menu (30 m, 14) · Order the big items (20 m, 10) · Shop for groceries (1 h, 3) · Clean the living room (1 h, 2) · Cook what keeps (1 h 30 m, 1) · Set the table (20 m, 0) |
| Spring cleaning (`cleaning_services`) | Done by | Sort clothes (1 h 30 m, 14) · Clean the fridge (45 m, 12) · Wash the windows (1 h, 9) · Clear the garage (2 h, 7) · Drop off donations (30 m, 3) · Change the air filters (15 m, 1) |
| Birthday party (`cake`) | Party day | Pick a place (30 m, 21) · Send invites (20 m, 21) · Order the cake (15 m, 7) · Buy decorations (30 m, 5) · Plan the games (20 m, 3) · Charge the camera (5 m, 1) |

These texts are string resources. The date is filled in with a likely one: Tax time April 15, Holiday hosting the next Thanksgiving, Back to school late August, Spring cleaning early April, Trip in about 6 weeks, Moving in about a month, New job and Birthday party in about 3 weeks. If that day has passed this year, the next year is used.

## 5. Step by step
1. Tap "Moving". 2. Change → pick the day → Done. All due dates move with it. 3. Clear the checkbox of what is not needed. 4. Add 14 tasks → back to all lists, "14 tasks added to Waiting", Undo. 5. In Tasks, Find times places them.

**Your own list:** Make your own list → name and one task per line ("Book the site 20m") → Save 4 tasks → "List saved". It works like the others, with all tasks due on the date.

## 6. Every tap
| Tap | Result |
|---|---|
| A list | Its tasks with dates |
| Change | Sheet: calendar, Done |
| Checkbox, Clear all, Select all | What is added |
| Add 14 tasks | Back to the lists, "14 tasks added to Waiting", with Undo |
| Make your own list | Sheet: name, one task per line, Save |
| ⋮ on your own list | Sheet: Edit, Delete. Tasks that were added stay |

Back, sheets and dialogs follow `../INTERACTIONS.md` §2 and §3 unless it is written here.

## 7. Logic
- Due date = date − days before. If that is in the past: due today, group "Start now".
- Groups: one for each number of days before. Heading: "On the day", "3 days before", "1 week before", "4 weeks before", "30 days before" (weeks only when it is a full number of weeks).
- Line: "14 tasks, 9 h 30 m. 3 should start now." or "… Dates count back from here."
- Add creates tasks without a time, with due date, length, and the name of the list as the project.
- The date can be today up to 2 years ahead.

## 8. Conditions
| When | What happens |
|---|---|
| The date is close | Tasks that should have started are at the top with a "Now" pill, and are due today. Never red |
| Other tasks | Outlined cards, because they have no time yet. The same look as Waiting in Tasks |
| The date changes | All due dates change with it |
| Tap a task | It is left out. The count and total time change |
| Nothing is picked | Add is off |
| Add | Tasks go to Tasks > Waiting, with the list's name as their project. Undo removes them |
| Your own list | A name, and one task per line. "30m" or "1h" at the end sets the length. All tasks are due on the date. ⋮ has Edit and Delete |
| The same list is added twice | Allowed, people move more than once |
| Tax time | US only for now: W-2 and 1099 forms, and April 15 |

## 9. Data
**Reads:** the lists from the app's resources, `OwnList`. **Writes:** `Task`, `Project`, `OwnList`.

## 10. Android and Compose notes
- The Moving list follows a moving timeline: movers and internet first, mail forwarding 4 weeks before.
- Lists are a JSON file in the app: name, minutes, days before. Texts are string resources, so each country can have its own.
- Show Tax time only when the phone's region is US.
- Check the US deadline every year. It moves when April 15 is a weekend or a holiday.
- Your own lists are in Room, and in the backup file.

## 11. Done when
- [ ] Changing the date changes all dates and groups at once.
- [ ] Undo removes exactly these tasks, and the project if it was new.
- [ ] Nothing is ever due in the past.
- [ ] Tax time is shown only when the region is US.

## 12. Not in this version
Sharing lists, lists from the internet, editing a built-in list before adding (tasks can be left out, and edited later), one due date for each task of an own list.
