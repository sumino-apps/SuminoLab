# Dependency, Future Scope and Investment Decision

Strategic assessment; no application source, manifest, SDK inventory or production backend was inspected.

Project Markdown documents WebView session capture, intercepted responses, feature repositories, API fallback work and local file downloads. This gives architectural context without verifying current code. Existing local creator tools provide a starting point for reducing dependency; they do not need to be rebuilt. See [Documented Product Baseline](DOCUMENTED_PRODUCT_BASELINE.md). [L1, L4, L5]

## What Depends on What

| Layer | Dependency and possible failure | Business impact | Response |
| --- | --- | --- | --- |
| Media access | Instagram controls availability, supported interfaces and permissions | Saving can stop even when InSaver's UI works | Use authorized access; state support limits; keep local workflows usable |
| Authentication | Documented WebView sessions and captured request context can expire or stop working | Login failures and trust/support costs | Verify actual integration and authorization; session presence alone does not prove permission or validity |
| Third-party retrieval vendor, if used | Vendor changes, quota, price, downtime or loss of upstream access | Additional concentration and margin pressure | Verify contract, permitted use, data practices, costs and exit options |
| Android sharing/storage | Input formats, URI access and OS lifecycle behavior | Broken import/export | Supported Android interfaces and functional testing |
| Play distribution | Policy, discoverability and billing rules | Acquisition or revenue interruption | Accurate listing, clear billing and verified compliance |
| Ad monetization | Demand, geography, consent, invalid traffic, ad-serving limits | Volatile yield | Cohort reporting and purchase/local-value alternatives |
| Solo maintenance | Upstream fixes compete with roadmap work | Hidden cost and burnout | Track maintenance hours and use investment gates |

Adding Facebook to Instagram may diversify a surface but not the parent-company dependency. Adding unrelated platforms increases integrations and policy obligations; it is not automatically resilience.

A paid retrieval API does not automatically confer Meta authorization, copyright permission, stable uptime, or durable economics. The reviewed project notes describe direct Instagram integration, not a confirmed paid retrieval vendor. Vendor dependency remains hypothetical and must not be presented as an existing expense.

## Official API Reality

Meta's Instagram Login API serves professional business/creator accounts, supports managing their presence and media, and does not require a linked Facebook Page. This is not documentation of a universal arbitrary-account downloader. [S8]

Possible future direction: an authorized workflow for participating professional users. Validate required permissions, review/access requirements, retention/deletion obligations, costs and exact capabilities before committing. Do not assume it replaces consumer-story browsing or every existing saving feature.

Instagram's terms restrict unauthorized automated access/collection even when logged out; its help center describes account restrictions related to scraping. Public visibility is not authorization. [S9]

The Markdown describes media-access mechanisms but does not establish current runtime behavior or platform authorization. A separate source/integration review is necessary before a compliance conclusion. Do not repeat old roadmap claims of guaranteed account safety or assume that throttling establishes authorization.

## Native Substitution

Instagram already supports eligible public-Reel downloads, subject to creator settings, with attribution/watermark and usage restrictions. A download option is not blanket commercial reuse permission. [S6]

Meta also invests in Edits and export workflows. A pivot into a generic video editor faces a different crowded market; it does not automatically solve differentiation. [S7]

The more controllable path is a narrow local workflow using owned or properly licensed inputs, including user-selected files. It can retain value during a remote-platform outage.

## Future Scope by Priority

| Horizon | Scope | Validation required |
| --- | --- | --- |
| Now | Complete recorded device checks for completed gap fixes; verify existing restore and disclosure flows | Verification evidence and actual failure/support outcomes |
| Next | Improve discovery and repeat use of one existing local-tool journey | Repeat use by target creators |
| Candidate backlog | Locked gallery, Quick Settings saving tile, highlight-cover set export | Explicitly unbuilt in docs; user demand and feasibility still needed |
| Status unknown | Custom collections, deduplication, presets, rights notes and local backup | Confirm implementation status before calling these gaps |
| Optional later | Authorized professional account integration | API feasibility and demand from actual professional users |
| Defer | More download platforms, cloud storage, AI generation, full editing suite | Separate business case and support-cost estimate |

