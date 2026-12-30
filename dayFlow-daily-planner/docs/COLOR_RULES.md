# COLOR_RULES.md: Dayshift

> Dec 29, 2026 · Which color goes where, and why. Read this before drawing or building any screen.
> The owner's rule: **the tertiary color is only for the points that need to be highlighted, where it is really needed.** Never for whole blocks, never heavy.
> **Surface colors are part of the look.** Use them together, each for its own job (§2b). Do not remove them everywhere.

## 1. 60 / 30 / 10
| Share | Job | Our colors |
|---|---|---|
| About 60% or more | The calm base | Background `#F8F9FF`, surface containers `#F2F3FB` to `#E1E2EA`, white |
| Up to about 30% | The content and what is selected | Primary container `#D3E3FD`, secondary container `#D5E3FF`, secondary fixed dim `#B3C8EB` |
| Up to about 10%, all accents together | What to press, and what to notice | Primary `#0B57D0`, tertiary `#6B5778` with its container `#F3DAFF` |

It is a guide, not an exact target. A quiet screen can have 90% base. What must not happen: the accent grows past 10%. "If everything is highlighted, nothing is."

## 2. Which color for what
Ask these in order. The first "yes" decides.

| # | Question | Color | Examples |
|---|---|---|---|
| 1 | Is it the one main action, or a control that is on? | **Primary** | Main button, switch, checkbox, radio button, progress, text button |
| 2 | Is it a choice the person made? | **Secondary container** | Selected chip, segment, tab in the bottom bar, open days |
| 3 | Must the person notice this **one** point first? | **Tertiary container, small** | "Change" next to a date, "3 left" |
| 4 | Is it their work? | **Primary container** | A task, a day shift |
| 5 | Is it work of another kind? | **Secondary fixed dim** | A night shift, always with a moon |
| 6 | Is it time that is not work, or information? | **Surface container highest** | Break, sleep, tips |
| 7 | Does it have no time yet? | **No fill, outline** | Waiting tasks, tasks in a ready-made list |
| 8 | Everything else | **Surface** | Background, rows, a day off |

Error red is only for real errors and delete. A snackbar uses the inverse surface.

## 2b. The surface colors
| Role | Color | Job |
|---|---|---|
| Surface | `#F8F9FF` | Background |
| Surface container low | `#F2F3FB` | Bottom sheet |
| Surface container | `#ECEEF5` | Bottom bar, "Up next", menus, a day off, cards and rows to choose from |
| Surface container high | `#E6E8F0` | Search field, dialogs |
| Surface container highest | `#E1E2EA` | A break or sleep between tasks, a tip, an empty track |

- The darker ones are for one quiet block among blue ones. Several `#E1E2EA` cards together look dull, so **a group of cards or rows uses surface container `#ECEEF5`**.
- A neutral card gets life from a 40dp tile with its icon in tertiary container. A blue card has a white tile with a primary icon.

## 3. Rules for the highlight (tertiary)
1. **Small.** A pill, a badge, a button or an icon tile, up to 40dp tall. Never a block, a card or a row.
2. **One meaning on a screen.** Two highlights compete. If nothing needs attention, the screen has none, and that is fine.
3. **At most 2% of the screen.**
4. **Not a card color.** On a card, only the small icon tile may have it.
5. **Only on a surface color, never on light blue.** `#F3DAFF` on `#D3E3FD` is nearly the same lightness, so it does not stand out. On light blue use white with primary.
6. **Never alone.** It comes with a word or an icon, so it works without color too.

This is how Google uses it as well: in the Material time picker, the only tertiary part is the small AM/PM choice.

**One exception, approved earlier:** calendar events are purple blocks in Today and Calendar, because they are fixed points in the day. They stay under 8% of the screen. No other block may use that color.

## 4. The highlight on each page
In the order of the app flow.

