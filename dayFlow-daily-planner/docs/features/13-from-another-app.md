# 13 · From another app: "See your first task before you bring the rest"

**In one line:** bring a file, a pasted list or shared text, check the first task, and everything lands in Waiting without a single late task.
**Question it answers:** "Will my tasks come over correctly?"

The page is called "From another app" in the app. On the canvas it is "Switch apps".

## 1. Where it starts and ends
Tasks > ⋮ > Add many tasks > From another app, and Settings > Your data > From another app. Ends in Tasks.

## 2. Screens
| Screen | Board | State |
|---|---|---|
| Start | `BringTasks.dc.html` | the component itself |
| How to get a file | `BringTasks-Help.dc.html` | `help` of `BringTasks` |
| Reading | `BringTasks-Reading.dc.html` | `reading` of `BringTasks` |
| Check the columns | `BringTasks-Match.dc.html` | `match` of `BringTasks` |
| Pick a column | `BringTasks-Column.dc.html` | `column` of `BringTasks` |
| Review | `BringTasks-Review.dc.html` | `review` of `BringTasks` |
| Added | `BringTasks-Done.dc.html` | `done` of `BringTasks` |
| File not supported | `BringTasks-Unread.dc.html` | `unread` of `BringTasks` |
| No tasks in the file | `BringTasks-NoTasks.dc.html` | `empty` of `BringTasks` |

Every text, icon, color and size on them: `../screens/13-from-another-app.md`.

## 3. Step by step

| Step | Headline | Line | What is there |
|---|---|---|---|
| Start | Bring your tasks with you | Your other app stays as it is. | Three cards: Choose a file "A backup or export: .csv, .json, .ics or .txt" · Share from the other app "Select tasks there, tap Share, pick this app" · Paste a list "One task per line". Link "How to get a file" |
| Reading | Reading your tasks | | The file name and a progress bar |
| Is this right? | Is this right? → Looks good | This is your first task. Fix what is missing. | The first task as a real card. "Not found · 3 left" with rows to tap, "Found" with the column and an example. Continue |
| Review | 93 tasks to add | From tasks-backup.csv. Rows 42, 79 and 121 have no name and stay out. | 3 examples, "and 90 more", 4 switches. Add 93 tasks |
| Done | 93 tasks are here | They are in Waiting. Nothing is late. | "Each one has a length of 30 m for now. You can change it any time." Undo · Find times |
| Not supported | We can't read this file | It has to be a .csv, .json, .ics or .txt file. You can also paste your list. | Paste a list · Choose another file |
| Empty | No tasks in this file | Check that the export finished, then try again. | Paste a list · Choose another file |

**The four switches on Review:** Skip ones you already have (on) "1 task with the same name" · Clear dates that have passed (on) "23 tasks" · Add finished tasks too (off) "45 tasks, kept in Done" · Turn lists into projects (on) "Home, Work, Someday, Errands". The number in the headline changes with them. "Skip" is hidden if there is nothing to skip.

**How to get a file:** 1 Open your other app and go to its settings. 2 Look for Export, Backup or Download my data. 3 Save the file on this phone. 4 Come back here and choose it.

## 4. Every tap
| Tap | Result |
|---|---|
| Choose a file | Android's file picker, then reading. Back while reading stops it |
| Share from the other app, How to get a file | Sheet with 4 steps |
| Paste a list | The paste sheet in Tasks |
| A row in "Is this right?" | Sheet, one tap |
| Continue, Add 93 tasks | The next step |
| Can't read the file: Paste a list / Choose another file | As written |
| Done: Undo / Find times | Takes out only these tasks / the plan in Tasks |
| Arrow | One step back. After the tasks are added: Tasks |

Back, sheets and dialogs follow `../INTERACTIONS.md` §2 and §3 unless it is written here.

## 5. Logic
- **Columns:** name, due date, list, finished, notes. They are found by the header, small or capital letters do not matter:

| Column | Known headers |
|---|---|
| Task name | title, task, task name, name, content, subject, summary |
| Due date | due, due date, date, deadline |
| List | list, list name, project, folder |
| Finished | status, done, completed, state |
| Notes | notes, note, description, content note |

- One column can be used for one field only. Picking it for another field takes it away from the first.
- "Which one is it in your file?" shows each header with two example values, and "Leave it out" (not for the name).
- **Finished** is true for done, true, yes, 1, completed.
- **CSV:** quotes, doubled quotes, commas and line breaks inside quotes, comma or semicolon.
- **.txt:** the list rules of `../LOGIC.md` §17. **.ics:** the to-do entries. **.json:** ◆ a list of objects, the same headers as keys.
- **Shared text:** one line opens the task editor, more lines open Paste a list.
- **Undo** removes everything with this import id, also new projects, and nothing else.

## 6. Conditions
| When | What happens |
|---|---|
| All columns are recognized | "Is this right?" is skipped |
| Something was not found | It is listed first, with a "3 left" pill that counts down, until the user picks a column or leaves it out |
| A column is picked | The card on top changes right away |
| Everything is answered | The headline becomes "Looks good" |
| Rows without a name | Left out, and their row numbers are shown on Review |
| No column for the name | Continue is off |
| Same name as a task you already have | Skipped. Can be turned off |
| The due date has passed | The date is cleared. Can be turned off |
| Finished tasks | Not added. Can be turned on, then they go to Done |
| Lists | Become projects. Can be turned off |
| No length in the file | 30 m each |
| Not a supported file | "We can't read this file" and Choose another file |
| No tasks in the file | "No tasks in this file" |
| Undo | Removes everything that came in, and only that |
| Back | One step back. After the tasks are added: Tasks |

## 7. Data
**Writes:** `Task`, `Project`, `ImportBatch`, in one transaction. The file itself is not kept.

## 8. Android and Compose notes
- Files: `ACTION_OPEN_DOCUMENT`, no permission needed. Share: an `ACTION_SEND` intent filter for text and files.
- Read on `Dispatchers.IO` line by line, up to 10 MB and 5,000 tasks. Save in one transaction with an `import_id`, which makes Undo easy.
- Check for UTF-8 and UTF-16, a BOM, and both commas and semicolons. The demo handles quotes, doubled quotes and line breaks inside quotes.
- Dates: try ISO first, then the phone's format. If day and month could be swapped, ask on "Is this right?".
- Microsoft has not said which file format its export will use. Add it as soon as it is out, and test with real files from other apps before launch.
- No names of other apps in the UI.
- The canvas demo reads a sample file. It cannot open a real one.

## 9. Done when
- [ ] Real export files of at least five other apps are tested before launch.
- [ ] 5,000 rows are read in a few seconds, and Back stops it at once.
- [ ] A wrong file, an empty file, a file of 50 MB and a file without a header lead to a clear screen, never to a crash.
- [ ] After Undo the database is exactly as before.
- [ ] No task shows as "needs a new time" because of the import.

## 10. Not in this version
A connection to the account of another app, a sync that keeps running, repeat rules from the file.
