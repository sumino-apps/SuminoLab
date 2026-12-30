# CLAUDE.md: Dayshift

> Sumino Apps · Android · Rules and decisions of the owner, with dates. They win over every other doc. New to the project? Read `START_HERE.md` first.
> Write every new rule or decision here with its date.

## 1. Product
Android daily planner. Core loop: **plan → see if the day fits → Replan when it changes (preview, Apply, Undo) → Focus**.
There is never a red "Overdue" list.

## 2. Owner decisions
- **Dec 28, 2026:** The old app UI stays on one canvas page ("App UI"). The new design goes on separate pages.
- **Dec 28, 2026:** No paywall for now. No Pro label, limit or plan screen in the UI. (Dec 29 rules below)
- **Dec 28, 2026:** The design system is completed first, starting with color tokens. Keep the canvas clean: no tags, text notes or extra components.
- **Dec 28, 2026:** The design system colors (primary `#0B57D0`) are right. The App UI colors are on their own board, for comparison only.
- **Dec 29, 2026:** Research and the feature plan go in `docs/`, as in the other projects.
- **Dec 29, 2026: All features go into the app.** None are left out. List: `FEATURES.md`.
- **Dec 29, 2026: No paywall on any feature, ever.** Every feature is free. The paywall will only remove ads.
- **Dec 29, 2026: Ads and the paywall come together in V2.** Until then there is no setup for either: no screen, no setting, no SDK, no empty space kept for ads.
- **Dec 29, 2026: Revenue is decided later.** The paywall will offer "no ads" and nothing else.
- **Dec 29, 2026: Insights history stays free, however old it is.** History older than one year is not a paid feature.
- **Dec 29, 2026: Four new features are in:** Rotating hours, Plan your week, Switching from another app, Life admin lists. If the old UI does not have them, they are made in the new UI.
- **Dec 29, 2026: All docs are in English.** Older text in Hindi or Hinglish was translated.
- **Dec 29, 2026: The new UI is built page by page.** Each module has its own canvas page, with only the new UI. The order follows the app flow. The old screens are only on the "App UI" page, never next to the new ones (owner, Dec 29, 2026, once the new UI was done).
- **Dec 29, 2026: New UI means a new concept.** Do not copy the structure of the old UI, or the design of another project (such as Water Reminder). Each page comes from this app's own idea. The common rules (§3) still apply.
- **Dec 29, 2026: New concept, stock Material 3 components.** The flow can be different, but buttons, chips, cards, sheets, colors, text sizes and spacing always come from Material 3 and the Design System page. Nothing should feel extra to the user. Values are in §6.
- **Dec 29, 2026: The owner likes the "Your first day" onboarding.** No shadows on blocks and cards. Round corners, and neighboring cards have different colors.
- **Dec 29, 2026: Think through spacing, padding and margins on every screen.** Android's spacing rules do not have to be followed strictly. User experience comes first, and every screen is checked by eye.
- **Dec 29, 2026:** New features must be easy. No server, no paid API, no heavy setup. List: `NEW_FEATURES.md`.
- **Dec 29, 2026:** Do not build what a good open source library already does. Check `LIBRARIES.md` first.
- **Dec 29, 2026: Concept first, then UI.** For every screen: research it, decide how it should look and feel, write that down, and only then make it. See `SCREEN_CONCEPTS.md`.
- **Dec 29, 2026: The tertiary color is only for highlights, where they are really needed.** Small and light (tertiary container), such as "Change" or "3 left". Never a whole block. Surface colors stay and are used together, each for its own job, but no groups of dull grey cards. Colors follow 60 / 30 / 10. All rules: `COLOR_RULES.md`.
- **Dec 29, 2026: When the owner names a few points, change only those points.** Do not carry the change over to screens that were already approved.
- **Dec 29, 2026: The order follows the app flow, in the canvas and in the docs.** Splash and privacy first, then onboarding, then Today and what opens from it. A new page is put where the user meets it, never simply at the end. The list: `APP_FLOW.md`.
- **Dec 29, 2026: The old UI is on hold.** It stays on the "App UI" page, together with the 12 "New idea" boards. It has nothing to do with the app. Do not use it, do not change it.
- **Dec 29, 2026: The docs explain everything, so that any AI can build the app without questions.** One file for each feature with steps, taps, logic and texts, in English, without code. Code is written later in Android Studio, in Kotlin and Compose. The design system is made in code by the owner, so the values in the docs are a guide, not a law.
- **Dec 29, 2026: The owner sets the app name, the support address and the web addresses himself** in Android Studio. Do not ask.
- **Dec 29, 2026: Privacy and Settings follow Dual Camera and ScriptTake.** Privacy has one checkbox at the bottom, and Terms and Privacy Policy open in a Custom Tab, never as a screen. Settings is a plain, minimal list. Send feedback and About keep the same flow as there.
- **Dec 29, 2026: Every planned feature is in the UI.** Nothing is skipped without telling the owner. New features go into the page they belong to, not into new pages.
- **Dec 29, 2026: Widgets do only what needs no extra permission.**
- **Dec 29, 2026: Android phones only, portrait only, light theme only, for now.** No tablet, foldable or watch, and no dark screens on the canvas. The Theme option stays in Settings: dark is set up in the code, when there is code. In code: `android:screenOrientation="portrait"`. On screens of 600dp and more, Android 16 ignores the portrait lock (target API 36), so keep large screens out in the Play Console, or accept a stretched layout there.
- **Dec 29, 2026: No dead taps, no double buttons.** What looks like a button does something, and two buttons on a screen never do the same thing. Which surface to use, what Back does and what every tap does: `INTERACTIONS.md`. A new screen is added there before it is done.
- **Dec 29, 2026: Nothing advanced unless the owner asks for it.** Keep it simple, and write what is left out under "Not in this version".
- **Dec 29, 2026:** Build for users in Tier 1 countries. Every feature, item and text should suit them. See `TIER1_PLAN.md`.

