# PLAN — US Regional Propane Inventory Segmentation and Location Basis
Design only. Market: US Gulf Coast, Midwest, Northeast; commodity spreads.

**Pipeline:** Capture EIA regional propane stocks, location price quotes, transport proxy, temperature/calendar controls, revised release snapshots; normalize to PADD × weekly release vintage × location quote; apply clock policy: Use weekly publication timestamp, not week-ending date; hedge after release and quote refresh. Preserve release manifests, source version and rights. Use source-specific explicit unknown values rather than zero-filling.

**Baseline and candidate:** Build National stock z-score and seasonal basis before Location-pair error correction with regional stock shocks. Keep feature construction and available opportunity sets identical; advanced alternative Physical flow constrained state-space model with latent bottleneck only after baseline comparison. Decision output: Size regional price-basis hedges and procurement contingency limits.

**Implementation interfaces:** `adapters/propane_regional_basis.py` → `schemas.py` (grain/units/time) → `baseline.py` → `model.py` → `policy.py` (constraints from SPEC) → `eval.py`. Each interface receives immutable as_of and config; no direct source retrieval during holdout scoring. Shared temporal joins, evidence and cost modules reuse across ideas.

**Risk-specific design:** Stocks may not measure usable inventory; pipeline constraints unobserved; seasonal changes. Require negative fixtures: Swap PADD labels, no-flow bottleneck, publication lag, zero liquidity. Holdout metric Basis MAE, hedge RMSE, net cost, tail basis risk; gate 10% lower forecast/hedge error and nonnegative net hedge utility after spreads; block execution without location contracts. Route missing evidence to BLOCKED, preserve failed runs.

**Cost and capacity:** $50m annual hedge exposure × 20 bps net improved basis economics = $100k/year; capacity limited to regional contracts/physical volume. Independent economic signoff required. Medium; quote access required.
