# 07 · Calendar: "Which day is free"

**In one line:** a small bar under each date shows how full that day is, and below is the plan of the open day.
**Question it answers:** "Where can I put this?"

## 1. Where it starts and ends
Second tab. Also from the shortcut, from the widget when all is done (tomorrow), and from Insights ("Open in Calendar", that day). Leads to the task editor, Plan your week, Hours and the phone's calendar app.

## 2. Screens
| Screen | Board | State |
|---|---|---|
| Day | `CalendarHome.dc.html` | the component itself |
| Month | `CalendarHome-Month.dc.html` | `month` of `CalendarHome` |
| 3 days | `CalendarHome-3Days.dc.html` | `three` of `CalendarHome` |
| Week | `CalendarHome-Week.dc.html` | `week` of `CalendarHome` |
| Rest day | `CalendarHome-Rest.dc.html` | `rest` of `CalendarHome` |
| Moving a task | `CalendarHome-Drag.dc.html` | `drag` of `CalendarHome` |
| Moved | `CalendarHome-Moved.dc.html` | `moved` of `CalendarHome` |
| All-day event | `CalendarHome-Holiday.dc.html` | `holiday` of `CalendarHome` |
| Calendar event | `CalendarHome-Event.dc.html` | `event` of `CalendarHome` |
| Task options | `CalendarHome-Task.dc.html` | `task` of `CalendarHome` |
| Change time | `CalendarHome-PickTime.dc.html` | `pick` of `CalendarHome` |
| Tap a done task | `CalendarHome-DoneTask.dc.html` | `did` of `CalendarHome` |
| Tap a break | `CalendarHome-Break.dc.html` | `brk` of `CalendarHome` |
| Move a break, one day only | `CalendarHome-BreakTime.dc.html` | `brkT` of `CalendarHome` |
| The + button or a free row | `CalendarHome-Add.dc.html` | `add` of `CalendarHome` |
| Views | `CalendarHome-Views.dc.html` | `views` of `CalendarHome` |
| More options | `CalendarHome-Menu.dc.html` | `more` of `CalendarHome` |
| When am I free? | `CalendarHome-Free.dc.html` | `free` of `CalendarHome` |
| Copy this day | `CalendarHome-Copy.dc.html` | `copy` of `CalendarHome` |
| Day templates | `CalendarHome-Templates.dc.html` | `templates` of `CalendarHome` |
| Day templates with your own | `CalendarHome-MyTemplates.dc.html` | `tplMine` of `CalendarHome` |
| Save this day as a template | `CalendarHome-NewTemplate.dc.html` | `tplName` of `CalendarHome` |
| Calendars | `CalendarHome-Calendars.dc.html` | `calendars` of `CalendarHome` |
| Calendar not connected | `CalendarHome-Off.dc.html` | `off` of `CalendarHome` |
| Permission | `CalendarHome-Permission.dc.html` | `dialog` of `CalendarHome` |
| Calendar blocked | `CalendarHome-Blocked.dc.html` | `blocked` of `CalendarHome` |

Every text, icon, color and size on them: `../screens/07-calendar.md`.

## 3. Layout
**Top bar:** the month as a button with a chevron, `today` (only when another day is open), the view icon, ⋮.

**Day view (default):** a strip with one week. Each date is 48 wide with a bar of 24 × 4 below it. Then the name of the day, "1 h 50 m free · 4 tasks · 2 events", all-day events as a line, and the same rows as in Today, but for the whole day from the start of the hours. Done tasks stay in their place, outlined and struck through.

**Month:** the same screen, the strip opens to the whole month.

**3 days and Week:** a time grid from 9 AM to 6 PM, 72 for one hour. Heads with the weekday, the date and the bar. Blocks have their real height. In Week the text is 11/16, and lunch has no name. A line in primary shows now, only in today's column.

**+** at the bottom right in all views.

## 4. Views
| View | What |
|---|---|
| Day | A week strip and that day's list. Default |
| Month | The same screen, the strip opens into a month |
| 3 days | Time grid, names are shown in full |
| Week | Time grid, 7 days. Names can be cut in the small space, tap to see them in full |

