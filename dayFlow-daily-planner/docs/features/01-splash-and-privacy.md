# 01 · Splash and privacy

**In one line:** three blocks fall into line, then one honest page with one checkbox, and the user starts.
**Question it answers:** "What is this, and what does it do with my things?"

## 1. Where it starts and ends
| Opens from | Goes to |
|---|---|
| App icon, first start | Splash > Privacy > Onboarding (02) |
| App icon, every later start | Splash > Today (03) |
| Widget, notification, shortcut, tile | Splash > that page. Before the first start is finished: the first start |
| Back on the privacy page | Leaves the app |

## 2. Screens
| Screen | Board | State |
|---|---|---|
| Splash | `StartApp.dc.html` | the component itself |
| Privacy | `StartApp-Privacy.dc.html` | `privacy` of `StartApp` |
| Privacy, accepted | `StartApp-Accepted.dc.html` | `accepted` of `StartApp` |

Every text, icon, color and size on them: `../screens/01-splash-and-privacy.md`.

## 3. Layout
**Splash.** Drawn by Android, not by a composable. Background `surface`. Icon: three rounded bars, light blue, surface tone, light blue. Motion 600 ms: the bars start tilted and apart, and end as three parallel bars, one below the other. No app name, no brand image.

**Privacy, top to bottom**
1. Headline "Your day, on your phone", below it "Good to know before you start."
2. Three cards, 8 apart, each with an icon tile of 40 on the left, a title and one line of text. Fills alternate: primaryContainer with a white tile, surfaceContainer with a tertiaryContainer tile, primaryContainer with a white tile. The middle one ("No account") is the only highlight.
3. Free space. The text part scrolls if the font is large.
4. A bar at the bottom: checkbox with the sentence, below it the button "Agree and continue", 48 high.

The words "Terms of Service" and "Privacy Policy" in the sentence are links. The checkbox and the rest of the sentence are one touch area.

## 4. Step by step
1. The app starts. Read from settings: the accepted version of the terms, and if onboarding is finished. Keep the splash only until this is known.
2. Terms not accepted, or a newer version that needs a new yes → Privacy. Accepted, onboarding not finished → Onboarding. Both done → Today.
3. The box is empty, and the button is off.
4. The user ticks the box → the button is on.
5. Tap the button → save the accepted version and the time, go to onboarding. Privacy is removed from the back stack.

## 5. Every tap
| Tap | Result |
|---|---|
| Checkbox | On or off. The button follows it |
| Terms of Service, Privacy Policy | Custom Tab. Back returns, and the checkbox stays |
| Agree and continue | Onboarding. Saved, so this page never comes back |

Back, sheets and dialogs follow `../INTERACTIONS.md` §2 and §3 unless it is written here.

## 6. Conditions
| When | What happens |
|---|---|
| First start | Splash, privacy, onboarding, Today |
| Later starts | Splash, then Today. The privacy page never comes back |
| The app was closed on the privacy page | It is shown again, with the box empty |
| The box is empty (always at first) | "Agree and continue" is off. The box is never ticked for the user |
| Tap Terms of Service or Privacy Policy | Opens the page in a Custom Tab. Back returns here, and the box stays as it was |
| No browser supports Custom Tabs | The link opens in any browser. If there is none, a message with the address |
| Back on the privacy page | The app closes. Nothing was saved |
| Updated from an older version | No privacy page, unless the policy changed in a way that matters. Then one message in Today with a link |
| Opened from a widget, a notification or a shortcut | Splash, then that page. Before the first start is finished: the first start |
| Animations are turned off on the phone | The icon stands still |
| Android 7 to 11 | The same icon through the AndroidX library, without the motion |
| No connection | The box and the button still work. The two pages show the error page of the browser |

## 7. Data
Reads and writes settings only: accepted terms version, time of acceptance, onboarding finished. No database access before the box is accepted.

## 8. Android and Compose notes
- `androidx.core:core-splashscreen`, `installSplashScreen()` in the one activity. No activity of its own, and no waiting time added.
- Icon without a background: 288dp, everything important inside a circle of 192dp. Motion: animated vector, 600 ms (at most 1,000).
- Keep the splash only until the first DataStore value is there (`setKeepOnScreenCondition`).
- Links: `CustomTabsIntent` from `androidx.browser`, with the colors of the app. It needs no permission.
- `terms_accepted_version` in DataStore. Ask again only when the number of the terms goes up.
- **Needed from the owner:** the two web addresses. The policy has to match the Data safety form in the store. If an SDK is added (crash reports, ads in V2), it changes. Consent for ads is a separate question then (Google UMP), never this box.
- The checkbox row: `toggleable` on the whole row with `Role.Checkbox`. The links are `LinkAnnotation` inside the text, so TalkBack finds them.

## 9. Done when
- [ ] A cold start shows the icon at once and no white flash after it.
- [ ] Privacy is shown exactly once. Killing the app on the page brings it back with an empty box.
- [ ] The button cannot be used with an empty box, also not with TalkBack or a keyboard.
- [ ] Both links open and Back returns with the box unchanged.
- [ ] It works on Android 7 and with 200% font size.
- [ ] No permission is asked.

## 10. Not in this version
A consent for data use (there is none that needs it), a language choice, a slide show about features.