| Page | The one point | How it looks |
|---|---|---|
| Privacy | "No account" | Its icon tile. The splash has none |
| Morning and evening | The day does not fit | "2 tasks don’t fit" pill. None in the evening |
| Today, when the day changes | None | The leave block has the break color |
| Focus | Time that does not fit | "15 m into Lunch" pill, or a 40dp strip "3 m over" under the block. None while all is well |
| Habits | None on the page. In a running routine: time that does not fit | "6 m into work" pill |
| Plan your week | None | The numbers 1 to 3 are primary on a white circle |
| Hours, Same and By day | None | |
| Hours, Rotating and 5 weeks | The day you are on | Pill with the day. The list below says "Today" in plain text, so there is only one |
| Tasks: board, grid, projects, archive, scan | None | Light blue for what comes first or is picked |
| Ready-made lists, all lists | None | Only the icon tiles on neutral cards |
| Ready-made lists, one list | The date, because every other date depends on it | "Change" button in tertiary container. "Now" marks what is late |
| Switch apps, Is this right? | How much is still missing | "3 left" pill in tertiary container |
| Switch apps, other steps | None | |
| Reminders | The one problem | A small icon tile. None when all is well |
| Widgets | The day does not fit | The Replan button. None when all is well |
| About | A new version | "Update available" label. Light blue "Up to date" otherwise |
| Settings | What needs fixing | The "Fix" or "Set up" label on that row. None when all is well |

## 5. Measured
Share of the screen by area, counted from the rendered pixels.

| Screen | Base (with text) | Blue content | Primary | Purple and tertiary | Purple before |
|---|---|---|---|---|---|
| Onboarding, first screen | 68% | 16% | 5% | 10.9% (events) |  |
| Today | 77% | 17% | 1% | 5.6% (events) |  |
| Tasks | 94% | 2% | 4% | 0.2% |  |
| Tasks, new plan | 70% | 27% | 2% | 0.3% |  |
| Task editor | 90% | 6% | 4% | 0.1% |  |
| Calendar, day | 80% | 12% | 0% | 7.9% (events) |  |
| Calendar, 3 days | 74% | 18% | 0% | 7.8% (events) |  |
| Insights | 92% | 6% | 2% | 0.3% |  |
| Hours, Same | 92% | 3% | 5% | 0.2% |  |
| Hours, By day | 72% | 23% | 5% | 0.2% |  |
| Hours, Rotating | 79% | 16% | 5% | 0.5% | 10% |
| Plan your week, step 1 | 77% | 18% | 5% | 0.3% | 11% |
| Plan your week, step 2 | 78% | 20% | 2% | 0.3% | 9% |
| Ready-made lists | 76% | 22% | 0% | 1.8% | 16% |
| One list | 93% | 0% | 5% | 1.6% | 14% |
| Switch apps | 82% | 18% | 0% | 0.6% | 9% |
| Switch apps, Is this right? | 97% | 0% | 2% | 0.5% | 17% |

Even screens without purple measure about 0.2 to 0.4%, because the smooth edges of text and icons are counted with it.

`FirstDay` (the first onboarding screen) and the event blocks are from before this rule.

## 5b. What the owner decided
| Tried | Answer |
|---|---|
| Tertiary container on whole blocks, up to 35% of a screen | The color is good, the amount is too heavy |
| Many grey cards together | Dull |
| All surface colors removed, white everywhere | No. The surface colors felt better. Bring them back and change only the points that were named |

## 6. In code
- Use roles, never hex: `MaterialTheme.colorScheme.tertiary`. `secondaryFixedDim` is in the Compose `ColorScheme` too.
- Make the choice once, in names that say the job: `PlannerColors.task`, `.nightShift`, `.rest`, `.attention`.
- With dynamic color the hues change, but the jobs stay the same. Check that day and night shifts can still be told apart, and keep the icons.
- Text on a fill always uses its `on` color. Contrast at least 4.5:1.

## Sources
[Material Web tokens](https://github.com/material-components/material-web/tree/main/tokens) (component colors, v0.192) · [Flutter ColorScheme](https://api.flutter.dev/flutter/material/ColorScheme-class.html) · [Android: Material 3 color](https://developer.android.com/develop/ui/compose/designsystems/material3) · [LogRocket: 60-30-10](https://blog.logrocket.com/ux-design/60-30-10-rule/) · [UX360: 60-30-10](https://ux360.design/60-30-10-rule/) · [Von Restorff effect](https://www.ux-guidelines.com/von-restorff-effect.html)
