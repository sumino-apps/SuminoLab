# 10 · Tasks: "Waiting for a time"

**In one line:** every task either has a place in a day or is waiting for one. "Find times" places the waiting ones.
**Question it answers:** "What else do I have to do, and when could I do it?"

## 1. Where it starts and ends
Third tab. Also from "Pick tasks" on the morning page, and after an import. Leads to the task editor, Ready-made lists and From another app.

## 2. Screens
| Screen | Board | State |
|---|---|---|
| Waiting | `TaskList.dc.html` | the component itself |
| New plan | `TaskList-Plan.dc.html` | `plan` of `TaskList` |
| All planned | `TaskList-Applied.dc.html` | `applied` of `TaskList` |
| Planned | `TaskList-Planned.dc.html` | `planned` of `TaskList` |
| After Add in the task editor | `TaskList-Added.dc.html` | `added` of `TaskList` |
| After Delete in the task editor | `TaskList-Deleted.dc.html` | `deleted` of `TaskList` |
| Done | `TaskList-Done.dc.html` | `done` of `TaskList` |
| Tap a done task | `TaskList-DoneTask.dc.html` | `did` of `TaskList` |
| Nothing waiting | `TaskList-Empty.dc.html` | `empty` of `TaskList` |
| Task options | `TaskList-Task.dc.html` | `task` of `TaskList` |
| Pick a time | `TaskList-Pick.dc.html` | `pick` of `TaskList` |
| New task | `TaskList-Add.dc.html` | `add` of `TaskList` |
| Paste a list | `TaskList-Paste.dc.html` | `paste` of `TaskList` |
| Select tasks | `TaskList-Select.dc.html` | `select` of `TaskList` |
| More options | `TaskList-Menu.dc.html` | `menu` of `TaskList` |
| Search | `TaskList-Recent.dc.html` | `recent` of `TaskList` |
| Search results | `TaskList-Search.dc.html` | `search` of `TaskList` |
| No match | `TaskList-NoMatch.dc.html` | `nohit` of `TaskList` |
| View | `TaskList-GroupBy.dc.html` | `group` of `TaskList` |
| Grouped by priority | `TaskList-Grouped.dc.html` | `grouped` of `TaskList` |
| One project | `TaskList-Project.dc.html` | `project` of `TaskList` |
| Board | `TaskList-Board.dc.html` | `board` of `TaskList` |
| Priority grid | `TaskList-Grid.dc.html` | `grid` of `TaskList` |
| Projects and tags | `TaskList-Projects.dc.html` | `projects` of `TaskList` |
| New project | `TaskList-NewProject.dc.html` | `newProj` of `TaskList` |
| Project options | `TaskList-ProjectOptions.dc.html` | `projOpt` of `TaskList` |
| Archive | `TaskList-Archive.dc.html` | `archive` of `TaskList` |
| Tap something in the archive | `TaskList-ArchiveOptions.dc.html` | `archOpt` of `TaskList` |
| Archive, empty | `TaskList-ArchiveEmpty.dc.html` | `noArch` of `TaskList` |
| Add many tasks | `TaskList-AddMany.dc.html` | `many` of `TaskList` |
| Scan a list | `TaskList-Scan.dc.html` | `scan` of `TaskList` |
| Tasks found | `TaskList-Scanned.dc.html` | `scanned` of `TaskList` |
| No text found | `TaskList-ScanNone.dc.html` | `scanNone` of `TaskList` |
| Share this list | `TaskList-Share.dc.html` | `share` of `TaskList` |
| Task with a link | `TaskList-Link.dc.html` | `link` of `TaskList` |

Every text, icon, color and size on them: `../screens/10-tasks.md`.

## 3. Layout
**Top bar** "Tasks", search, ⋮. **Tabs:** "Waiting 6", Planned, Done. Headline and line. Then the cards.

| Tab | What |
|---|---|
| Waiting | Tasks without a time. Outlined cards, like "needs a new time" in Today. The total time needed is at the top |
| Planned | By day, as blue blocks. Each day shows how much is free |
| Done | Today, yesterday, this week |

| Tab | Headline | Line | Bottom |
|---|---|---|---|
| Waiting | 6 h 30 m waiting | 6 tasks have no time yet. | Find times, + |
| Waiting, empty but tasks are planned | All planned | Every task has a time. | Add a task |
| Waiting, empty | Nothing waiting | Tasks without a time wait here. | Add a task |
| Planned | 6 tasks planned | Today to Thu, Dec 31. | + |
| Planned, empty | Nothing planned | Give a waiting task a time. | + |
| Done | 5 done | 2 h 30 m of tasks this week. | + |
| Done, empty | 0 done | Finished tasks show up here. | + |