## 5. Step by step
- **Find a free day:** look at the bars → tap a date → its plan and free rows → tap "1 h 30 m free" → New task sheet with that time.
- **Move a task:** 3 days → long press on the block, drag → "Goes here" → drop → "Moved to tomorrow, 3:45 PM", Undo. Or tap it → Change time.
- **Tell someone when you are free:** ⋮ > When am I free? → Today, This week or Next week → Copy or Share.
- **Use a day again:** ⋮ > Copy this day → pick a day → "2 tasks don't fit and will wait" → Copy.
- **Show the phone calendar for the first time:** card "Show your calendar events" → Show events → Android asks → events appear, and all plans go around them.

## 6. Every tap
| Tap | Result |
|---|---|
| Month name, or the handle | Opens and closes the month |
| View icon | Menu: Day, 3 days, Week, Month |
| Today icon | Only when another day is open. Goes to today |
| ⋮ | Menu: When am I free?, Copy this day, Day templates, New calendar event, Calendars, Plan your week, Hours |
| A day | Shows it. In the grid: opens the day view |
| Task | Sheet: Edit, Change time, Move to the next day, Delete. A task of today can be started in Today |
| Change time | Sheet: the next free times, or Waiting |
| Break | Sheet, as in Today, for that day |
| Event | Sheet: Directions, Open in Calendar, Plan around it |
| Free time, + | Sheet: New task on that day |
| Drag a task (grid, long press) | "Goes here", then "Moved to…" with Undo |
| When am I free? | Sheet: range, Copy, Share |
| Copy this day | Sheet: pick the day, then Copy |
| Day templates | Sheet: a tap adds it, and says how many tasks wait. Save this day as a template asks for a name. The bin deletes one of your own |
| New calendar event | The calendar app |
| Show events | Android's question. After two times no: Open settings |

Back, sheets and dialogs follow `../INTERACTIONS.md` §2 and §3 unless it is written here.

## 7. The sheets of this page

| Sheet | Content |
|---|---|
| New task | Name, length (15, 30 m, 1 h, 1 h 30 m), hint "Thu, Dec 31 at 4:30 PM" or "No room on Thu, Dec 31. It waits in Tasks", Add, More details |
| Task | Edit · Change time · Move to tomorrow (with the time it would get) · Delete |
| Event | Directions · Open in Calendar · switch "Plan around it": "No task lands here" / "Tasks can land here" |
| When am I free? | "Free times of 1 hour or more. Your plans stay private." Chips for the open day, This week, Next week. The text as it will be shared |
| Copy this day | "6 tasks from today". The next 5 work days with their free time. Line "Everything fits" or "2 tasks don't fit and will wait" |
| Day templates | "Tasks go into the free time of today." Work day (Reply to emails 30 m, Deep work 2 h, Follow-ups 45 m), Study day (Read 1 h, Practice 1 h 30 m, Review notes 45 m), your own with a bin, "Save this day as a template" |
| Calendars | One switch for each calendar with its color, and "Show my tasks in other calendars" |

**Messages:** Moved to tomorrow, 3:45 PM · No room on Thu, Dec 31 · Day copied · Added Thu, Dec 31 at 4:30 PM · Added to Waiting · 1 task added, 2 wait in Tasks · Template saved · Template deleted · Copied.

## 8. Logic
- **The bar:** minutes of tasks and events ÷ (minutes of the window − breaks), at most 100%. TalkBack: "Wed, December 30, 56% planned". No bar on rest days without tasks.
- **Two blocks at the same time:** group everything that overlaps. Each block goes into the first column that is free at its start. All columns of the group have the same width.
- **Drag:** starts after a long press, snaps to 15 m, only for open tasks. The landing rule is in `../LOGIC.md` §14. The task becomes SET ◆, because the user chose the time.
- **When am I free?** Free gaps of 1 h or more inside the window. One line for each day: "Fri, Jan 1: 9:00 – 10:00 AM, 10:45 AM – 1:00 PM". Days without a gap are left out. Nothing free: "No free time here."
- **Copy this day:** tasks only, each at the same time if it is free there, otherwise at the first gap, otherwise Waiting. The copies are open, without repeat and reminder ◆.
- **Templates:** each task takes the first gap of the open day, in the order of the list.
- **Reading events:** all visible calendars, without declined events ◆. An all-day event takes no time. An event over midnight is shown on both dates.

