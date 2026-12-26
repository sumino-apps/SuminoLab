# Market Research, Feature Gaps & Ground Reality: DayFlow – Adaptive Daily Planner

## 1. Competitor Comparison & Exploitable Pain Points
- ***Motion* (`$29–$49/mo`, no free tier):** Strong autonomous rescheduling, **but** way too expensive for everyday individuals, lacks habit/Pomodoro workflows, and suffers clunky Android UX complaints.
- ***Morgen* (`$15–$30/mo`, 14-day trial only):** Clean calendar integration, **but** barebones native tasks and lacks a permanent free tier or habit tracker.
- ***TickTick* (`~$49.99/yr`, generous free tier):** Best Android tasks + habits + Pomodoro combo, **but** manual rescheduling only—no overbooked-day detection, no energy matching, and no adaptive slot finder.

## 2. Why `DayFlow`'s Spec Differentiators Win
1. **Realistic Day Warning ("You Scheduled 9h of Work for 5h Available"):** Stops users from building fantasy lists that fail every evening.
2. **1-Tap "Rebalance My Day" (Preview & Undo):** Automatically slots unfinished tasks into real free gaps between locked calendar events—without touching locked items and with instant 1-tap Undo!
3. **Routine Recovery Mode:** Missed your 60-minute morning workout? Suggests a 10-minute fallback routine so progress continues instead of triggering guilt churn.
4. **Energy-Aware Next Best Task:** Low afternoon energy -> surfaces quick 15-min admin tasks instead of deep coding blocks.

## 3. Ground Reality Check
- Keep scheduling algorithms **100% deterministic Kotlin code on-device**—instant `<5ms` preview with zero network lag and `$0` LLM API burn.
- Estimated vs. Actual task duration tracking quietly trains better realistic time estimates over time.
