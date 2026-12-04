# PLAN — Euro-Area Bank Lending Standards and SME Equity Credit Sensitivity
Design only. Market: Germany, France, Italy, Spain; European equities and credit.

**Pipeline:** Capture ECB survey actual/expected standards, balance sheet debt mix, earnings release, rates, sector returns; normalize to issuer × country × quarterly release vintage; apply clock policy: Use October 27, 2026 Q3 release only after dissemination; firm debt composition available from preceding public filing; next-session earliest action. Preserve release manifests, source version and rights. Use source-specific explicit unknown values rather than zero-filling.

**Baseline and candidate:** Build Country and sector macro logistic model before Hierarchical panel logit with credit supply/demand separation. Keep feature construction and available opportunity sets identical; advanced alternative Shift-share IV with pre-period exposure and sensitivity to instrument validity only after baseline comparison. Decision output: Adjust country/sector risk budgets for firms dependent on bank credit.

**Implementation interfaces:** `adapters/euro_sme_credit_standards.py` → `schemas.py` (grain/units/time) → `baseline.py` → `model.py` → `policy.py` (constraints from SPEC) → `eval.py`. Each interface receives immutable as_of and config; no direct source retrieval during holdout scoring. Shared temporal joins, evidence and cost modules reuse across ideas.

**Risk-specific design:** Credit demand and supply confounded, bank dependence selection, four quarterly observations/year. Require negative fixtures: Lead BLS placebo, low-bank-dependence negative control, country holdout. Holdout metric Brier score, calibration, earnings risk, net risk-adjusted overlay; gate 10% Brier improvement and stable effect across held-out countries; report associations if causal assumptions fail. Route missing evidence to BLOCKED, preserve failed runs.

**Cost and capacity:** $100m illustrative overlay × 12 bps annual net decision improvement = $120k, after turnover/FX; no alpha assumed until test. Independent economic signoff required. High for macro risk dashboard.
