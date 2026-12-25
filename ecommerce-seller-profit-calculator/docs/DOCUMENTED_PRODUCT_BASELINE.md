# Documented Product Baseline: Multi-Marketplace Seller Profit & Fee Calculator

## 1. V1 Core Scope (100% Offline-First, `$0` Server Cost)
1. **Marketplace Preset Engine (Editable):** Editable profiles for Amazon (FBA/FBM referral + fulfillment + storage), Etsy (`$0.20` listing + `6.5%` transaction + processing + `12%/15%` Offsite Ads toggle), eBay, Shopify, plus regional India templates (Flipkart/Meesho GST + shipping + COD RTO loss %).
2. **Forward & Reverse Calculators:**
   - **Forward Mode:** Selling Price + Shipping Charged -> Net Profit (`$/₹`), Net Margin `%`, ROI `%`, Total Fees Breakdown, Break-Even Price.
   - **Reverse Mode:** Target Net Profit or Target Margin `%` -> Exact Required Selling Price.
3. **Hidden-Cost Sliders:** Packaging, inbound freight, payment gateway %, Ad Spend / ACOS `%`, Tax/GST/VAT handling, and Expected Return/RTO `%`.
4. **SKU Margin Catalog & Comparison:** Save product cost sheets in Room, compare 1 SKU across multiple marketplaces side-by-side, and batch-import/export via CSV + clean Margin Summary PDF.
5. **Local + Google Drive SAF Backup:** Protect saved product catalogs across phone upgrades.

## 2. Deliberately Excluded from V1
- OAuth syncing with Amazon Seller Central / Etsy / Shopify APIs (avoids credential trust fears, token expiry bugs, and SaaS server hosting).
