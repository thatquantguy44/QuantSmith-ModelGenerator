# PLAN — Fund Securities-Lending Yield Opportunity Attribution
Design only. Market: US registered funds.

**Pipeline:** Capture Fund holdings and NAV, actual reported lending revenue from applicable annual filings, fund type, fee sharing if disclosed, closures; normalize to fund series × fiscal year × holding disclosure vintage; apply clock policy: Annual filing first-public time; holdings snapshots only as publicly available before forecast; validate matching fiscal period and units. Preserve release manifests, source version and rights. Use source-specific explicit unknown values rather than zero-filling.

**Baseline and candidate:** Build Style median lending revenue per NAV before Hierarchical partial pooling and composition-adjusted residuals. Keep feature construction and available opportunity sets identical; advanced alternative Partial identification of lendable fraction with uncertainty decomposition only after baseline comparison. Decision output: Identify which lending programs merit deeper mandate or execution diligence without ranking managers unfairly.

**Implementation interfaces:** `adapters/fund_lending_yield_attribution.py` → `schemas.py` (grain/units/time) → `baseline.py` → `model.py` → `policy.py` (constraints from SPEC) → `eval.py`. Each interface receives immutable as_of and config; no direct source retrieval during holdout scoring. Shared temporal joins, evidence and cost modules reuse across ideas.

**Risk-specific design:** Unobserved restrictions and revenue conventions; N-CEN schema gap; reporting selection and survivorship. Require negative fixtures: Delisted funds, zero-report versus missing, fiscal year shift, no-holdings counterfactual. Holdout metric Weighted MAE, interval coverage, residual stability, matched-style error; gate 10% MAE improvement in held-out fund families; no attribution to fee or utilization without actual supporting data. Route missing evidence to BLOCKED, preserve failed runs.

**Cost and capacity:** Assume $250m confirmed addressable assets × 4 bps annual incremental net fee = $100k; public residuals alone cannot justify this realization. Independent economic signoff required. High for exploratory benchmark; conditional for recommendations.