Avoid duplicating every capability of other Sumino products. InSaver should own a coherent media workflow; optional handoffs to specialist apps can be tested later.

## 30/60/90-Day Validation Plan

Time ranges are planning windows, not development promises.

### Days 1-30: Establish the baseline

- Review 90-day aggregate economics, retention, support and failure data.
- Use the documented baseline; confirm unresolved current behavior only in a separately authorized source review.
- Investigate entitlement failures independently from download failures.
- Interview 12-15 users from contrasting cohorts.
- Identify one existing local tool with repeat demand.

### Days 31-60: Run bounded experiments

- Verify already completed reporting, login-copy, saved-location and audio-hint work before proposing further messaging changes.
- Test one local-media journey before building new tool categories.
- Compare ad presentation variants only after baseline and policy review.
- Keep one primary metric and predeclared retention/revenue guardrails per experiment.
- Use adequate cohort sizes and confidence intervals; a few purchases do not validate pricing.

### Days 61-90: Decide

Scale only if supported task completion, retention, contribution and maintenance burden justify it. Otherwise maintain the useful core, narrow unsupported promises, or reduce new investment.

Do not acquire more users into a materially failing journey.

## Metrics

North star: weekly users completing at least one supported, useful media task.

Supporting metrics:
1. Eligible task completion and separate all-attempt outcome mix.
2. D7/D30 retention by acquisition and job-to-be-done cohort.
3. Contribution per active user, purchase refunds and restore success.
4. Share of useful sessions completed without external media retrieval.

Operational guardrails: time to first success, user-visible failures by reason, crash-free sessions/ANRs, support cases per 1,000 active users, and maintenance hours.

Count cancellations, unsupported inputs and upstream outages separately. Do not improve apparent success by silently excluding failed eligible inputs.

Broken-link reporting already exists according to the gap tracker. Check existing telemetry before proposing additional events. Possible measurement categories are task start, completion, failure, local export and restored purchase; their current instrumentation is unverified. Collect only necessary coarse outcomes, not tokens, passwords, media bodies, usernames or full private URLs.

## Proposed Investment Gates

Evaluate these conditions against actual operating data before increasing investment.

- Consistent supported-task completion, with all-attempt outcomes visible.
- Sustained positive contribution after documented costs and maintenance time.
- Purchase restoration works in the supported account/device test matrix; no unresolved systemic entitlement issue.
- Evidence of repeat use for workflows independent of external retrieval.
- A sustainable maintenance and support burden based on recorded hours.
- No unresolved material access-rights, billing or distribution issue.

If these gates fail, cap new feature spending and investigate. If remote retrieval remains unauthorized or cannot be delivered reliably, stop expanding that path and validate a local/authorized alternative.

## Should the Owner Fully Depend on InSaver?

No, based on currently available evidence. Existing installs justify investigation, not income certainty. Financial resilience requires net earnings, expense coverage and reserves; public store data cannot establish any of these.

Even if profits become healthy, keep another revenue source whose core value does not depend on the same external media platform. A second Instagram downloader is not meaningful diversification. Other Android apps still share Play distribution risk, so diversification is partial.

Assess income dependence using actual household expenses, reserves, realized business profit, and the consequences of losing that income. These figures have not been provided.

If InSaver already supplies most income, reduce concentration gradually rather than abruptly abandoning a working business. Protect existing customers, measure profit, cap maintenance, and invest part of surplus in less-correlated products.

## Release and Policy Feasibility Gate

Google Play prohibits encouraging copyright infringement; a disclaimer alone does not establish compliant functionality or access rights. Copyright permission and platform access authorization are separate requirements. [S13]

For any later implementation:
- Verify manifest and actual SDK data flows before wording permission/privacy disclosures.
- Prefer user-selected media import via Photo Picker where appropriate. [S14]
- Current retrieved guidance lists API 36 for ordinary new Android apps/updates; recheck Console requirements at release. [S15]
- Verify 16KB compatibility for native libraries, including dependencies. [S16]
- Confirm billing, purchase restore, applicable consent, Data Safety, HTTPS, storage behavior, release/R8 operation and device stability.

These are future verification tasks, not claims that the current app passes or fails. No protected base-project changes are permitted.

