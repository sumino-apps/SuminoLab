# Calorie & Nutrition Calculator: Go / No-Go & Investment Decision

> **Context:** Pre-build concept for an Android **Calorie & Nutrition Calculator**. No code or UI has been built yet.

## 1. Go / No-Go Decision
**Verdict: Conditional NO-GO as a full *MyFitnessPal*/*Yazio* diary clone — Conditional GO ONLY as a fast, zero-bloat Macro/BMR/Indian+Regional Meal Calculator or AI-photo macro estimator (if paired with an open/licensed food DB like USDA + OpenFoodFacts).**

- **Why NO-GO as a general food diary:** *MyFitnessPal* (20.5M+ foods), *Lose It!* (`50M+`, 47M+ foods), and *Yazio* (`100M+`, `4.6★`) spent **10+ years** building massive verified barcode & regional food databases. Without an accurate local/regional food DB (especially Indian *roti/dal/sabzi* or packaged barcodes), users immediately uninstall on Day 1.
- **Why Conditional GO if narrowed:** Users hate *MyFitnessPal*'s `$80–$100/yr` price + dirty crowdsourced entries and *Yazio*'s barcode paywalls + pop-up spam. A clean **BMR/TDEE + Macro Calculator + Fast Offline Food Logger** (using free USDA FoodData Central + OpenFoodFacts + ML Kit Barcode) has low server cost if kept focused.

## 2. Pros & Cons
- **Pros:** Huge evergreen fitness/weight-loss demand (`50M+–100M+` leaders); free *Yazio*/*MFP* paywall anger (even barcode scanning was paywalled in *Yazio*/*MFP* updates!).
- **Cons:** **Food database gap** is the #1 product killer; heavy **Google Play Health Apps Policy** compliance (Nutrition & Weight Management declaration + medical disclaimer); cloud "snap photo to count calories" AI APIs cost `$0.01–$0.05/scan`.

## 3. Market Features: What Works vs. What Is Useless Bloat
- **What Works:** Accurate BMR/TDEE & protein/carb/fat calculator, **free barcode scanner** (OpenFoodFacts + ML Kit), fast "Copy yesterday's breakfast" / saved custom meals, clean intermittent fasting timer (*Yazio*'s hit feature), and optional Health Connect sync.
- **What Is Useless Bloat / Bad:** Crowdsourced unverified food entries with 10x wrong calories (*MFP*'s top complaint), aggressive full-screen upsell pop-ups before logging breakfast, unrequested social newsfeeds, and inaccurate "1-photo magic calorie guess" AI (fails on hidden oil/ghee/portion sizes).

## 4. Investment Decision
**Do NOT build a full food-diary clone unless you first solve the Food Database source (USDA + OpenFoodFacts + curated regional meals).** If you want a fast win, build a focused **Offline Macro, TDEE & Meal-Prep Calculator + Free Barcode Scanner** first, validate Day-7 retention, and avoid cloud AI food-photo burn for free users.
