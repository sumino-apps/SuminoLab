# Dependency, Future Scope and Roadmap

Strategic assessment; no application source, `AndroidManifest.xml`, or runtime behavior was inspected.

## Platform & Technical Dependencies

| Layer | Dependency and possible failure | Business impact | Response |
| --- | --- | --- | --- |
| **Android Location & Geocoding** | Slow GPS lock indoors, urban canyons, or geocoder rate limits/offline gaps | Wrong/missing address on stamped photos; 1-star reviews | Use FusedLocationProvider smartly, show GPS accuracy indicator, cache/fallback gracefully |
| **Camera & Media Processing** | High-res bitmap OOMs, CameraX/Camera2 device quirks, video-stamping freezes | Crashes during capture/save | Audit memory-safe bitmap/Canvas handling and test on low-RAM devices |
| **Scoped Storage & EXIF** | Android 10–15+ MediaStore rules, Photo Picker, EXIF metadata preservation | Missing saved photos or stripped GPS tags | Use modern MediaStore / Photo Picker APIs cleanly |
| **Play Distribution & Policy** | Precise location (`ACCESS_FINE_LOCATION`), Camera, Data Safety, AdMob interstitial rules, 16KB page alignment, Target API | Store rejection or ad-serving limits | Audit manifest vs. Data Safety and Play policy before every release |

**Key Advantage:** Zero third-party social-media platform dependency.

## Future Scope by Priority

| Horizon | Scope | Validation required |
| --- | --- | --- |
| **Now** | Pull 90-day Play Console / AdMob baseline; audit GPS lock, high-res save stability, and ad pacing | Real-device test + Console metrics |
| **Next** | Polish the core field-worker journey (fast launch-to-capture, project/site naming, clean templates) | Repeat usage & D7/D30 retention |
| **Candidate backlog** | Sequential photo numbering, PDF site-report export, custom company logo/watermarking | Validate demand with 10–15 repeat users |
| **Defer** | Cloud sync/storage, team accounts, heavy AI features | Separate cost, privacy, and support-burden check |

## 30 / 60 / 90-Day Validation Plan

- **Days 1–30 (Baseline):** Pull 90-day metrics (retention, crashes/ANRs, revenue, refunds). Test GPS lock, batch-stamping, and high-res saves on real devices. Interview 10–15 repeat users.
- **Days 31–60 (Bounded Experiments):** Fix top stability/GPS-accuracy issues. Test one high-intent Pro/workflow improvement (e.g., project naming or clean template) and measure retention/conversion.
- **Days 61–90 (Decide):** Scale (ASO, UI polish, Pro features) if crash-free rate, retention, and unit economics are healthy; otherwise keep it lean as a low-maintenance portfolio earner.

## Proposed Investment Gates

Increase investment only when:
1. Crash-free sessions and ANR rates are within healthy Play Vitals thresholds.
2. Core capture + batch-stamping works reliably without GPS/OOM failures.
3. Net contribution (ads + IAP minus maintenance hours) is positive.
4. Play Policy, Data Safety, Target API, and 16KB page-size requirements are verified.
