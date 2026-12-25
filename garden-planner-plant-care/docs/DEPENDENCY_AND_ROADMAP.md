# Dependency and Roadmap: Visual Garden Bed Planner & Unlimited Plant Care

## 1. Technical & Play Policy Dependencies
- **Core Stack:** Kotlin 2.x, Jetpack Compose (Material 3 + custom drag-and-drop `Canvas` grid for beds), Room (plant catalog, beds, grid cells, care events, harvests), Photo Picker (`PickVisualMedia`), `WorkManager` / `AlarmManager` (`POST_NOTIFICATIONS` on Android 13+), `PdfDocument`.
- **Play Policy Compliance:** Pure zero-risk offline hobby app—uses Photo Picker (no broad media permissions), zero location/health/AI policy friction (use simple coarse hardiness-zone selector instead of asking runtime GPS!).

## 2. Phased Roadmap
1. **Phase 1 (Plant Care & Encyclopedia MVP — 3–4 Weeks):** Bundled crop/houseplant Room DB + custom variety creator, adaptive watering/care reminders (`Watered` / `Soil Damp +2d`), plant photo timeline.
2. **Phase 2 (Visual Bed Grid & Pro — 3 Weeks):** Interactive garden bed planner with companion-planting checker, seasonal crop-rotation history, PDF map export, Drive SAF backup, One-Time Pro Billing.
