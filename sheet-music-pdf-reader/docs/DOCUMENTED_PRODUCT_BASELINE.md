# Documented Product Baseline: Android Sheet Music Reader & PDF Setlist Stand

## 1. V1 Core Scope (Tablet-First, Zero Ads, `$0` Server Cost)
1. **High-Speed PDF Score Engine (`PdfRenderer` + Pre-Render Cache):** Pre-renders adjacent pages off-main-thread for instant 0ms flips, single-page / 2-up landscape / vertical scroll / **Half-Page Turn** modes, and **Auto-Margin Crop**.
2. **Stage Markup (`androidx.ink`):** Low-latency pen, highlighter, eraser, text boxes, and quick musical symbol stamps (fermata, sharp/flat/natural, repeat cues) saved per-layer non-destructively (with flattened PDF export option).
3. **Setlist & Library Manager:** Room metadata (Composer, Key, Tempo/BPM, Genre, Difficulty, Tags), drag-and-drop gig Setlists, instant search, and repeat/coda jump buttons ("Link Measure A -> Measure B").
4. **Hands-Free & Stage Tools:** Bluetooth HID pedal mapping (`PageUp/Down`, arrows, Space, custom key capture), visual flashing Metronome, Pitch Pipe, and linked local MP3 practice playback per score.
5. **Open Portable Backups:** SAF `.zip`/Google Drive backup storing raw PDFs + non-destructive annotation sidecars (`JSON`/flattened PDF export).

## 2. Deliberately Excluded from V1
- Paid sheet-music storefront (*Musicnotes* licensing) or mandatory cloud sync servers.
