# Documented Product Baseline

This baseline reconciles Markdown documents from `D:/IsSave-Sumino`. Application code, manifests, build files, checkout screens and runtime behavior were not inspected. References L1-L9 are in [Sources](SOURCES.md).

Completed means documented as implemented, not independently tested in this research. A pending device check does not turn an implemented feature into a missing feature.

## Existing Capabilities

| Capability | Documentary evidence | Research treatment |
| --- | --- | --- |
| Post, Reel, carousel, story and highlight saving; shared-link handling | README, download-engine notes and market research [L1, L5, L7] | Existing core; measure supported-case success, do not propose a new downloader |
| Download queue, pause/resume/retry and gallery controls | README and download-engine notes [L1, L5] | Existing; correctness and recovery remain validation topics |
| Profile folders, caption copying and caption sidecars | Local market research and download-engine notes [L5, L7] | Existing organization capabilities; current defaults are not established |
| Bookmarks, frequent profiles, saved posts and archived stories | UI map and local market research [L7, L9] | Existing; local collections must not be confused with Instagram saved collections |
| Profile Reels tab, HD profile-picture viewer and audio hub | Completed premium-roadmap phases [L3] | Existing; do not list as new premium features |
| Relationship inspector and progressive paging | Completed tracker and modernization plan [L8] | Existing; source completeness and platform access remain verification concerns |
| Grid maker, panorama splitter, square fit, safe-area tools, caption formatter, fonts and hashtag tools | README and local market research [L1, L7] | Existing tool suite; an older redesign backlog does not prove absence |
| EXIF Cleaner and Highlight Cover | Phase 2 explicitly records both as shipped [L4] | Existing local tools; device pass remains open in that document |
| Subscription products, lifetime purchase, premium state and restore flow | Billing notes and gap tracker [L2, L6] | Existing monetization; prices and revenue are unknown |
| Rewarded unlocks for bulk/daily limits, tools and Reels audio | README completion entry [L1] | Existing documented monetization; live placement details are not verified |

## Completed Gap Fixes with Follow-Up Checks

The specific market-gap tracker [L2] records these as done:

| Implemented change | Remaining item recorded in the tracker |
| --- | --- |
| Broken-link report action | Device verification |
| Queue Reels video/cover downloads before interstitial display | Device verification; rewarded audio remains a separate flow |
| Revised login trust copy | Privacy-policy/Data Safety cross-check and translation review |
| Completion notification with saved folder and Open action | Device verification |
| Repost with credit | Device verification |
| Missing-audio hint | Device verification |
| Automatic premium restore on startup | Already present; no new implementation requested |

These belong in a verification checklist, not the missing-feature backlog. Public complaints can motivate checks but do not establish that these features are absent or still broken.

## Explicitly Unbuilt or Deferred

- Locked gallery and Quick Settings saving tile: explicitly not started in the gap tracker [L2]. Validate demand before prioritizing either.
- Highlight-cover set export: explicitly described as an unbuilt idea [L4].
- Standalone local video-to-audio conversion, Story Splitter and Frame Grabber: scaffolded tools were removed from the tools phase [L4]. Existing Reel audio retrieval is a different capability; verify the intended scope before proposing a replacement.

User-defined local collections, deduplication, reusable export presets, rights notes and portable local backup are research candidates, not confirmed absences. The reviewed Markdown does not establish their current implementation. Profile folders and Instagram saved collections already cover parts of organization.

## Conflicts and Evidence Boundaries

- Older ad notes describe Yandex and coins. README later records legacy-network/coin removal followed by Unity fallback and rewarded unlocks. Do not copy an old network waterfall or coin economy into the current business model.
- A premium roadmap lists a splitter redesign as pending, while README and the tools documentation describe working creator tools. Treat the pending entry as redesign history.
- The original relationship plan is unchecked, but its implementation tracker and modernization plan record completion. Use the completed records for feature presence.
- The session-refresh plan has open tasks, while README records recovery guidance and retry work. Recovery exists in the documented history; exact completion of every planned detail is unresolved.
- Local research contains third-party earning estimates and assertions of superiority or guaranteed safety. They are not adopted as verified findings. More fallback paths do not establish a measured advantage, and local processing does not establish platform authorization.

No application or source-project Markdown was changed during this reconciliation.
