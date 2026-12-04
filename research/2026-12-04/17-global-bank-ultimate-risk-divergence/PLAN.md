# PLAN — Global Bank Ultimate-Risk Transfer Divergence
Design only. Market: Global banking claims, emerging and developed market credit.

**Pipeline:** Capture BIS consolidated banking series by risk basis, claims categories, reporting breaks, currency, sovereign/financial sector spreads; normalize to reporting banking system × counterparty country × quarterly vintage; apply clock policy: BIS public quarterly release only; verify risk-basis series definitions and same universe before comparison. Preserve release manifests, source version and rights. Use source-specific explicit unknown values rather than zero-filling.

**Baseline and candidate:** Build Immediate-counterparty claim share before Matched series panel with normalized risk-transfer difference. Keep feature construction and available opportunity sets identical; advanced alternative Robust hierarchical stress model with coverage and reporting-break bounds only after baseline comparison. Decision output: Adjust country stress concentration using both consolidated risk bases without assuming guarantees are complete.

**Implementation interfaces:** `adapters/global_bank_ultimate_risk_divergence.py` → `schemas.py` (grain/units/time) → `baseline.py` → `model.py` → `policy.py` (constraints from SPEC) → `eval.py`. Each interface receives immutable as_of and config; no direct source retrieval during holdout scoring. Shared temporal joins, evidence and cost modules reuse across ideas.

**Risk-specific design:** Aggregate reporting breaks, guarantees incomplete, nationality vs residence confusion. Require negative fixtures: Mismatched claim sector, zero denominator, reporting-system change, sign inversion. Holdout metric Country stress rank error, ES scenario sensitivity, coverage; gate 10% rank-error reduction; no comparison on mismatched universes; report bounds where data missing. Route missing evidence to BLOCKED, preserve failed runs.

**Cost and capacity:** $150m assumed country risk coverage × 6 bps annual net decision benefit = $90k; no systemic-loss attribution. Independent economic signoff required. Medium-high pending comparable risk-basis coverage.
