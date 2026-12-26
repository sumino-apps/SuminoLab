# Full Feature List Review — DayFlow (Android)

Checked: Dec 26, 2026. This file goes through **every point** of the DayFlow feature list (sections 1 to 12) and says, for each one, how common it is, when to build it, and whether it is Free or Pro. Competitor facts come from `COMPETITORS_AND_REVIEW_EVIDENCE.md` and `MARKET_RESEARCH_AND_GAPS.md`.

**Version key**
- **MVP:** first release, the daily "plan → check fit → Replan" loop
- **V1.1:** first update after launch, once people use the loop
- **V2:** later, only if data shows people want it

**Product line from the feature list:** "To-do list, calendar, habits, routines and focus timer. A daily productivity planner that adapts when plans change."
**USP from the feature list:** "Your day changes. Your planner helps you adapt." Research says this is the right USP, but the store listing should say it in one plain promise: "Your day changed? Tap Replan."

---

## 1. Task manager

Common in every competitor (Todoist, TickTick, Any.do, Google Tasks). Needed, but it gives no edge. Keep it fast and simple.

| Point | How common | Version | Free / Pro | Notes |
|---|---|---|---|---|
| Quick add tasks | Everywhere | MVP | Free | Add **duration** and **fixed / flexible** here, the Replan engine needs both |
| Subtasks | Everywhere | V1.1 | Free | Keep one level only |
| Checklists | Common | V1.1 | Free | Can be the same as subtasks at first |
| Descriptions | Everywhere | MVP | Free | Plain text note field |
| Attachments | Common | V2 | Pro | Needs file storage and backup work; low value for a day planner |
| Notes | Common | MVP | Free | Same field as description |
| Projects | Everywhere | V1.1 | Free (limit) / Pro (unlimited) | Leave out of MVP |
| Categories | Common | V1.1 | Free | Can merge with projects or tags, not both |
| Tags | Common | V1.1 | Free | |
| Priorities | Everywhere | MVP | Free | Used by Next best task and Replan |
| Due dates | Everywhere | MVP | Free | "Deadline" in the planner rules |
| Recurring tasks | Everywhere | MVP (basic) | Free basic / Pro advanced | Structured users complain that weekly repeat is Pro only, so keep daily / weekly free |
| Complete | Everywhere | MVP | Free | Must be instant (TickTick users complain of 500–1000 ms lag) |
| Defer | Common | MVP | Free | Call it "Move to tomorrow", never "Overdue" |
| Reschedule | Common | MVP | Free | Manual reschedule; auto version is in section 7 |
| Duplicate | Common | V1.1 | Free | |
| Archive | Common | V1.1 | Free | |
| Search | Everywhere | V1.1 | Free | |
| View: Today | Everywhere | MVP | Free | Main screen |
| View: Upcoming | Everywhere | MVP | Free | |
| View: Overdue | Everywhere | **Change** | — | Research says overdue piles make users quit. Replace with "Needs a new time" that leads to Replan |
| View: Completed | Common | MVP | Free | |
| Custom filtered lists | Common | V2 | Pro | Power-user feature |

## 2. Calendar and time blocking

Common in TickTick, Structured and Planner Pro. Needed in a simple form, because Replan works on a timeline.

| Point | How common | Version | Free / Pro | Notes |
|---|---|---|---|---|
| Daily view | Common | MVP | Free | The Today timeline |
| Weekly view | Common | V1.1 | Free | TickTick users complain week view is paid; keeping it free is a small edge |
| Monthly view | Common | V2 | Free | Low value for daily planning |
| Appointments and personal events | Common | MVP | Free | Fixed-time tasks |
| Drag-and-drop time blocks | Common | V1.1 | Free | Hard to build well in Compose; tap-to-move first |
| Estimated task durations | Common | MVP | Free | Needed for "does my day fit" |
| Buffer periods | Rare | V1.1 | Pro | Setting: add X minutes between tasks |
| Recurring time blocks | Common | V1.1 | Pro | |
| Optional device calendar integration | Common | MVP (read-only) | Free | Read events so Replan avoids them. Writing back is V2 |
| Calendar conflict detection | Rare | MVP | Free | Part of the overbooked warning |
| All-day events | Common | MVP | Free | Show at the top, don't block hours |
| Time zone support | Common | MVP | Free | Store times in UTC with the zone id |

## 3. Habit and routine tracker

Already done well by HabitNow (5M+), Me+ (23.9M), Habitica (5M+) and TickTick. Leave it out of the MVP; it adds build time without making DayFlow different.

