# Screen reference 01: Splash and privacy

> Made by a script from the finished boards. Behavior, logic and rules: `../features/01-splash-and-privacy.md`. How to read these lines: `README.md` in this folder.

## Splash
Board `StartApp.dc.html`

```text
button · says "Open the app" · fill surface · 0,0 390×844
text · "9:40" labelLarge onSurface · 20,4 28×16
icon · icon signal_wifi_4_bar onSurface · 318,4 16×16
icon · icon signal_cellular_4_bar onSurface · 338,4 16×16
icon · icon battery_full onSurface · 358,4 16×16
box · fill onSurface, r2 · 141,830 108×4
```

## Privacy
Board `StartApp-Privacy.dc.html`, state `privacy` of `StartApp`

```text
text · "9:40" labelLarge onSurface · 20,4 28×16
icon · icon signal_wifi_4_bar onSurface · 318,4 16×16
icon · icon signal_cellular_4_bar onSurface · 338,4 16×16
icon · icon battery_full onSurface · 358,4 16×16
box · fill primaryContainer, r36 · 24,64 72×72
  box · fill inversePrimary, r4 · 46,80 28×11
  box · fill primary, r4 · 46,94 28×11
  box · fill tertiaryFixedDim, r4 · 46,108 18×11
heading · "Your day, on your phone" headlineMedium onSurface · 24,160 342×36
text · "Good to know before you start." bodyLarge onSurfaceVariant · 24,200 342×24
box · fill primaryContainer, r16 · 24,248 342×96
  box · fill white, r12 · 40,276 40×40
    icon · icon smartphone primary · 48,284 24×24
  text · "Saved on this phone" titleMedium onSurface · 96,266 144×19
  text · "Your tasks, habits and times. Your phone’s own backup may keep a copy." bodyMedium onSurface · 96,290 236×36
box · fill surfaceContainer, r16 · 24,352 342×88
  box · fill tertiaryContainer, r12 · 40,376 40×40
    icon · icon no_accounts onTertiaryContainer · 48,384 24×24
  text · "No account" titleMedium onSurface · 96,376 82×19
  text · "No sign-up and no password." bodyMedium onSurface · 96,400 181×16
box · fill primaryContainer, r16 · 24,448 342×96
  box · fill white, r12 · 40,476 40×40
    icon · icon tune primary · 48,484 24×24
  text · "You decide what to allow" titleMedium onSurface · 96,466 177×19
  text · "Calendar and reminders are asked for later, when you use them." bodyMedium onSurface · 96,490 233×36
box · border 1 outlineVariant · 0,683 390×137
  checkbox · says "I accept the Terms of Service and have read the Privacy Policy" · 12,696 48×48
  text · "I accept the" bodyMedium onSurface | "and have read the" bodyMedium onSurface | "." bodyMedium onSurface · 64,700 302×40
    button · "Terms of Service" labelLarge primary struck · 140,702 106×16
    button · "Privacy Policy" labelLarge primary struck · 64,722 88×16
  button [disabled] · "Agree and continue" labelLarge onSurface 38% · fill onSurface 12%, r24 · 24,756 342×48
box · fill onSurface, r2 · 141,830 108×4
```

## Privacy, accepted
Board `StartApp-Accepted.dc.html`, state `accepted` of `StartApp`

```text
Like "Privacy", with these changes
+   checkbox [on] · icon check white · says "I accept the Terms of Service and have read the Privacy Policy" · 12,696 48×48
+   button · "Agree and continue" labelLarge white · fill primary, r24 · 24,756 342×48
- checkbox · says "I accept the Terms of Service and have read the Privacy Policy"
- button [disabled] · "Agree and continue"
```
