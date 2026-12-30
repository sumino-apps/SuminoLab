# 16 · Widgets, shortcuts, tile: "The day on the home screen"

**In one line:** the same blocks as in Today, cut to the size of the widget.
**Question it answers:** "What now?" without opening the app.

**Rule (owner):** only what a widget can do without any extra permission. It shows, marks done and opens the app. Nothing runs in a widget.

| Widget | Sizes | What it shows |
|---|---|---|
| Up next | 2×1, 2×2 | The next task. ▶ opens it in Focus. The larger one adds the time |
| Today | 4×2, up to 4×4 and more | Free time, the next blocks, Add. Scrolls. More height shows more of the day |
| Add | 1×1 | Opens the task editor |
| App icon, long press | | Add a task, Focus, Habits, Calendar |
| Quick Settings tile | | "New task". Opens the task editor, on a locked phone after unlocking |

## 1. Where it starts and ends
Placed by the user from the widget list of the phone. Every tap opens a page of the app, except the circles, which work right there. What Back does then: `../INTERACTIONS.md` §6.

## 2. Screens
| Screen | Board | State |
|---|---|---|
| All sizes | `WidgetHome.dc.html` | the component itself |
| Today, large | `WidgetHome-Large.dc.html` | `large` of `WidgetHome` |
| Too full | `WidgetHome-Full.dc.html` | `full` of `WidgetHome` |
| All done | `WidgetHome-Done.dc.html` | `all` of `WidgetHome` |
| Before the first day | `WidgetHome-New.dc.html` | `fresh` of `WidgetHome` |
| App icon shortcuts | `WidgetHome-Shortcuts.dc.html` | `quick` of `WidgetHome` |
| Quick Settings tile | `WidgetHome-Tile.dc.html` | `tile` of `WidgetHome` |

Every text, icon, color and size on them: `../screens/16-widgets.md`.

## 3. The states of the Today widget

| State | Title | Content |
|---|---|---|
| Normal | 1 h 50 m free | The next blocks with time, name, length. Tasks have a circle |
| Too full | 2 tasks don't fit | Button Replan. The tasks without a place come first, outlined, "45 m · needs a new time" |
| All done | All done today | The first things of the next work day, "Tomorrow, 30 m" |
| Day off | Day off | The first thing on the next day |
| Before onboarding is finished | Build your first day | "It takes about a minute. Then your day shows here." Start |

**Up next widget:** "Up next", the name, and on the larger one "11:00 AM, 15 m" and ▶. When all is done: "Tomorrow", the first thing, no ▶.
**Add widget:** + and "Task". **Shortcuts:** Add a task, Focus, Habits, Calendar. **Tile:** "New task" with the app name below.

## 4. Every tap

| Tap | Result |
|---|---|
| Title of the Today widget, a block | Today |
| Circle | Done, right there. Again: not done |
| Replan | Today with the new plan open |
| + , Add widget, tile, shortcut Add a task | The task editor. After Add the app closes again |
| Up next: the card | Focus, "What's next?". All done: Calendar, tomorrow |
| ▶ | Focus, running with this task |
| Start | Onboarding |

## 5. Logic
The headline, the order of blocks and Up next come from the same functions as in Today (`../LOGIC.md` §6 and §13). Only blocks from now on are shown. A block that has a new place is shown there at once.

## 6. Conditions
| When | What happens |
|---|---|
| Tap a circle | Done, right there. Tap again to undo |
| Tap ▶ | Focus opens in the app with this task. The timer runs there, not in the widget |
| Calendar access is not allowed | Only tasks and breaks are shown. The widget never asks for it |
| The day does not fit | "2 tasks don't fit" and Replan, which opens the preview. The widget never moves anything by itself |
| All done | "All done today", then the first things tomorrow |
| Day off | "Day off" and the first thing on the next day |
| Before the first day is built | "Build your first day" with Start |
| Large text on the phone | Fewer blocks, never cut text in the buttons |

## 7. Data
**Reads:** the plan of today and the next work day. **Writes:** done and not done.

## 8. Android notes
- Jetpack Glance, `SizeMode.Responsive` with the sizes above. `LazyColumn` for the list.
- Update after every change in Room, and at the start and end of each block with `AlarmManager.setWindow()`, which needs no permission. A few minutes late is fine here.
- Corners: `system_app_widget_background_radius`, 28dp before Android 12. A real preview for the widget picker, with a name and a short description.
- `updatePeriodMillis` 30 minutes only as a safety net. Set up again after a reboot, a new time zone or a restored backup.
- Shortcuts: static, `shortcuts.xml`, 4 at most.
- Tile: `TileService`, no permission for the user to grant. It has no state, so it is always shown as off. People add it from the edit page of Quick Settings.

## 9. Done when
- [ ] The widget and Today show the same headline within a second after a change.
- [ ] A circle works while the app is not running.
- [ ] All sizes from 2×1 to 5×5 look right, with 200% font too.
- [ ] After a restart, an update and a restored backup the widget is filled without opening the app.
- [ ] It works without calendar and notification permission.

## 10. Not in this version
- Dark widgets. They come with the dark theme.
- The lock screen (`../FEATURES.md`, #23). Only some phones allow widgets there, and it would show task names to everyone. Switched off with `not_keyguard`.
- Starting, pausing or showing a running timer in the widget. It would need a service in the background and the notification permission.
- Widgets for habits and Insights.
