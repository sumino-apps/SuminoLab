# SCREEN_CONCEPTS.md: Dayshift

> Dec 29, 2026 · Written before the UI is made. For each screen: the one question it answers, what the research says, the concept, the colors and the experience.
> First used for Hours, Plan your week, Ready-made lists and Switch apps, after the owner did not like their colors.

## 1. How every screen is made
1. **Question:** what does the person want to know or do here? Only one.
2. **Research:** how other apps do it and what people complain about.
3. **Concept:** one idea, in the language this app already has: the day as blocks.
4. **Color:** from `COLOR_RULES.md`, before any drawing. Name the one point that needs attention, or write "none".
5. **UI**, then check it next to Today, Tasks and Calendar. If it looks like another app, start again.

## 2. Colors
All color rules are in `COLOR_RULES.md`: 60 / 30 / 10, which color for what, and one small highlight at most on a screen.

The first two versions of these pages got this wrong. Version 1 used a text color (`#344664`) as a fill. Version 2 used the tertiary color on whole blocks, up to 35% of a screen, so nothing stood out any more.

The sections below follow the flow of the app, as in `APP_FLOW.md`. How each page works today: `features/`. Onboarding, Task editor, Calendar and Insights, and the first version of Today and Tasks, were made before this file. Their concept is in `APP_FLOW.md` §2 and in their files in `features/`.

## 3. Splash and privacy
- **Question:** "What is this, and what does it do with my things?"
- **Research:**
  - From Android 12 the system shows the splash itself: the icon on one plain color, and at most one second of motion. Google advises against a brand image below it.
  - Google Play wants the privacy policy inside the app, even if no data is collected. A separate consent is needed only for data use that people would not expect. We have none.
- **Concept:** *Three blocks fall into line.* The icon is the app in small: messy blocks become a tidy day. The same blocks open the privacy page and then the first onboarding screen, so the start feels like one movement.
- **Experience:**
  - Shown once. After that, the app opens on Today.
  - Three facts, each true and each short. No wall of text.
  - One box at the bottom: "I accept the Terms of Service and have read the Privacy Policy." The button is off until it is ticked. The same as in the owner's other apps (Dual Camera, ScriptTake).
  - Both texts open as web pages in a Custom Tab, so the app needs no screens for them.
  - No permission is asked here. Calendar and reminders are asked for later, when they are needed.
- **Color:** blocks that differ from their neighbor, like in the icon: light blue, surface, light blue. The one attention point is the icon tile of "No account".

## 4. Today: when the day changes
- **Question:** "The day went differently. What now?"
- **Research** (evidence and numbers: `NEW_FEATURES.md`)**:**
  - Leaving on time is one of the most requested things in planner apps. People add up travel in their head and get it wrong.
  - A planner that moves tasks out of sight loses trust. People want to see what goes where, before it happens.
  - Being told again and again that something is late makes people stop opening the app.
- **Concept:** *One word for each kind of change, and always the same preview.* The menu has one entry, "Change my day". Whatever is picked there, blocks move on the screen people already know, and nothing is saved before Apply.
- **Experience:**
  - **Something came up, Shift the rest, Lighter day, Take the day off** are in one sheet. It says in advance how many tasks move and what stays.
  - **Leave at 1:40 PM** is a block of its own, right before the event. If it takes time from Lunch, the sheet says so.
  - **What gives?** A full day is not refused. The app shows two or three tasks that could move, and where they would go.
  - **What fits a free gap:** tap it, and tasks that are waiting and short enough are offered.
  - **A long task in parts:** never back to back. If a task fits nowhere in one piece, Replan cuts it by itself and says "Part 1 of 2".
  - **Small jobs** of 10 m or less become one block with a checklist.
  - **After the third move** the app asks once what would help. Never "overdue", never a red number.
  - **Running late:** a ready sentence with the new time. The person picks who gets it.
- **Color:** the blocks of Today. The leave block has the break color, because no work happens in it. No attention point.

## 5. Morning and evening
- **Question:** morning: "Does today work?" Evening: "What happens to what is left?"
- **Research:** A well-known planner leads through the day in guided steps. One of its users called it "a 20-minute chore", another "a bit too patronizing" (told by a competitor).
- **Concept:** *One look, one tap.* The morning shows the whole day as one column and says if it fits. The evening has already found a new time for everything that is left.
- **Experience:**
  - One screen each, no steps. If all is well, the only button is "Start the day" or "Good night".
  - One question in the morning, because it changes what comes up next: energy.
  - In the evening nothing has to be decided. Tap a task only if the new time is wrong.
  - What is not done is never called missed or late.
  - It comes as a notification and never opens by itself. Not on days off. Both can be turned off.
