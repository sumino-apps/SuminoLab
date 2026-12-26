# Market Research and Gaps — DayFlow (Android)

Checked: Dec 26, 2026. Sources in `SOURCES.md`.

## 1. Common features vs real gaps

Sections 1 to 5 of the feature list (tasks, calendar, habits, focus timer, reminders) are table stakes: TickTick alone has all of them. Section 7 is where DayFlow can win.

| Feature from the list | How common | Who already has it | Verdict |
|---|---|---|---|
| Tasks, subtasks, tags, projects, recurring | Everywhere | Todoist, TickTick, Any.do, Google Tasks | Needed, but no edge |
| Calendar views, time blocking | Common | TickTick, Structured, Planner Pro | Needed in a simple form |
| Habits and routines | Common | HabitNow, Me+, TickTick, Habitica | Leave out of MVP |
| Pomodoro / focus timer | Common | Forest, TickTick | Keep small, link to tasks |
| Widgets, share-to-add, quick capture | Common | Most big apps | Keep one widget |
| Adaptive rescheduling of unfinished tasks | Rare on Android | Structured (Pro only), FlowSavvy, Motion (expensive) | **Core edge** |
| Overbooked-day warning, free time shown | Rare | FlowSavvy balances load across days | **Core edge** |
| Energy-based task matching | Very rare | Exoplan, iPhone only, 11 ratings | Good second edge |
| Next best task (one suggestion) | Rare | Mostly AI apps on iPhone | Good, cheap to build |
| Estimated vs actual time insights | Rare | Few apps | Good Pro feature |
| Routine recovery (shorter fallback routine) | Very rare | None found | Later, after habits exist |
| Preview, lock and undo for schedule changes | Rare | FlowSavvy partly | Must have, builds trust |

## 2. Search demand and ASO keywords

The head keywords are almost out of reach for a new app. Mid-difficulty and long-tail phrases are where first installs can come from.

Keyword difficulty on Google Play (out of 100), from Sonar's productivity ASO guide. Sonar rates the whole category "extreme" (average 60).

| Keyword | Difficulty | Opportunity |
|---|---|---|
| to do list | 79 | Low |
| planner app | 73 | Low |
| daily planner | 70 | Low |
| habit tracker | 63 | Low |
| focus timer | 58 | Medium |
| pomodoro timer | 56 | Medium |
| time tracker | 55 | Medium |
| goal tracker | 42 | Medium |

How hard it is in real life (AppGoblin):
- HabitNow (5M+ installs) ranks for only 15 of 145 tracked keywords; best is "activities" at #15.
- Planner Pro (3.4M installs) ranks for 2 of 141; "planner" at #13.
- The small "Day Flow" app ranks for one keyword only ("day free", #3).

Search volume numbers were not available from free tools, so demand is judged from difficulty and competition, not monthly search counts.

### Suggested keyword plan

- **Title (30 characters):** new name + "Daily Planner & Replan" or "Time Blocking Planner".
- **Short description (80 characters):** "Plan your day, replan in one tap when life changes. No overdue pile."
- **Long-tail phrases:** reschedule tasks, auto reschedule, time blocking, plan my day, daily schedule maker, ADHD planner, focus timer for tasks, realistic to do list.
- **Localize** the listing for your top five markets (Sonar tip).

## 3. How hard it is to rank as a solo developer

Hard but not closed. New planners do break in, but the winners own one clear idea.
- Me+ launched June 2023 and has 23.9M installs, but it is a funded company.
- Tiimo, an 11-person team, won iPhone App of the Year 2025 by being the best visual planner for ADHD users (RevenueCat).

Points:
- **Search alone will not carry you.** Head keywords are at difficulty 70–79.
- **New apps in India are not planners.** In India's top 30 new free productivity apps (AppBrain, Dec 26), only one is a daily planner, with about 1.1K installs. Growth there comes from AI and utility apps.
- **What works for small teams:** one audience (ADHD users, students or freelancers), one method, reply to every review, update the listing monthly (Sonar).
- **Outside traffic matters more than for utilities.** Short videos of "my day fell apart, one tap fixed it" suit Reddit, YouTube Shorts and Instagram.
