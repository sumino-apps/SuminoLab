# Dependency & Roadmap: Niche Sport Multi-Phase Round & Progression Lab

## 1. Technical & Google Play Policy Dependencies
- **Foreground Timer Reliability:** Declare appropriate Foreground Service type (Android 14+ requires explicit manifest typing and notification; qualify cleanly as timer/media/workout cue service with live countdown notification) + WakeLock (`PARTIAL_WAKE_LOCK`) safely scoped only while a timer runs!
- **Audio Focus Hygiene:** Request `AUDIOFOCUS_GAIN_TRANSIENT_MAY_DUCK` briefly around bells/TTS callouts and abandon focus cleanly immediately after the cue ends so Spotify/podcasts return to 100% volume.
- **Play Policy Check:** Zero health/medical claims, zero background location, zero storage bloat (use SAF for CSV export & Camera only if user scans a coach's QR code—or Photo Picker QR decode!).

## 2. Phased Roadmap
1. **Phase 1 (Timing & Audio Spike — 1–2 Weeks):** Deterministic coroutine countdown engine (`SystemClock.elapsedRealtime()` drift-free!) + `AudioFocus` ducking + Android TTS cue queue.
2. **Phase 2 (MVP Timer Lab — 3 Weeks):** Nested compound interval editor, Combat + Hangboard starter templates, Landscape Mat-View full-screen mode.
3. **Phase 3 (Progression & Share — 1–2 Weeks):** Progression logs + charts, QR template import/export, CSV export, Play Billing.