- **Color:** the column is the day in small, with the same colors as Today. The one attention point is a day that does not fit.

## 6. Focus
- **Question:** "How long do I still have, and what comes after?"
- **Research:**
  - Users of one popular timer ask for "take a break or keep working" at the end, more time without starting over, and lengths that are not fixed (Flow reviews).
  - Forest, December 2026: "alarm sound when each session ends".
  - Tiimo, August 2026: the screen turns off and there is no alert at the end (`RESEARCH.md`).
  - Breaks: a 2025 study with 94 students compared Pomodoro, Flowtime and breaks people chose themselves. No way was better for productivity. With Pomodoro, tiredness grew faster than with free breaks. So breaks are a choice here, never the default.
- **Concept:** *The task is the timer.* No ring. The block from Today opens up and fills the screen. It empties from the top as time passes, so the blue that is left is the time that is left. Below it is the next thing in the day.
- **Experience:**
  - The headline is the answer: "52 m left". Below: "Ends 12:45 PM, 15 m before Lunch". No seconds, so nothing ticks at you.
  - Start is one tap. No setup screen. The length comes from the task.
  - When the time is up, nothing stops. It counts on: "3 m over". The person decides: Done, or 5 m more.
  - Breaks cut the block into pieces. The end time moves, and the person sees at once if it still fits before Lunch.
  - After a break it waits for the person. It never starts by itself, or the saved time would be wrong.
  - Stopping early asks one useful question: where does the rest go? It offers real free times.
  - At the end: how long it took next to the plan, and what still fits before the next event.
  - After 3 times it knows better: "Reports usually take you 1 h 20 m". One tap uses that next time.
  - Something not on the list? "Just a timer", also with no end: it runs until the next event.
  - Quiet phone is optional and is asked for only when it is switched on.
- **Color:** the block is light blue, a break is grey, the line is primary, all the same as in Today. The one attention point is time that does not fit: "3 m over", or "15 m into Lunch" (tertiary container). While all is well, there is none.

## 7. Habits and routines
- **Question:** "What small things are left today, and am I keeping them up?"
- **Research:**
  - In low-star reviews of the four biggest habit apps, losing a streak feels worse than missing the habit. People also mix up habits with goals and projects, and get too many or too few reminders (Unstar, no numbers given).
  - In a study with 96 students, one missed day had little effect on forming a habit. Each habit was tied to something the person already did every day, such as "after morning coffee".
  - Routine apps are liked for leading through the steps one by one, and for a lighter version on short mornings. They are disliked for a long setup.
- **Concept:** *One block a day.* The app shows the day as blocks, so a habit is a row of seven small blocks, one for each day of the week. A routine is one block in the day, made of steps, and it runs like Focus.
- **Experience:**
  - The headline is the answer: "3 left today".
  - One tap on the round button, or on today's block, and it is done. An amount, such as 8 glasses, fills the block bit by bit.
  - No daily streak that falls to zero. A week counts as kept up even with one missed day: "Kept up for 6 weeks".
  - A missed day is simply empty. No red, no cross, no message about it.
  - A habit hangs on a moment of the day (Morning, After Lunch, Evening), not on a clock time.
  - "Skip today" takes the day out of the count.
  - Every routine has a short version. When time is tight, one tap on "Make it short" leaves only the steps that matter.
  - Adding a habit is one sheet with four choices. No goals, projects or categories.
- **Color:** done is light blue, today is primary, everything else is a surface color. The one attention point is a routine that runs into work (tertiary container).

## 8. Plan your week
- **Question:** "What do I do this week, and does it fit?"
- **Research:** Sunsama brings back what is unfinished, and shows whether the planned work fits. Advice for a plan that lasts: about three priorities, only what moved, and short enough for a tired Sunday.
- **Concept:** *Put 3 things first, the week builds itself.* Two steps instead of three.
- **Experience:**
  - Step 1: two groups, "First" (up to 3, with the numbers 1, 2, 3) and "Then the rest". An arrow moves a task up or down. This replaced a star: a star only says "important", a number and a place say what happens first. "First" is one card with a numbered list, not three boxes. An empty number shows how many still fit.
  - Step 2: the plan is already there. Change how full it is, or tap a day to keep it free, and it changes right away.
  - The week strip is the one from Calendar, so there is nothing new to learn.
  - The end shows the first tasks by number and when they happen, not only "done".

