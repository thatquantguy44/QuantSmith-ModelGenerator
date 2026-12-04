# PLAN — US Inventory-Sales Disagreement and Earnings Margin Compression
Design only. Market: US manufacturing, wholesale and retail equities.

**Pipeline:** Capture Census inventories/sales, QFR financial tables, SEC filing revenue/cost of sales, sector mapping, earnings timestamps; normalize to sector × release month × issuer reporting quarter; apply clock policy: First release date only; September MTIS released November 17; never map quarter-end to availability; issuer fundamentals before decision. Preserve release manifests, source version and rights. Use source-specific explicit unknown values rather than zero-filling.

**Baseline and candidate:** Build Trailing issuer gross margin and sector growth before Mixed-frequency panel regression with sector random effects. Keep feature construction and available opportunity sets identical; advanced alternative State-space restocking vs involuntary inventory decomposition only after baseline comparison. Decision output: Adjust forward earnings margin estimates and flag excess inventory exposure.

**Implementation interfaces:** `adapters/us_inventory_sales_margin.py` → `schemas.py` (grain/units/time) → `baseline.py` → `model.py` → `policy.py` (constraints from SPEC) → `eval.py`. Each interface receives immutable as_of and config; no direct source retrieval during holdout scoring. Shared temporal joins, evidence and cost modules reuse across ideas.

**Risk-specific design:** Nominal price inflation, compositional changes, current-vintage revisions. Require negative fixtures: Use placebo future release, inflation shock, delisted issuer, missing COGS. Holdout metric Margin MAE, directional accuracy, calibration, cost-adjusted overlay; gate 10% holdout MAE improvement and sign stability across demand regimes; no lookahead. Route missing evidence to BLOCKED, preserve failed runs.

**Cost and capacity:** $100m assumed monitored book × 10 bps annual net margin-risk decision value = $100k; turnover and liquidity must be independently costed. Independent economic signoff required. Very high for public research prototype.
