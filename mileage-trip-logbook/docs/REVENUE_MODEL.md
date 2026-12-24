# Revenue Model and Unit Economics: Mileage & Trip Logbook

## 1. Cost Profile
- **Maps / Geocoding Cost Risk:** Reverse-geocoding every start/end point via paid cloud APIs eats margin if free users log unlimited trips. **Mitigation:** Use Android's built-in platform `Geocoder` first and cache Saved Places locally (`$0` cost), keeping Google Routes/Places API calls strictly optional or Pro-only.
- **Database Cost:** `$0/month` when local-first (Room + Google Drive SAF backup).

## 2. Recommended Monetization (Tier-1 Tax Focus)
- **Free Tier:** Unlimited **manual/1-tap foreground trips**, 25 auto-detected trips/month, basic monthly summary.
- **Pro Tax Subscription (`$4.99/mo` or `$39.99/yr` — undercuts *MileIQ*'s `~$13.99/mo` by 60%+):**
  - Unlimited auto-detected trips (Bluetooth / Activity Recognition).
  - IRS / HMRC / CRA / ATO audit-ready PDF & Excel/CSV tax logbooks.
  - Multiple vehicles, saved named locations, automated rules (e.g., M–F 9–5 auto-business).
  - Annual tax deduction estimate dashboard.
- **Optional One-Time "Tax Season Export Pass" (`$19.99`):** Captures drivers during tax-filing season who logged all year and only want to export their audit PDF once.
