# Dependency and Roadmap: Multi-Marketplace Seller Profit & Fee Calculator

## 1. Technical & Play Policy Dependencies
- **Core Stack:** Kotlin 2.x, Jetpack Compose (Material 3 interactive sliders, breakdown stacked bar charts via Compose `Canvas`), Room (SKU catalog, custom marketplace presets), SAF CSV parser/exporter, `PdfDocument`.
- **Play Policy Compliance:** Pure zero-permission offline utility—no dangerous runtime permissions, no financial brokerage APIs, no AI/location/health risks, 100% 16KB-safe pure Kotlin/AndroidX.

## 2. Phased Roadmap
1. **Phase 1 (Core Math & Editable Presets — 2–3 Weeks):** Verified forward + reverse pricing solver (`BigDecimal` currency precision!), editable Amazon/Etsy/eBay/Shopify + India Flipkart/Meesho presets, breakdown chart.
2. **Phase 2 (SKU Catalog, Compare & Pro — 2 Weeks):** Room saved SKU library, side-by-side platform compare, ACOS + RTO return-rate simulator, CSV import/export, PDF summary, Drive SAF backup, Play Billing One-Time Pro.