| Point | How common | Version | Free / Pro | Notes |
|---|---|---|---|---|
| Daily and custom-frequency habits | Everywhere | V1.1 | Free (limit) | |
| Quantity goals | Common | V1.1 | Free | e.g. 8 glasses |
| Completion history | Common | V1.1 | Free | |
| Streaks | Everywhere | V1.1 | Free | Show gently; "missed streak" guilt is a known reason people quit |
| Flexible skip days | Rare | V1.1 | Free | Fits the "forgiving" idea, worth keeping |
| Morning and evening routines | Common | V1.1 | Free (1) / Pro (more) | |
| Recurring checklists | Common | V1.1 | Free | |
| Custom templates | Common | V2 | Pro | |
| Weekly / monthly summaries | Common | V1.1 | Pro | |
| Completion trends | Common | V1.1 | Pro | |
| Personalized reminders | Common | V1.1 | Free | Reminder time set by the user |

## 4. Focus timer

Common (Forest 50M+, TickTick). Keep it small, and link it to tasks so it records real time spent.

| Point | How common | Version | Free / Pro | Notes |
|---|---|---|---|---|
| Pomodoro timer | Everywhere | MVP | Free | |
| Custom focus / break timers | Common | MVP | Free | Flexible, because rigid Pomodoro bothers users who hyperfocus |
| Pause / resume | Everywhere | MVP | Free | |
| Session goals | Common | V1.1 | Free | |
| Task-linked sessions | Common | MVP | Free | Powers "estimate vs actual" in section 7 |
| Focus time per project | Common | V1.1 | Pro | Needs projects first |
| Session history | Common | V1.1 | Free (7 days) / Pro (all) | |
| Weekly focus reports | Common | V1.1 | Pro | |
| Ongoing notification | Common | MVP | Free | See `TECH_STACK_AND_PERMISSIONS.md` for the best way to do this |
| Optional audio / vibration cues | Common | MVP | Free | |
| Distraction-free focus screen | Common | MVP | Free | No ads here, ever (your own feature list says this too) |

## 5. Reminders and quick capture

Reminders are table stakes, but reliability is a real complaint (Any.do users: reminders fail after snooze). Doing them well is a quiet edge.

| Point | How common | Version | Free / Pro | Notes |
|---|---|---|---|---|
| Task notifications | Everywhere | MVP | Free | Time set by the user |
| Habit notifications | Common | V1.1 | Free | Comes with habits |
| Event notifications | Common | MVP | Free | For fixed-time items |
| Routine notifications | Common | V1.1 | Free | Comes with routines |
| Snooze | Common | MVP | Free | Test snooze chains carefully |
| Recurring reminders | Common | MVP | Free | |
| Quiet hours | Rare | V1.1 | Free | |
| Inbox for ideas and unplanned tasks | Common | MVP | Free | Tasks with no time yet; Replan can place them |
| Android share menu | Common | V1.1 | Free | Share text from any app into the Inbox |
| Quick-add shortcuts | Common | V1.1 | Free | App shortcut on long-press of the icon |
| Widgets | Common | MVP (1) / V1.1 (more) | Free (1) / Pro (more) | MVP widget: next task + Replan button |
| Morning planning prompt | Rare | MVP | Free | Short: "Here is your day. Does it fit?" |
| Evening review of completed or deferred items | Rare | MVP | Free | Ends with one tap: "Replan tomorrow" |

## 6. Planning rules and personalization

This is the input for the smart features. Keep setup short (2–3 onboarding screens) and let users change it later in Settings.

| Point | How common | Version | Free / Pro | Notes |
|---|---|---|---|---|
| Working hours | Rare | MVP | Free | Onboarding step 1 |
| Time available | Rare | MVP | Free | Worked out from working hours minus events |
| Planned breaks | Rare | MVP | Free | e.g. lunch |
| Preferred days | Rare | V1.1 | Pro | |
| Personal commitments | Common | MVP | Free | Fixed blocks, same as events |
| Task duration | Common | MVP | Free | Default 30 min if the user skips it |
| Priority | Everywhere | MVP | Free | |
| Deadline | Everywhere | MVP | Free | |
| Optional energy level | Very rare | MVP | Free (toggle) / Pro (rules) | Low / normal / high on each task |
| Preferred focus periods | Rare | V1.1 | Pro | e.g. "deep work in the morning" |
| Preview proposed schedules | Rare | MVP | Free | Must have; builds trust |
| Lock important tasks | Rare | MVP | Free | Locked tasks never move |
| Undo or adjust changes | Rare | MVP | Free | One-tap undo after every Replan |

## 7. Unique smart features

This is where DayFlow can win. Use simple rules first (no AI needed); see `MARKET_RESEARCH_AND_GAPS.md` for who else has each one.

