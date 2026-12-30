# LIBRARIES.md: Open source libraries

> Dec 29, 2026. I cloned the GitHub repos and read their code and samples. Nothing is installed in the app yet, so a build test is still to be done.

## Decision
| Job | Use | How |
|---|---|---|
| Month, week strip, date picker, habit heatmap | **kizitonwose/Calendar** | Use it directly |
| Time grid for 3 days and a week | **Our own Composable**, learning from week-view-compose | Do not use the library directly |
| Progress bar, ring | **Material 3** | No extra library needed |
| Charts in Insights | **Vico** (`compose-m3`) | Use it directly |
| Reorder a list by dragging | **Reorderable** | Use it directly |
| Scan a list | **ML Kit Text Recognition** | On the phone, see `features/10-tasks.md` |

## Details
| Library | License | Version | minSdk | Stars | State |
|---|---|---|---|---|---|
| [kizitonwose/Calendar](https://github.com/kizitonwose/Calendar) | MIT | 2.10.1 | 23 | 5.6k | Code updated until Aug 2026 |
| [patrykandpatrick/vico](https://github.com/patrykandpatrick/vico) | Apache 2.0 | 3.4.0 | 24 | 3.2k | Updated in Dec 2026 |
| [Calvin-LL/Reorderable](https://github.com/Calvin-LL/Reorderable) | Apache 2.0 | 3.1.0 | to check | 1.4k | README read, code not read |
| [tlozovyi/week-view-compose](https://github.com/tlozovyi/week-view-compose) | Apache 2.0 | 1.0.0-rc8 | 24 | 0 | Only to learn from |
| [thellmund/Android-Week-View](https://github.com/thellmund/Android-Week-View) | Apache 2.0 | - | - | 193 | View based, no mention of Compose. Not used |

All of these licenses work for a free app and for an app with ads. With MIT and Apache, the license text has to be shown in the app: Settings > About > Licenses.

## 1. kizitonwose/Calendar
**How its UI is built:** the library only gives the logic (which day goes where, scrolling, snapping). We draw every day cell ourselves. It uses `LazyRow` inside. So our look stays fully ours.

| Our screen | Part of the library | Sample |
|---|---|---|
| One-week strip | `WeekCalendar` + `rememberWeekCalendarState` | Example 7 |
| Full month | `HorizontalCalendar` + `rememberCalendarState` | Example 3: month on top, that day's list below |
| Opening the month from the strip | Switch between the two with `AnimatedVisibility` | Example9PageAnimatedVisibility |
| A year of habits and focus | `HeatMapCalendar` | Example 6 |
| 5 weeks of shifts (Hours) | `HorizontalCalendar` with our own day cell | Example 3 |

**Keep in mind**
- It uses `java.time`. With minSdk 24, core library desugaring has to be on (needed below 26).
- I found nothing for screen readers in its code. Set it on every cell yourself: "Wed, December 30, 56% planned".
- When switching between week and month, move the other state to the right date first. Otherwise the title is wrong for a moment. Sample 9 handles this.
- The week starts from the phone's setting: Sunday in the US.
- Load only the visible month from Room, not 500 months.

## 2. Time grid: build our own
**Why not week-view-compose:** it is still a release candidate, has 0 stars and no screen reader support, and it draws the blocks on a Canvas that we cannot change. Our blocks, icons and fonts would not fit in it.

**What we learned from it**
| Item | Their way | Ours |
|---|---|---|
| Two events at once | Clashing events form a group, each goes to the first free column, columns are equal | Same |
| Drag | Long press, snaps to 15 min | Same, and see below |
| Drag at the edge | 15 min every 100 ms up or down, next day after 600 ms at the side | Same |
| Now line | Dot and line, only in today's column | Same |
| Blocked time | A part such as lunch, taps go to what is below | Break block |
| Zoom | Hour height with two fingers | Fixed 72 dp in V1, zoom later |

**What we do differently:** in theirs, a task can be dropped on top of any event. In ours, a task settles in the nearest free slot, and "Goes here" shows it while you drag.

**How to build it:** one `Layout` Composable that places each block by its day and time. Every block is a normal Composable, so TalkBack works. The math for overlaps and landing is pure Kotlin, with unit tests.

## 3. Material 3 progress
| Where | Component |
|---|---|
| How full a day is (under each date) | `LinearProgressIndicator(progress = { load })`, 24 x 4 dp |
| Focus timer | No ring. Our own block, one `Layout` (`features/05-focus.md`) |
| Habit, project, reading a file | `LinearProgressIndicator` |

- The wavy ones became stable in Material3 1.5.0 (Nov 18, 2026).
- When the value changes, animate it with `ProgressIndicatorDefaults.ProgressAnimationSpec`.
- Do not run a separate animation for all 42 dates, only for what changed.
- Always give text with progress. Do not tell it by color alone.

## 4. Vico
Used on the Insights page. The `compose-m3` module takes the colors of the Material theme by itself. There is also a `compose-glance` module for widgets.

- `CartesianChartHost` + `rememberColumnCartesianLayer` = the weekly bar chart.
- Give data in the background with `CartesianChartModelProducer.runTransaction`.
- Tooltip and scrolling are built in. Put one line of meaning above the chart: "Most done on Tuesday".
- It asks for a recent Compose version. Match its version with the BOM first.

## 5. What we do not use
| Library | Why |
|---|---|
| A separate timer or ring library | Focus has no ring, and Android counts the notification down by itself |
| A separate date picker | Material 3 has `DatePicker` |
| View based charts such as MPAndroidChart | Vico is in Compose |
| A CSV library for the import | A small parser is enough. If the files turn out harder than expected, look again |

## Before adding them
1. Add the three dependencies in an empty branch, make a release build and check the APK size.
2. Match the versions of the Compose BOM, Kotlin and Vico.
3. Open the month on an API 24 emulator to check desugaring.
4. Keep the versions fixed in `libs.versions.toml`.