A waiting card: name, second line "30 m · Due Thu · Home · #weekend", circle. Planned: the rows of Today, grouped by day, with the free time of each day at the right. Done: outlined, struck through, groups Today, Yesterday, This week.

**Other ways to look at Waiting** (⋮ > View)
- **List**, grouped by due date (one list, no headings), priority, project, tag or length. Groups have a heading and their total length.
- **Board:** one column for each group, scrolls sideways.
- **Grid:** four fields, "Important, soon", "Important, later", "Soon", "Later". Important = priority High. Soon = due before this week ends. The first field is blue.

**The new plan** (Find times): title "New plan", "6 tasks placed", "Across 3 days. Nothing is saved yet.", the placed tasks by day, Cancel and Apply.

## 4. Step by step
- **Add:** + → name, length, due → "Waits here until you give it a time" → Add. More details opens the editor with what was typed.
- **Give everything a time:** Find times → look → Apply → "6 tasks planned", Undo.
- **Give one task a time:** tap it → "Find a time · Fits tomorrow at 2:00 PM", or Pick a time.
- **Many at once:** ⋮ > Add many tasks → Paste, Scan, Ready-made lists, From another app.
- **Tidy up:** long press a card → select more → project, delete, or Find times for only these.
- **Find something:** search icon → recent searches → type → results from all three tabs, with their state.

## 5. Every tap
| Tap | Result |
|---|---|
| Search | Recent searches, then results. Nothing found: Add as a task |
| ⋮ | Menu: Select, View, Projects and tags, Add many tasks, Share this list, Archive |
| Waiting, Planned, Done | Tabs. A sideways swipe does the same |
| Task | Sheet: Edit, Find a time or Change time, Pick a time, Move to Waiting, Project, Duplicate, Archive, Delete |
| Done task | Sheet: Not done, Do it again, Delete |
| Find times | The plan. Cancel or Apply, then Undo |
| Long press | Select. Then: project, delete, Find times |
| View | Sheet: List, Board, Grid, and Group by. Choosing a group closes it |
| Projects and tags | Page. A tap shows only those tasks, ⋮ has Rename, Share, Archive, Delete |
| Chip with an x | Shows all tasks again |
| Archive | Page. A tap: Bring back or Delete. The icon brings it back at once |
| Add many tasks | Sheet: Paste a list, Scan a list, Ready-made lists, From another app |
| Scan | Sheet: camera or photo. Then take out lines, Add 5 tasks |

Back, sheets and dialogs follow `../INTERACTIONS.md` §2 and §3 unless it is written here.

## 6. The sheets of this page

| Sheet | Content |
|---|---|
| Waiting task | "Waiting · 2 h · Due Fri". A button from the text · Edit · Find a time "Fits tomorrow at 2:00 PM" · Pick a time · Project "Work" · Duplicate · Archive · Delete |
| Planned task | "Today, 11:15 AM · 1 h 30 m · Due today". Edit · Change time · Move to Waiting · Project · Duplicate · Archive · Delete |
| Done task | Not done · Do it again · Delete |
| Pick a time | The first free place on the next 4 dates that have one. "After its due date" where that is true |
| Move to project | The projects and "No project" |
| View | Show as List, Board, Grid. Group by Due date, Priority, Project, Tag, Length |
| Paste a list | Text field, "4 tasks found, 2 set to 30 m", Add 4 tasks |
| Scan a list | "Printed text works best. The photo stays on your phone." Take a photo, Choose a photo |
| New project, Rename | Name. "Add tasks to it from any task." / "Its tasks keep it." / "You already have Home" |
| Project options | Rename · Share this list · Archive "5 open tasks go with it" · Delete "Its tasks stay" |
| Share this list | Text or Image, a preview, "You choose who gets it." |

**Messages (all with Undo):** Renew car insurance done · Back in your list · Planned tomorrow at 2:00 PM · Moved to Waiting · Copied to Waiting · Moved to Home · Archived · Back in Waiting · Task deleted · 3 tasks deleted · 6 tasks planned · Task added · 4 tasks added · Garden added · Renamed · Home archived · Home is back · Home deleted.