| Point | How rare | Version | Free / Pro | Notes |
|---|---|---|---|---|
| Adaptive rescheduling | Rare on Android (Structured Pro, FlowSavvy, Motion) | MVP | Free: 1 Replan a day / Pro: unlimited + auto | **The core edge.** Always show a preview, never move locked tasks |
| Realistic day planner (overbooked flag, free time, priorities that fit) | Rare | MVP | Free | "You planned 7 h but have 4 h free" |
| Energy-based planning | Very rare (only Exoplan, iPhone, 11 ratings) | MVP (simple) | Free toggle / Pro rules | Low energy shows short, easy tasks first |
| Routine recovery (shorter fallback routine) | Very rare (none found) | V2 | Pro | Needs routines first; good later edge |
| Next best task | Rare | MVP | Free | One card: fits time left, by deadline and priority |
| Planning insights (estimated vs actual) | Rare | V1.1 | Pro | Needs a few weeks of focus timer data first |

**Simple Replan rule (MVP):**
1. Take unfinished, unlocked tasks from today.
2. Sort by deadline, then priority, then energy match.
3. Place each in the next free slot that fits its duration, inside working hours, skipping events and breaks, with buffers if set.
4. Tasks that don't fit tomorrow go to the next days, max a set number of hours per day.
5. Show the preview; user taps Apply or edits; Undo stays available.

## 8. Long-term user retention

Research point: the sticky apps are the **forgiving** ones, not the most feature-rich (Indie Hackers, Android Authority). Retention features must not create guilt.

| Point | Version | Notes |
|---|---|---|
| Daily planning and check-ins | MVP | Morning prompt + evening review (section 5) |
| Recurring habits | V1.1 | With flexible skip days |
| Focus sessions | MVP | |
| Next-task suggestions | MVP | |
| Weekly reviews | V1.1 | "What went well, what moved", no red numbers |
| Progress reports | V1.1 | Pro |
| Personal planning templates | V2 | Pro, e.g. "Work day", "Study day" |
| Long-term task history | V1.1 | Free 30 days / Pro all |

Extra retention ideas from research: forgiving wording ("Moved to tomorrow"), fast app, reliable reminders, and no ads on Today or Focus.

## 9. Product navigation

Feature list: Today, Calendar, Tasks, Habits and Insights; focus timer opened from tasks.

| Tab | MVP | Notes |
|---|---|---|
| Today | Yes | Timeline, overbooked warning, Next best task, Replan button |
| Calendar | Yes (day + week) | |
| Tasks | Yes | Inbox, Upcoming, Completed |
| Habits | No, add in V1.1 | Hide the tab until habits ship |
| Insights | Basic | Focus time and "estimate vs actual" once data exists |

Use the Material 3 `NavigationBar` (3–5 tabs). Focus timer opens from a task's Start button, as the list says.

## 10. Monetization

Feature list split, with the research verdict:

| Feature list: Free | Research verdict |
|---|---|
| Basic tasks, calendar and reminders | Agree |
| Basic habits and focus timer | Agree (habits come in V1.1) |
| Basic reports and widgets | Agree; 1 widget free |
| Ad-supported experience | Change: no ads on Today or Focus; at most a small banner on secondary screens, or no ads at all. Productivity money comes from subscriptions (Todoist and Me+: 100% in-app purchases) |

| Feature list: Premium | Research verdict |
|---|---|
| Advanced scheduling and custom planning rules | Agree; unlimited auto-Replan, preferred days, focus periods, buffers |
| Advanced routines, templates and focus analytics | Agree |
| Advanced reports, premium widgets and optional sync | Agree; sync is V2 |
| Ad-free experience | Agree, if ads are used at all |

Suggested price: about **$3.99/month or $24.99/year**, a lower India price, and a lifetime option. Show the paywall after onboarding (about 72% of productivity purchases happen on day 0). Details in `REVENUE_MODEL.md`.

## 11. Suggested Android technology stack

Reviewed in `TECH_STACK_AND_PERMISSIONS.md`. Short verdict: the stack is right; add a clear exact-alarm permission flow, a boot receiver to restore reminders, and a plan for the focus-timer notification.

## 12. Recommended MVP

Feature list MVP: task list, calendar, reminders, recurring tasks, habit tracker, focus timer, rule-based rescheduling, daily review and one home-screen widget.

Research verdict: keep all of it **except the habit tracker** (move to V1.1), and add the overbooked warning, Next best task, the energy toggle, and preview / lock / undo for Replan. Full comparison in `MVP_PLAN.md`.

**Product assumptions from the feature list** (research agrees with both):
- "The adaptive planner is a proposed differentiator, not validated demand." → Validate before the full build (`MVP_PLAN.md`, section 5).
- "Keep schedule changes reversible and avoid intrusive ads during focus sessions." → Preview + undo on every Replan; no ads on Focus.
