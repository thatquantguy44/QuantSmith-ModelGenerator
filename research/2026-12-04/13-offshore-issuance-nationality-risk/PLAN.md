# PLAN — Offshore Corporate Issuance Nationality Misclassification Risk
Design only. Market: Latin America, Asia and developed-market corporate credit.

**Pipeline:** Capture BIS IDS residence/nationality series, maturities, currencies, FX and credit spread proxies, country GDP and rates; normalize to country × currency × maturity bucket × vintage quarter; apply clock policy: Use public BIS vintage release, not reference quarter; next eligible local market decision. Preserve release manifests, source version and rights. Use source-specific explicit unknown values rather than zero-filling.

**Baseline and candidate:** Build Residence-only debt ratio and macro controls before Hierarchical panel local projection using residence-nationality gaps. Keep feature construction and available opportunity sets identical; advanced alternative Multilevel currency valuation decomposition with robust missing-country shrinkage only after baseline comparison. Decision output: Improve country risk screening by mapping issuer nationality and currency before sovereign/sector credit limits.

**Implementation interfaces:** `adapters/offshore_issuance_nationality_risk.py` → `schemas.py` (grain/units/time) → `baseline.py` → `model.py` → `policy.py` (constraints from SPEC) → `eval.py`. Each interface receives immutable as_of and config; no direct source retrieval during holdout scoring. Shared temporal joins, evidence and cost modules reuse across ideas.

**Risk-specific design:** Nationality is parent domicile not guarantee; FX denomination not unhedged exposure; aggregate face values. Require negative fixtures: Offshore conduit scenario, currency valuation shock, zero denominator, no hedge assumption. Holdout metric Spread forecast MAE, rank stability, coverage, hedge-adjusted economic test; gate 10% out-of-sample MAE improvement and robust results under FX valuation adjustment; no trade without executable spreads. Route missing evidence to BLOCKED, preserve failed runs.

**Cost and capacity:** $150m illustrative credit exposure × 8 bps net annual risk-decision value = $120k; no assumption of access to every market. Independent economic signoff required. High for aggregate dashboard.
