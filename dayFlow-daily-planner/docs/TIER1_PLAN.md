# TIER1_PLAN.md: Tier 1 users and revenue

> Dec 29, 2026 · Status: **owner decided on features. Revenue comes later.** What was decided is in §10.
> Question: how do we make this the best app for users in the US and other Tier 1 countries, and how does it earn the most?

## 0. TL;DR
1. **What we sell:** "When your day falls apart, fix it in one tap." Not a to-do list.
2. **Who it is for:** busy people in the US, aged 25 to 44, whose days do not go to plan.
3. **Revenue:** a paywall that only removes ads is the weakest option. Planner apps earn from subscriptions and lifetime purchases. My pick was option B in §3. **Owner's decision: A.** Every feature is free, and the paywall only removes ads.
4. **Date:** Microsoft To Do shuts down on June 30, 2027. We should be on Play by May 2027.
5. **iPhone earns more.** Android first, but keep the planning engine in pure Kotlin so it can run on iOS later.

## 1. What the data says
| Point | Number | Source |
|---|---|---|
| Largest market by consumer spending | US | Sensor Tower Q2 2026 (BYYD) |
| North America, revenue per install in 60 days (subscription apps, median) | Android $0.26, iPhone $0.65 | RevenueCat 2026 |
| Median prices in North America | $9.99 a month, $39.99 a year | RevenueCat 2026 |
| Download to paid | Play 0.9%, App Store 2.6% | RevenueCat 2026 |
| Productivity apps, yearly plans renewed after one year | 23%, the lowest category | RevenueCat 2026 |
| Productivity, Play cancellations because of cost | 44%, the highest category | RevenueCat 2026 |
| Play cancellations caused by failed payments | 32% | RevenueCat 2026 |
| Structured, iPhone revenue | ~$290K a month (one estimate). Sensor Tower: $100K to $500K in the US | ScreensDesign, Sensor Tower |
| US adults diagnosed with ADHD | 7.7%. Ages 25 to 34: 14.6% | CDC, 2025 |
| Play fee, US / UK / EEA | 15% (10% + 5% billing), on subscriptions and on one-time purchases up to $1M | Google, PricePush |

**What it means:** people renew less and cancel over price. So for a planner it makes sense to offer a **one-time lifetime price** next to the yearly plan.

## 2. Who it is for
| Group | Their problem | Our answer |
|---|---|---|
| **Main:** works in an office or from home, 25 to 44 | A meeting ran over and the whole day slipped | Replan, Something came up, Running late |
| Parents | School pickup, a sick child | Take the day off, Get ready + leave time |
| People who find it hard to stick to a plan (including ADHD) | They quit the app when they see a red overdue list | Never red, "Needs a new time", small steps |
| People leaving Microsoft To Do | They are looking for a new app | Paste a list, and import as soon as the export file format is out |

**Using the word ADHD:** use the words people use for the problem ("when your day falls apart"). Do not claim to treat ADHD or help with it. For health claims, Play asks for a disclaimer and the Health apps declaration.

## 3. Revenue: three ways

> **Decided by the owner on Dec 29, 2026: option A.** All features are free now. The paywall comes later and offers only "no ads". History older than 1 year stays free. The rest of this section is kept as background for that time. There is no work on it now.

| | What | Upside | Downside |
|---|---|---|---|
| A | Today's plan: everything free, ads, "Remove ads" | Best for reviews | Earns the least. A planner is open only briefly during the day, so few ads are seen |
| B (my pick at the time, not chosen) | All planning features free. A yearly or lifetime plan adds: no ads + themes, app icons, new widget looks, history older than 1 year | Keeps the "free planner" promise and still gives a reason to buy | Changes today's rule a little |
| C | Features such as recurring tasks, calendar and Replan are paid | This is how the market earns the most | We become the same as Structured. Our biggest difference is gone |

**What ads would earn:** if 10,000 US users open the app every day and each sees 3 native ads, about $2,400 to $4,000 a month. This is worked out from a planning range ($3 to $5 per 1,000), not from measured data. Numbers that developers have reported themselves are much lower.

**What subscriptions would earn:** about $2,600 in 60 days from 10,000 installs in North America (Android median). Those apps usually lock features, so expect less than this with B.

**Prices, first guess (to be tested):** $2.99 a month, $19.99 a year, $39.99 once. TimeLoop charges $39.99 a year and $129.99 once.

**Rules for ads (V2):**
- Never on: Today, Replan, Focus, reminders, widgets, onboarding.
- Native cards only: at the bottom of Tasks > Done, Insights and history.
- No full screen ads. In a planner they bring ratings down (my judgement).
- No ads in the first 7 days.
- A consent form is required in the EEA and the UK.

**For Play:** failed payments are 32% of cancellations, so keep grace period and account hold turned on.