## 9. Hours
- **Question:** "Does the app know when I work?"
- **Research:** People like setting a rotation once and filling the year in seconds. They complain that times have to be changed one shift at a time, and that a night is split over two calendar days. Other shift apps give each shift type a color and an icon.
- **Concept:** *Your shifts are blocks, like the rest of your day.* No small charts.
- **Experience:**
  - The headline answers the question: "Today is a day shift". Wrong? Tap the shift you have today.
  - Each day of the pattern carries its weekday, so it can be checked against real life.
  - A night belongs to the day it starts on, and says when it ends.
  - Sleep after a night is a quiet block, like lunch.
  - A night is a deeper blue with a moon. The only highlight is the day you are on.
  - One change to the shift time changes every shift of that kind.
  - "Same" does not list seven equal days. It shows only what is different.

## 10. Tasks: order in a long list
- **Question:** "Where do I put this, and how do I find it again?"
- **Concept:** *One list, shown the way you think.* Projects and tags are only two kinds of labels on the same tasks. Board and grid are the same list in another shape, not another place.
- **Experience:**
  - Projects and tags are on one page. Tap one to see only its tasks. Deleting one never deletes a task.
  - Archive is for things that are not done, but not for now. Everything comes back with one tap.
  - **Board:** one column for each group. **Grid:** important or not, soon or later. The first field is blue, because it is the one to start with.
  - All ways to add many tasks are in one sheet: paste, scan, ready-made, another app.
  - **Scan a list:** the photo stays on top with the found lines marked, so mistakes are easy to see.
  - A phone number, an address or a link in the notes becomes a button. Nothing to set up.
- **Color:** neutral cards in columns. Light blue only for what is picked or comes first. No attention point.

## 11. Ready-made lists
- **Question:** "What do I have to do, and by when?"
- **Research:** Moving checklists count back from the moving day. Movers and internet come first, because you cannot control their dates. Mail forwarding is often filed too late.
- **Concept:** *A countdown to the big day.* Dates run down the left side, like times do in Today.
- **Experience:**
  - The date is the headline, because it decides everything else.
  - "Change" next to the date stands out, because every other date depends on it.
  - What should already have started is at the top, with one "Now" pill. Never red.
  - Tasks are outlined cards, because they do not have a time yet. The same as Waiting in Tasks.

## 12. Switch apps
- **Question:** "Will my tasks come over correctly?"
- **Research:** Most imports fail at matching columns. Show example values, say what was matched, name the rows that were left out, and allow undo.
- **Concept:** *See your first task before you bring the rest.*
- **Experience:**
  - A real task card on top changes as columns are picked.
  - What was not found comes first, with one "3 left" pill that counts down and goes away.
  - Rows without a name are left out, and their row numbers are shown.
  - Undo removes the whole import.

## 13. Reminders and permissions
- **Question:** "Will it really ring, and on time?"
- **Research:**
  - Late or missing reminders are the biggest common complaint about planner apps (`RESEARCH.md`).
  - The help page of a well-known to-do app lists long steps for each phone brand. The user has to find the cause alone.
  - Google's guide: ask for notifications after the user does something that needs them, not at the first launch. Explain only after a first "no".
  - On Android 14 and up the exact alarm permission is off for new installs. Without it the shortest window Android allows is 10 minutes, and it can be longer when the phone sleeps.
- **Concept:** *Proof, not a promise.* The page says in one line if reminders work right now, shows the next ones at their real times, and sends one to try.
- **Experience:**
  - The headline is the answer: "Reminders are on time", "Reminders can be late" or "Reminders are off".
  - Only one problem at a time, with one button that fixes it.
  - "Try one now" sends a real notification. If it did not ring, the app looks for the cause by itself.
  - No explaining screens before the first question. The person just turned on a reminder, so Android's question makes sense by itself.
  - "No" is fine. The reminder is saved, and everything else works. Asked at most twice.
  - Sound is chosen in Android's own settings. No second place for the same thing.
  - Reminders in quiet hours come without a sound, they are not lost.
- **Color:** the next reminder is light blue, the others are outlined. The one attention point is the problem, a small tile (tertiary container). When all is well there is none.

## 14. Widgets
- **Question:** "What now?" without opening the app.
- **Research:** Google's quality guide: a larger size must show more, not just be bigger. Touch areas of 48dp, an update right after every change, a useful empty state, and the phone's own corners.
- **Concept:** *The day on the home screen.* The same blocks as in Today, cut to the size of the widget. The headline of Today is the title of the widget.
- **Experience:**
  - Three widgets: Up next (small), Today (wide, grows into the full day) and Add.
  - Done works right there. Everything else opens the right page. Only what a widget can do without an extra permission.
  - When the day no longer fits, the widget says so, with a Replan button.
  - When all is done it shows the first thing tomorrow. It is never empty.
