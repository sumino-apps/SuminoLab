# UI_KIT.md: parts that every screen uses

> How the screens are built from the same few parts. For an AI that writes Jetpack Compose.
> **The design system is written in code by the owner.** The values here describe what is on the canvas. Use the names and tokens of the code when they exist. If the code and this file differ in a color, a corner or a size, the code wins. If they differ in structure or behavior, the feature file wins.
> Exact position, text and color of every element: `screens/`. Which color for what: `COLOR_RULES.md`.

## 1. Frame of every screen
- Stock Material 3, light scheme, Roboto, Material Symbols Outlined. Portrait, phone. Canvas size: 390 × 844 dp.
- Edge to edge. Status bar and gesture bar are drawn by Android, the content keeps clear of them with window insets.
- Side margin 24. Between sections 24. Inside a card 16. Small gaps 8. Between blocks of a day 4.
- One scroll for each screen. The bottom buttons stay, the list fades out softly above them.
- Text follows the phone's font size. Rows and buttons grow in height, they never cut text. Check 200%.

| Text | Material role | Where |
|---|---|---|
| 28/36 | headlineMedium | The one line that answers the question of the screen |
| 24/32 | headlineSmall | Title of a sheet or dialog |
| 22/28 | titleLarge | Name in the top bar |
| 16/24 medium | titleMedium | Section titles, card titles |
| 16/24 | bodyLarge | Rows, the line below the headline |
| 14/20 medium | labelLarge | Buttons, chips, names in blocks |
| 14/20 | bodyMedium | Second line of a row |
| 12/16 | bodySmall, labelMedium | Times, lengths, bottom bar |
| 45/52 | displayMedium | Time left in Focus and routines |

| Color role | On the canvas | Used for |
|---|---|---|
| surface | #F8F9FF | Background |
| surfaceContainerLow | #F2F3FB | Bottom sheets |
| surfaceContainer | #ECEEF5 | Bottom bar, menus, Up next, quiet cards, day off |
| surfaceContainerHigh | #E6E8F0 | Dialogs, search field |
| surfaceContainerHighest | #E1E2EA | Break, sleep, "Leave at", empty tracks |
| primary / onPrimary | #0B57D0 / #FFFFFF | Main button, what is running, "now" |
| primaryContainer / on | #D3E3FD / #041E49 | Task blocks, + button, day shift |
| secondaryContainer / on | #D5E3FF / #041C36 | Everything that is selected |
| tertiaryContainer / on | #F3DAFF / #251432 | Calendar events, and the one small highlight |
| tertiary | #6B5778 | "Now" and today's shift pill |
| secondaryFixedDim | #B3C8EB | Night shift |
| onSurface / onSurfaceVariant | #191C20 / #43474E | Text / second text and icons |
| outline / outlineVariant | #73777F / #C3C6CF | Outlined cards, chips / quiet borders |
| inverseSurface, inversePrimary | #2E3035, #A8C7FA | Snackbar and its button |
| error | #BA1A1A | Delete everything, wrong input. Nothing else |

## 2. Shared parts

Build these once in `core:ui`. Every feature file uses these names.

| Part | What it is |
|---|---|
| **TopBar** | 64 high. Tab pages: title at 24, ⋮ on the right. Other pages: arrow, X or chevron at the left, title after it |
| **BottomBar** | Four tabs, 80 high, icon and label: Today, Calendar, Tasks, Insights. The open tab has a filled icon in a secondaryContainer pill |
| **Headline** | headlineMedium plus one bodyLarge line in onSurfaceVariant. Both come ready from the ViewModel |
| **DayRow** | A time on the left (68 wide with the gap) and one item on the right: DayBlock, FreeRow or NowLine |
| **DayBlock** | See §3 |
| **FreeRow** | 48 high, text "1 h free", + icon at the end |
| **NowLine** | Time in primary, an 8 dot, a line 2 thick |
| **WaitingCard** | A task without a time: full width, outline 1, corner 12, at least 56 high, name, second line, circle. 8 between cards |
| **DoneCircle** | 24 icon in a 48 touch area: `radio_button_unchecked` / `check_circle` |
| **MainButton** | 48 high, full width, corner 24. With a second one: outlined on the left, both share the width, 16 between |
| **AddButton** | 56 square, corner 16, primaryContainer. Bottom right |
| **ChoiceChip** | 32 high to look at, 48 to touch, corner 8. Selected: secondaryContainer and a check icon |
| **Segments** | 40 high, corner 20, one outline around all. Selected: secondaryContainer and a check icon |
| **OptionSheet** | See §4 |
| **OptionRow** | 56 high (60 to 72 with a second line), icon at 24, text at 64 |
| **SwitchRow** | Icon, title, second line, switch. The whole row is the touch area |
| **Stepper** | Label, −, value, +. Buttons 48. Holding a button repeats ◆ |
| **ValueRow** | Icon, name, value on the right (editor) or below (Settings). A set value is primary in the editor |
| **MonthGrid** | 7 columns, cells 48 high, today outlined in primary, selected filled in primary |
| **Banner card** | A problem that stays: icon tile, title, text, one or two buttons |
| **SnackBar** | inverseSurface, corner 4, 48 high, one line and Undo. 16 above the buttons or the bottom bar |
| **EmptyState** | Headline and line at the top left like every page, never a centered picture |