## 4. Every feature, through a Tier 1 lens
| Feature | What changes |
|---|---|
| Onboarding | In the first 60 seconds, show a broken day getting fixed. No account |
| Today | Only the timeline, Day fit, Up next and Replan. Everything else is one level deeper |
| Board, priority grid, tags | They stay in the app, but are off by default. Open them from "More views" |
| Calendar | Week starts on Sunday in the US, on Monday in the UK and Germany. Local holidays come from the phone calendar |
| Time | 12 or 24 hour, from the phone setting. Events stay right when the time zone or daylight saving time changes |
| Hours | Different for each day. New: **Rotating hours** (below) |
| Weekly look back | "Plan your week" on Sunday. See below |
| Templates | For the US: Work from home, School day, Travel day, Move house, Tax time |
| Widget | Check on both Samsung and Pixel. Start with two sizes |
| Insights | One line of meaning first, then the chart. No guilt |
| Privacy | "No account needed", and a truthful Data safety form. No claims such as "100% private" |
| Accessibility | TalkBack, 200% font size, a tap option for everything that can be dragged |
| Rating | After the first Replan is applied and 3 days of use. Never on the first day |

## 5. New features, easy and without a server

**All four are in the app** (owner, Dec 29, 2026). Where they are: `FEATURES.md`.
| # | Feature | Why | Effort |
|---|---|---|---|
| 24 | **Rotating hours** ("4 on, 4 off", day, night, off) | 14.8% of US workers do not work a normal daytime schedule. Supershift has 1M+ installs and 4.8★, but it is a shift calendar. Ours would plan the day around the shift | S |
| 25 | **Plan your week** (Sunday) | "Sunday reset" is a well-known routine in the US. 5 minutes: look at what is left, fill the week, Apply | S |
| 26 | **Switching from another app** | The Microsoft To Do export is not out yet. Paste for now, import as soon as the format is known | S, then M |
| 27 | **Life admin lists** | Ready-made checklists for tax time, moving and holiday prep, with due dates | S |

## 6. Rules for text
| No | Yes |
|---|---|
| Overdue, Missed, Failed | Needs a new time |
| Productivity, optimize, AI-powered | Fits today, 3 h free |
| You broke your streak | Skipped a day. Pick it back up |
| Reschedule tasks | Move these |
| Colour, organise (in the US) | Color, organize. UK English goes in its own strings |

Start with US English. Then UK, Canada and Australia. German and Japanese only once people using the English version still come back after 30 days.

## 7. Store listing
- **Change the name first:** Dayshift is already a time zone app on the App Store, and "shift" makes people think of a nurse or duty calendar.
- **First line:** "A daily planner that fixes your day when it changes."
- **First 3 screenshots:** 1. The day breaks, 2. One tap, a new plan, 3. "3 h 5 m free". Take the day off comes next.
- The keyword "daily planner" is very hard for a new app. Start with: day planner with calendar, time blocking, replan my day, Microsoft To Do alternative (after a policy check).

## 8. When
| When | What |
|---|---|
| March 2027 | V1 phases 1 to 3, a small closed test in the US |
| May 2027 | Launch, with import |
| June 30, 2027 | Microsoft To Do shuts down |
| August 2027 | Back to school |
| V2: November 2027 | Ads and "Remove ads", before the New Year wave in January 2028 |

These dates are an estimate and depend on developer time.

## 9. How we know it is working
| Measure | Stop and think if it is |
|---|---|
| Used Replan or Day fit on the first day | Under 40% |
| Came back after 7 days | Under 15% |
| Came back after 30 days | Under 6% |
| Rating | Under 4.4 |

These are my starting targets, not market benchmarks. Do not add ads or the "Remove ads" payment before the 30 day number is healthy.

## 10. Decisions
| # | Question | Answer |
|---|---|---|
| 1 | Revenue: A, B or C (§3) | ✅ A, and later. Every feature is free. The paywall only removes ads. Old history stays free (owner, Dec 29, 2026) |
| 2 | Add features #24 to #27 | ✅ Yes, all four (owner, Dec 29, 2026) |
| 3 | The new name | ⬜ Still open |

## Sources
- RevenueCat, State of Subscription Apps 2026: https://www.revenuecat.com/state-of-subscription-apps (some numbers differ between two parts of the page, for example the global 60 day revenue for Play)
- Sensor Tower, Structured: https://app.sensortower.com/overview/1499198946?country=US
- ScreensDesign, Structured: https://screensdesign.com/apps/structured-daily-planner/
- BYYD, Sensor Tower Q2 2026: https://www.byyd.me/en/blog/2026/08/digital-market-index-q2-2026-key-mobile-app-market-trends-and-insights-from-sensor-tower/
- Clearhop, US ad ranges: https://clearhop.io/blog/how-much-do-apps-make-from-ads
- Google Play fees: https://android-developers.googleblog.com/2026/06/play-expanded-billing.html · https://pricepush.app/blog/google-play-subscription-fees-2026-real-math
- CDC, adult ADHD 2025: https://cdc.gov/nchs/products/databriefs/db577.htm
- BLS, work schedules: https://www.bls.gov/news.release/flex2.t07.htm
- Supershift: https://play.google.com/store/apps/details?id=app.supershift&hl=en_US
- Microsoft To Do: https://thetechhacker.com/2026/11/23/microsoft-to-do-shutting-down-export-alternatives/
- Play health policy: https://support.google.com/googleplay/android-developer/answer/16679511?hl=en
