---
name: us-inventory-sales-margin
description: "Design and evaluate US Inventory-Sales Disagreement and Earnings Margin Compression using point-in-time evidence and independently checked baseline."
---
# Reusable skill
Trigger: research request to adjust forward earnings margin estimates and flag excess inventory exposure.

1. Read SPEC/SOURCES and identify sector × release month × issuer reporting quarter; inventory approved Census inventories/sales, QFR financial tables, SEC filing revenue/cost of sales, sector mapping, earnings timestamps.
2. Enforce First release date only; September MTIS released November 17; never map quarter-end to availability; issuer fundamentals before decision. Freeze source versions and release manifest. Missing evidence -> BLOCKED.
3. Create negative fixture Use placebo future release, inflation shock, delisted issuer, missing COGS; verify economic and temporal invariants.
4. Build Trailing issuer gross margin and sector growth; test against synthetic cost scenario and feasible decisions.
5. Fit Mixed-frequency panel regression with sector random effects on train only; compare State-space restocking vs involuntary inventory decomposition only on preregistered validation.
6. Score Margin MAE, directional accuracy, calibration, cost-adjusted overlay on untouched holdout; apply 10% holdout MAE improvement and sign stability across demand regimes; no lookahead. Record negative/inconclusive outcomes.
7. Emit claim ledger, run manifest, evaluation report and HANDOFF; independent reviewer verifies numerical artifacts and permissions.

No execution authority or unrestricted data access. Reusable skill is a design document.