## 9. Conditions
| When | What happens |
|---|---|
| Bar under a date | Tasks + events, out of the day's hours (without lunch) |
| Swipe left or right | Day: next week. Month: next month. Grid: next 3 or 7 days |
| Tap a free row, or + | The same New task sheet as in Today, on that day. If the length does not fit there, the next free time of that day. No room: Waiting |
| Tap a task | Edit, Change time (the next free times, or Waiting), Move to the next day, Delete |
| Tap a break | As in Today, for that day. Only free times are offered |
| Tap a done task | Not done, Do it again, Delete. Also for days in the past |
| Day templates | What does not fit waits in Tasks, and the message says how many. Your own have a name and can be deleted |
| Long press and drag a task | Snaps to 15 min. "Goes here" shows where it will sit |
| Drop on a task, an event or lunch | The nearest free gap. Nothing is put on top |
| Drop on a time that has passed | The first gap after now |
| No room that day | "No room on Thu, Dec 31", the task goes back to its place |
| Drag an event | It does not move, it belongs to the phone calendar |
| Two events at once | Side by side, each with half the width |
| All-day event | Shown above the day, takes no time |
| Event > Plan around it is off | Tasks can go in that time |
| Rest day | No bar, "A rest day" |
| Copy this day | Into that day's free time. What does not fit goes to Tasks > Waiting |
| When am I free? | Only free times of 1 hour or more. Names are not shared |
| No calendar permission | A card. After two times "no", do not ask again, only Open settings |
| ⋮ menu | Also opens Plan your week and Hours |

## 10. The calendar permission
| When | What the page shows |
|---|---|
| Never asked | Card "Show your calendar events. So no task lands on top of a meeting." with Not now and Show events |
| Show events | Android's question. Allow: events appear at once |
| Said no once | The card stays, a tap asks a second and last time |
| Said no twice | Card "Calendar is blocked. Allow Calendar in your phone settings to see events here." with Not now and Open settings |
| Not now | The card is hidden until the app is opened again ◆. ⋮ > Calendars asks too |
| Taken away later in Android | The first state, with "Open settings" if Android no longer asks |

## 11. Data
**Reads:** tasks, windows, breaks, events (only the visible dates plus the planning range). **Writes:** date and start of tasks, break changes, event and calendar choices, templates. Tasks are written into the phone calendar only if "Show my tasks in other calendars" is on, into a calendar of their own ◆, so they can be removed cleanly.

## 12. Android and Compose notes
- Drag only after a long press (`detectDragGesturesAfterLongPress`), so scrolling and swiping still work. A light haptic on pick-up. On the canvas, a mouse drags right away.
- For people who cannot drag: tap > "Move to tomorrow". `customActions` in TalkBack.
- Events: from `CalendarContract.Instances`, updated with a `ContentObserver`. Ask only for `READ_CALENDAR`. Ask for `WRITE_CALENDAR` only when "Show my tasks in other calendars" is turned on.
- "New calendar event" and "Open in Calendar": an Intent, no permission needed.
- The grid shows 9 AM to 6 PM. If an event is outside that, make the grid longer.
- Share: `Intent.ACTION_SEND`, text only.
- When the time zone changes, load events again. Task times stay local.
- Libraries for the strip, the month and the grid: `../LIBRARIES.md`.

## 13. Done when
- [ ] The month opens and closes without a jump, and swiping it is smooth with 2 years of data.
- [ ] A dropped task never overlaps anything.
- [ ] A vertical scroll never starts a drag, a drag never changes the week.
- [ ] Everything works without the calendar permission.
- [ ] A change in the phone calendar is visible within seconds.
- [ ] Week view with 4 blocks at the same time can still be read and tapped.
- [ ] The week starts on the right day for the region of the phone.

## 14. Not in this version
Creating or changing calendar events inside the app, drag to change the length, pinch to zoom, a year view, a list of all coming events, shifts shown in Calendar.
