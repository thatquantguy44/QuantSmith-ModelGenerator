# PLAN — Index Reconstitution Borrow-Imbalance Event Study
Design only. Market: US equity lending.

**Pipeline:** Capture Membership list vintage, old/new weights, historical float, shares on loan, available shares, fee, eligible locate requests, prices; normalize to security × announcement vintage × session; apply clock policy: At 08:00 ET use previous disseminated membership lists and prior-close loan snapshots; December 4 evening update unavailable this morning; decision before market open. Preserve release manifests, source version and rights. Use source-specific explicit unknown values rather than zero-filling.

**Baseline and candidate:** Build Trailing 20-session utilization by security before Local matched event panel with signed flow proxy and pretrend tests. Keep feature construction and available opportunity sets identical; advanced alternative Regression discontinuity near index thresholds with heterogeneous effects and uncertainty-aware reservation only after baseline comparison. Decision output: Reserve or release lendable shares around announced membership changes.

**Implementation interfaces:** `adapters/index_reconstitution_borrow_imbalance.py` → `schemas.py` (grain/units/time) → `baseline.py` → `model.py` → `policy.py` (constraints from SPEC) → `eval.py`. Each interface receives immutable as_of and config; no direct source retrieval during holdout scoring. Shared temporal joins, evidence and cost modules reuse across ideas.

**Risk-specific design:** Index eligibility endogeneity and float changes; AUM proxies not actual flows; sparse independent events. Require negative fixtures: Placebo announcements; reverse signed flow; exclude final-list edits from earlier runs. Holdout metric MAE, utilization calibration, eligible fill rate, net fee opportunity cost; gate 10% lower MAE on held-out reconstitutions and noninferior eligible fill rate; zero inventory violations. Route missing evidence to BLOCKED, preserve failed runs.

**Cost and capacity:** Illustration: $500m eligible inventory × 3 bps annual captured incremental revenue = $150k; actual opportunity capped by verified available shares and fee elasticity. Independent economic signoff required. High conditional on licensed history.