## 3. Common rules (from the other Sumino projects)
- Market: US / Tier 1. Copy in US English, short, with no claims (no "works offline" or "100% private") and no brand names.
- Stock Material 3, light scheme, Roboto, Roboto Mono (times), Material Symbols Outlined.
- Status bar and gesture bar on every screen. Screen frames have square corners.
- One component per screen. State boards import it.
- Every state is designed: empty, loading, error, permission denied, differences between Android versions.
- 48dp touch targets. Undo for delete and move. A destructive action is never the main button.
- Ask for a permission at most twice, then show Open settings. Never ask a question before asking for a rating.
- V1 and V2 share one design. "Coming soon" appears nowhere.

## 4. Replan rules
1. Place tasks only inside working hours and after the current time.
2. Never on top of a calendar event, a break, a fixed-time task or a locked task.
3. Order: locked → time chosen by the user → due date.
4. Each task goes to the first gap it fits in completely. If today has no room, it goes to the next day.
5. Nothing moves before Apply. Every move shows the old and the new time. Undo after Apply.

In full: `LOGIC.md`.

## 5. Open questions
None that stop the work. Defaults that no screen shows are marked ◆ in the docs, and the owner may change them.
- **Name:** an app called "Dayshift: Team Time Zones" is on the App Store. The owner picks the final name.
- **minSdk 24,** as in the other apps. The earlier research said 26.

## 6. UI values (check every new screen against these)
Which color to use for what: `COLOR_RULES.md`.

| Item | Value |
|---|---|
| Background | `#F8F9FF`. Never a fully colored screen |
| Side margin | 24dp. 24dp between sections, 16dp inside, 8dp for small gaps |
| Heading | 28/36 regular. Text below it 16/24, `#43474E` |
| Main button | 48dp, full width, 24dp corners, text 14/20 medium |
| Dialog and small buttons | 40dp visible, 48dp touch |
| Chip | 32dp visible, 48dp touch, 8dp corners. Selected: `#D5E3FF` + check icon |
| Card | 1dp border `#C3C6CF`, 12dp corners |
| Block | 12dp corners, no shadow, text 14/20 medium, time 12/16. 20dp on the first onboarding screen |
| Running task | `#FFFFFF` on `#0B57D0` |
| Inside a block | 16dp on the sides, at least 56dp tall. Text and icon start on the same line at the top |
| Separate cards (such as "needs a new time") | Full width, 8dp apart |
| Blocks in a day | 4dp apart. 16dp when 10 to 29 m is free between them, and a "30 m free" row for 30 m or more |
| Between groups | About 24dp |
| Bottom buttons | The list fades softly as it reaches them, it does not stop hard |
| Shadow | Only where Material 3 has one: add button, menu, snackbar |
| Task | `#041E49` on `#D3E3FD` |
| Event | `#251432` on `#F3DAFF` |
| Break | `#191C20` on `#E1E2EA` |
| Night shift | Secondary fixed dim: `#041C36` on `#B3C8EB`, always with a moon |
| Highlight, at most one meaning on a screen | `#251432` on `#F3DAFF`: pill 24dp, button 40dp, icon tile 40dp with 12dp corners. Only on surface colors, never on light blue |
| Number 1 to 3 on light blue | `#0B57D0` on a white circle, 32dp in the list, 28dp in a block |
| Marks that say "now" | "Now" and today's shift: `#FFFFFF` on `#6B5778`, 24dp pill |
| Cards or rows to choose from | Light blue with a white icon tile, or `#ECEEF5` with a tertiary container tile |
| Progress track | `#E1E2EA` |
| Day off | `#43474E` on `#ECEEF5` |
| Task that lost its place | Border only, `#73777F`. Never amber or red |
| Bottom sheet | `#F2F3FB`, 28dp corners at the top, 56dp text fields |
