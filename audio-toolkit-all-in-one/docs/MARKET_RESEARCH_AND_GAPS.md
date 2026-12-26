# Market Research, Feature Gaps & Ground Reality: Audio Toolkit – All-in-One Audio Tools

## 1. Competitor Friction Points (*AudioLab*, *Lexis*, *WaveEditor*)
- ***AudioLab* (`10M+`):** Feature-packed, **but** visually overwhelming dashboard, credit/paywall locks on AI stem separation, and occasional crashes on large video-to-audio files.
- ***Lexis Audio Editor* (`10M+`):** Clean recording/editing UX, **but** blocks **MP3 export** behind the paid upgrade and demands large local temp caches on long stereo tracks.
- ***WaveEditor* (Millions):** Great spectrograms and USB mic support, **but** intimidating for everyday users who just want to clean a lecture recording or cut a ringtone.

## 2. Smart Features From Your Spec That Truly Differentiate
1. **Voice-Note Rescue (1-Tap Guided Cleanup):** Reduce background hum + crop long silent pauses + normalize loudness with an instant **Before/After preview toggle**—magical for students and podcasters.
2. **Share-Size Optimizer:** Pick *"Fit under 16 MB (WhatsApp)"* or *"Fit under 10 MB (Email)"* -> automatically recommends bitrate/mono codec and warns if speech clarity drops too low.
3. **Reusable Audio Recipes:** Save a pipeline (`Trim Silence -> Normalize -> Convert M4A 96kbps`) once and batch-apply to future lecture recordings.

## 3. Ground Reality Check
- Always preserve original files non-destructively and check free device storage before decoding long 1-hour stereo WAV buffers.
- Keep `FOREGROUND_SERVICE_MICROPHONE` rock-solid during screen-off lecture recordings.
