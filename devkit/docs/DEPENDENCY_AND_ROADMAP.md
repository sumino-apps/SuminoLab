# Dependency, Future Scope and Roadmap

Strategic assessment based on `D:\DevKit` Markdown docs; application source code was not directly inspected.

## Platform & Technical Dependencies

| Layer | Dependency and possible failure | Business impact | Response |
| --- | --- | --- | --- |
| **Large Payloads & ReDoS** | >50 KB JSON/XML/APK parsing blocking Main thread; catastrophic backtracking in Regex | ANRs or UI jank | Offload `core/engine/` to `Dispatchers.Default`/`IO`; enforce 500ms Regex coroutine timeout |
| **SAF & Clipboard Privacy** | Background clipboard access triggers OS/Play scrutiny; SAF URI persistence | Privacy distrust or file-open errors | Explicit user-tapped `Paste` only; standard `OpenDocument`/`CreateDocument` |
| **AGP 9 + KSP (`2.2.10-2.0.2`)** | R8 release shrinking breaking `kotlinx.serialization` or Room | Release crashes | Test R8 release build (`optimization.enable = true`) before shipping |

## 30 / 60 / 90-Day Plan

- **Phase Complete & Launch:** Finish workspace engines (`A–G`), test large JSON/APK performance + R8 release build, and publish cleanly.
- **Days 1–90 Post-Launch:** Monitor Play Console installs, D7/D30 retention, and Tier-1 vs. Tier-3 country mix before deciding whether to keep 100% free or introduce an optional ad-free `$9.99` Lifetime Pro pack.