## 3. A block of the day

| | Fill | Text | Mark at the end |
|---|---|---|---|
| Task | primaryContainer | onPrimaryContainer | Circle to finish it |
| Running task | primary | onPrimary | Circle |
| Event | tertiaryContainer | onTertiaryContainer | `event` |
| Break | surfaceContainerHighest | onSurface | `coffee` |
| "Leave at" | surfaceContainerHighest | onSurface | `directions_walk` |
| Small jobs | primaryContainer | onPrimaryContainer | `checklist` in a preview |
| Moved in a preview | primaryContainer | second line "1 h · was 4:00 PM" | `schedule` |
| Locked in a preview | primaryContainer | second line "· Locked" | `lock` |
| Done | no fill | onSurfaceVariant, name struck through | `check_circle` |
| Needs a new time | no fill, outline | onSurface, "· was 11:00 AM" | Circle, at the top, full width |

- Height = 56 + 0.4 for each minute above 30, up to 3 h. So 30 m = 56, 1 h = 68, 1 h 30 m = 80, 3 h = 116. Short blocks can still be tapped, long ones do not fill the screen.
- Corner 12, no shadow. Padding 16 at the sides, text starts 13 from the top. Name labelLarge, second line bodySmall.
- 4 between blocks. 16 if 10 to 29 minutes are free between them. From 30 minutes a FreeRow is shown.
- In the time grids of Calendar and in Focus, height really is time: see those files.
- **Not a button:** a block that cannot be tapped (fixed ones in a preview, days in the future) has no click at all. In `screens/` they are marked `[disabled]`. Do not grey them out.

## 4. Sheets, dialogs, menus
Which one for what, and how they close: `INTERACTIONS.md`.

- **Sheet:** surfaceContainerLow, corner 28 at the top, handle, 24 margin. Title headlineSmall, one line below it, then rows or a form, the main button last. Opens fully.
- **Form sheet:** field, chips, one hint line with an icon that says what will happen ("Fits today at 5:00 PM"), main button, then a text button "More details" if there is one.
- **Dialog:** surfaceContainerHigh, corner 28, 312 wide, text buttons at the right.
- **Menu:** surfaceContainer, corner 4, rows 48 with an icon.

## 5. Motion
- Blocks **move** to their new place (`animateItem`, shared bounds). They do not fade out and in. That is how people see what Replan did.
- Standard Material durations, about 300 ms for moves, 450 ms with a small overshoot when a block drops in during onboarding.
- Numbers in headlines change without animation.
- Animations turned off on the phone: everything goes straight to the end.
- Light haptic when a block is picked up, snaps to a new time, or a task is done ◆.

## 6. TalkBack
- A block says name, time, length and state: "Call the bank, 11:00 AM, 15 m". The words to use are in `screens/` after `says`.
- The headline is a heading. So are section titles.
- A row with a circle has two actions: open and "Mark done: Call the bank".
- What needs a drag or a long press is also in the sheet, and as a custom action.
- Never color alone: there is always an icon or a word too.

## 7. Texts
- US English, short, sentence case, no exclamation marks, no emoji. Talk to the user as "you". The app never calls itself "AI" or "smart".
- Say what happens, with numbers: "2 tasks go to a later day", "Lunch gets 30 m shorter."
- A button is a verb: Replan, Move 2 tasks, Make room. Never OK or Submit, except "OK" in the date and time dialogs and "Submit feedback".
- **Never write:** overdue, late (about a task), missed, failed, streak lost, unlimited, forever, "works offline", "100% private", "never miss a task", names of other apps.
- All texts are string resources with plurals. Times, dates and lengths come from one formatter (`LOGIC.md` §18).
- In the app use real typographic signs: ’ “ ” – …. The docs write ' and " because they are easier to type.
- The app name is one string resource. "Dayshift" is a working name.

## 8. States every page has
| State | How |
|---|---|
| Loading | Data is local, so usually nothing is shown. After 300 ms ◆: the frame of the page without content, never a spinner in the middle |
| Empty | A headline that says it, one line, one button. The texts are in each feature file |
| Permission missing | A banner card in the page. Everything else keeps working |
| Something failed (file, camera, no app for it) | A headline or sheet that says what to do next. Never an error code |
