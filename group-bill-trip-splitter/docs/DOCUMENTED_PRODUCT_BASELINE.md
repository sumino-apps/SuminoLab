# Documented Product Baseline: No-Cap Group Bill & Trip Expense Splitter

## 1. V1 Core Scope
1. **Unlimited Groups & Daily Expenses:** Trip mode (start/end dates optional, trip currency) & Ongoing Roommate/Couple mode—zero 4-expense/day paywalls.
2. **Flexible Split Math:** Equal, Exact Amounts, Percentages, Shares (`2x` for couples), Multiple Payers on one bill, and Itemized Receipt Split (assign tax/tip proportionally).
3. **Debt Simplification Engine:** Graph-based minimum-transaction settlement toggle ("Simplify group debts") with partial settlement & payment history.
4. **Multi-Currency + Cached Exchange Rates:** Fast offline fallback rates + optional live rate fetch when online.
5. **Clean PDF & CSV Trip Export + Settle-Up Helpers:** Professional itemized PDF report (for *Tricount* switchers), CSV spreadsheet export, WhatsApp text summary, and regional UPI intent link generation.
6. **Optional V1 Offline Backup / V2 Cloud Group Sync:** Start with Room + Google Drive SAF `.splitbak` JSON archive (or add lightweight Firebase/Firestore group invite links + anonymous/web viewer once retention validates).

## 2. Deliberately Excluded from V1
- Bank-account linking, built-in fintech wallets, or promotional credit-card offers (*bunq*/*Tricount* bloat).