## 7. Logic
- **Find times:** `../LOGIC.md` §15. A filter or a selection limits it to those tasks.
- **Order in Waiting:** due date (none last), then priority.
- **Search** looks in name, project and tags, also in parts of a word, after 200 ms without typing. Order of the results: waiting, planned, done. No hit: "No match", "Nothing called "dentist"." and "Add as a task".
- **Paste and scan** use the list rules in `../LOGIC.md` §17.
- **A filter by project or tag** shows a chip with ×, applies to all three tabs, and new tasks get that project or tag.
- **Archive a project:** its open tasks go with it and lose their times. Bring back puts them in Waiting. Deleting an archived project deletes its tasks. Deleting an active project does not.
- **Duplicate** copies everything except time, done, repeat and import.

## 8. Conditions
| When | What happens |
|---|---|
| Find times | Due date first, then priority, then the longer task. Only in free time, tasks already placed do not move |
| No room this week | "2 still waiting". The task stays in Waiting |
| The only room is after the due date | "After its due date" in the preview |
| A project filter or selection is on | Find times works only on those tasks |
| Tap a card | Find a time, Pick a time, Move to Waiting, Project, Delete |
| New task | Goes to Waiting. The add button in Today also finds a time |
| Paste a list | One task per line. Bullets, numbers and "[ ]" are removed. "15m" or "1h 30m" at the end sets the length, otherwise 30 m. At most 50 |
| Search | In Waiting, Planned and Done, by name, project and tag. No match: "Add as a task" |
| View | List, Board or Grid. List and Board can be grouped by due date, priority, project, tag or length |
| Select | From the menu, or a long press on a card |
| Undo | Done, move, delete, plan, paste: all of them |
| Tap a done task | Not done, Do it again, Delete |
| Tap something in the archive | Bring back, or Delete. A project is deleted with its tasks |
| Add or Delete in the editor | Back to where the user came from, with the message and Undo there |
| ⋮ menu | Select, View, Projects and tags, Add many tasks, Share this list, Archive |

### Projects, tags, archive, scan
Concept: `../SCREEN_CONCEPTS.md` §10.

| When | What happens |
|---|---|
| Tap a project or a tag | Tasks shows only that one, with a chip to clear it. New tasks get it too |
| New project | Up to 30 letters. The same name twice: "You already have Home", in any case of letters |
| Rename | Its tasks keep it |
| Delete a project or a tag | Its tasks stay, without it. Undo |
| Archive a project | Its open tasks go with it and lose their times. "Bring back" puts them in Waiting |
| Archive a task | Out of all lists, search and Find times |
| Board | One column for each group, scrolls sideways. In the app a long press drags a card to another column |
| Grid | Important means priority High. Soon means due within this week |
| Select | Always in the list view |
| Add many tasks | Paste a list, Scan a list, Ready-made lists, From another app |
| Scan a list | Take a photo or choose one. The found lines are marked in the photo. Tap one to leave it out. "45m" at the end sets the length |
| Nothing is found | "No text found" with a tip and "Try again" |
| Share this list | Text with ☐ and ☑, or an image. The tab, project or tag that is open |

**Build notes**
- Scan: ML Kit Text Recognition on the phone. The photo picker and the camera app (`TakePicture`) need no permission. No promise for handwriting. The first use may have to download the model.
- Tags: a table of their own with a cross table. An archived task keeps `archived_at`.

## 9. Data
**Reads and writes:** `Task`, `Project`, `Tag`, recent searches, the view settings.

## 10. Android and Compose notes
- One model for all tasks: `start == null` means waiting. Do not make a separate Inbox table.
- Placement uses the same pure Kotlin function as Today, with a range of 7 days from today.
- Search uses Room FTS4 with a 200 ms debounce. Stable `key` in the `LazyColumn`, and each tab remembers its own scroll position.
- Opening search shows the keyboard. Back closes the keyboard first, then search.
- Pasted text up to 5,000 characters, parsed on `Dispatchers.Default`.

## 11. Done when
- [ ] 2,000 tasks scroll and search without a delay.
- [ ] Find times places nothing on top of anything, and never moves a task that has a time.
- [ ] Undo after every message in §6 gives back the old state, also for projects and tags.
- [ ] The text from a photo in poor light leads to "No text found", not to a crash or an empty list.
- [ ] Each tab keeps its scroll position when the user comes back.
- [ ] A selection works with TalkBack without a long press (⋮ > Select).

## 12. Not in this version
Tasks inside tasks (there are steps), shared lists, comments, filters that can be saved, sorting by hand, notes without a task.
