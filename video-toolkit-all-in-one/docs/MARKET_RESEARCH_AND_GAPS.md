# Market Research, Feature Gaps & Ground Reality: Video Toolkit – All-in-One Video Tools

## 1. Why Users Complain About *Video Panda* & *InShot*
- ***Video Panda*:** Great compression presets and before/after compare, **but** reviews hammer it for **unskippable full-screen ads**, **3-file free batch limit**, **slow encoding**, and **conversions failing if you switch apps**.
- ***InShot*:** Powerful creative editor, **but** places watermarks/paywalls on pro exports and feels bloated if someone simply wants to shrink a 400 MB clip down to 25 MB for email or blur a license plate.

## 2. Narrowed High-Value Spec Hooks Worth Keeping
1. **Share-Size Optimizer (Target MB Preset):** Pick *"WhatsApp 16 MB"*, *"Email 25 MB"*, *"Discord 10 MB"*, or custom MB -> computes exact video+audio bitrate from duration and shows **a 5-second quality preview sample before encoding the whole video**!
2. **Rock-Solid Background Queue (`WorkManager` + Foreground Notification):** Unlike *Video Panda*, users can lock their screen or reply to messages while a 5-minute video compresses reliably.
3. **1-Tap Privacy Export:** Blur faces/regions (`ML Kit` + manual drag box) + strip video metadata + compress in one reusable recipe.

## 3. Ground Reality Check
- Explicitly show **"Device-hardware bitrate estimates are approximate until export completes"** (as noted in the owner spec) and verify low-storage checks before starting encoding!
- Use **Photo Picker (`PickMultipleVisualMedia`)** exclusively so Google Play never blocks the build over `READ_MEDIA_VIDEO`.