- **Color:** a surface card on the wallpaper, blocks as in Today. The one attention point is "2 tasks don't fit".

## 15. Settings
- **Question:** "Is everything set, or is something missing?"
- **Research:**
  - Google's guide: only things people change rarely, group them when there are many, start with the choice most people would make, and show the current value under the name, not a description. Do not repeat what the phone's settings already do.
  - Losing everything with a lost phone, or paying for a backup, is a complaint about planner apps (`RESEARCH.md`).
  - Google Play does not allow a question such as "Enjoying the app?" before a rating, and the rating card must not open from a button.
- **Concept:** *The value under the name, nothing else.* The owner's own pattern from Dual Camera and ScriptTake, made smaller. The first version had a headline, icon tiles and arrows. They were removed, because the values already say it.
- **Experience:**
  - The old Settings had 19 rows. Now there are 14, and the sheets for Help and About are gone, so everything is one tap away. A row shows its value, so most visits end without a tap.
  - Trouble shows on the row it belongs to: "Can be late" with "Fix", "No backup yet" with "Set up".
  - Not here, because the phone already knows: first day of the week, 12 or 24 hours, language, sound.
  - Length and space of new tasks are one sheet, with two blocks that change while you choose.
  - Backup is a file in a folder the person picks. The app can then say for sure when the last one was made.
  - Restoring shows what is in the file first, and can be undone.
  - "Delete everything" says what will be gone, and is never the main button.
  - Send feedback and About are the owner's shared pages (ScriptTake, Dual Camera) in the look of this app. Feedback fits on one screen without scrolling.
- **Color:** plain surface, blue group headings, grey outlined icons. The attention point is the label on a row that needs something, in tertiary container. "Delete everything" is red.

## Sources
[Android: Material 3 color](https://developer.android.com/develop/ui/compose/designsystems/material3) · [Supershift reviews](https://apps.apple.com/us/app/supershift-shift-calendar/id1104165041?see-all=reviews&platform=iphone) (only 9 reviews visible) · [Shift apps compared](https://www.policecalendarapp.com/compare/features/) (written by one of the apps) · [Sunsama: weekly planning](https://help.sunsama.com/docs/weekly-planning) · [Routinery: weekly planning](https://www.routinery.app/blog/weekly-planning-that-actually-sticks) (the advice is the writer's own) · [Moving timeline](https://movecheck.app/moving-checklist-timeline) · [Data import UX](https://www.importcsv.com/blog/data-import-ux) · [Breaks study, 2025, 94 students](https://pmc.ncbi.nlm.nih.gov/articles/PMC12292963/) · [Flow timer reviews](https://justuseapp.com/en/app/1423210932/flow-focus-pomodoro-timer/reviews) (iPhone and Mac app) · [Forest reviews on Google Play](https://caitty.com/app-reviews/android/cc.forestapp) (only the newest 25) · [Android: Live Updates](https://developer.android.com/develop/ui/compose/notifications/live-update) · [Habit apps, low-star reviews](https://unstar.app/blog/streaks-habitica-way-of-life-strides-habit-tracking-apps-ranked-2026) (written by a company that sells review analysis) · [How to form a habit, study of 2009](https://bps.org.uk/research-digest/how-form-habit) · [Morning routine apps](https://habitbox.app/blog/morning-routine-app) and [Routinery](https://www.routinery.app/blog/finish-morning-routine-without-looking-at-phone) (both written by makers of such apps) · [Android: notification permission](https://developer.android.com/develop/ui/views/notifications/notification-permission) · [Android 14: exact alarms](https://developer.android.com/about/versions/14/changes/schedule-exact-alarms) · [Play policy: exact alarm permissions](https://support.google.com/googleplay/android-developer/answer/16558241) · [Microsoft To Do: reminder problems](https://support.microsoft.com/en-gb/todo/troubleshoot-reminder-issues-in-microsoft-to-do-for-android) · [Android: settings](https://developer.android.com/design/ui/mobile/guides/patterns/settings) · [Google Play: in-app review](https://developer.android.com/guide/playcore/in-app-review) · [Android: Auto Backup](https://developer.android.com/identity/data/autobackup) · [Android: splash screen](https://developer.android.com/develop/ui/views/launch/splash-screen) · [Play policy: user data](https://support.google.com/googleplay/android-developer/answer/10144311) · [Android: widget quality](https://developer.android.com/docs/quality-guidelines/widget-quality) · [Android: widgets on the lock screen](https://android-developers.googleblog.com/2025/03/widgets-on-lock-screen-faq.html) · [Sunsama review](https://opensunsama.com/blog/sunsama-review) (written by a competitor)
