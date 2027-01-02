# Market Research, Feature Gaps & Ground Reality: Offline Storage Hygiene & Large-Media Shrink Lab

## 1. Real-Life Storage Pain Points
1. **4K Videos & Chat Media Silently Eat Phones Alive:** A handful of `4K/60fps` clips consume `10–25 GB` rapidly; users get forced into monthly cloud storage upgrades (`Google One`) or painful manual deletions.
2. **Existing Cleaners Can't Shrink Originals:** Free cleaners only tell users to *delete* videos completely rather than shrinking them cleanly from `800 MB` down to `95 MB` while keeping them playable in the gallery!
3. **Play Store Trust & Scam Fatigue:** Users distrust ad-spam "RAM Booster" cleaners with fake gauges and invasive permissions.

## 2. Exploitable Feature Gaps (Policy-Safe Scope)
- **Before/After Video Space-Saver Preview (`Media3 Transformer`):** Shows real estimated savings (`"Shrink 10 largest videos -> Reclaim 6.4 GB"`) while preserving creation timestamps and visual clarity.
- **Safe "Keep Original Until Verified" Trash/Archive Flow:** Never hard-deletes originals silently; routes replaced videos through Android's OS `MediaStore.createTrashRequest` confirmation so accidental loss is impossible.
- **Perceptual Near-Duplicate & Burst Triage:** Groups nearly identical burst selfies/screenshots locally by pHash sharpness score, highlighting the sharpest frame to keep.
- **Zero Cloud Upload Guarantee:** `0 bytes` leave the device (`no INTERNET` needed for core scanning/shrinking).

## 3. Ground Reality Check
- Notice overlap check: if another toolkit focuses on single video conversions or individual photo compression, this concept ONLY justifies standalone existence as a **Gallery-Wide Storage Reclamation Scanner ("Biggest Space Hogs + Burst Cleaner + Batch Shrink")**!
