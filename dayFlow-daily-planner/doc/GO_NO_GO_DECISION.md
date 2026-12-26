# Go / No-Go Decision — DayFlow (Android)

Checked: Dec 26, 2026.

## Verdict

**Go, but only as a narrow "Replan my day" planner. No-go as the all-in-one app in the feature list.**

- As an all-in-one (tasks + calendar + habits + routines + focus), DayFlow goes head to head with apps of 10M to 50M installs (Todoist, Google Tasks, TickTick, Forest). A solo developer will not rank there.
- The real gap is **adaptive replanning on Android**. Users quit planners when overdue tasks pile up. The apps that fix this are expensive (Motion $19–29/month, Sunsama $17–22/month), weak on Android (Sunsama, Structured), or small (FlowSavvy, 50K+ installs).

## One-line promise

"Your day changed? Tap Replan." No overdue pile, ever.

## Main risks

1. **Very crowded category.** Sonar rates Google Play productivity keyword difficulty "extreme" (average 60/100). Growth will be slow without a clear hook.
2. **Demand not proven.** Your own feature list says adaptive planning is "not validated demand". Validate first (see `MVP_PLAN.md`).
3. **Low India conversion.** India and SE Asia convert only 0.7%–1.4% of downloads to paid (RevenueCat). Money comes mostly from US and Europe.
4. **Reminder reliability.** Exact alarms are denied by default on Android 14+, and OEM battery savers kill reminders.

## Name problem

"DayFlow" is already used by at least three Android apps and one iPhone app:
- "Day Flow: To Do List & Planner" (Android), about 8.2K installs, 3.38 rating
- "DayFlow: Atomic Habits, Goals" (Android), 62 installs
- "DayFlow: Daily Routine Planner" (Android), launched Aug 2026
- "Day Flow: AI Daily Planner" by ZipoApps (iPhone), 3.1K ratings

**Pick a different name.**

## Effort and next step

DayFlow is a big build (scheduling engine, exact alarms, calendar reading, widgets, billing) and slow to rank, but it has strong subscription money if it finds its audience.

Next step: validate the Replan promise first (see `MVP_PLAN.md`, section 5), then build the lean MVP. Full feature-by-feature plan is in `FULL_FEATURE_LIST.md`.
