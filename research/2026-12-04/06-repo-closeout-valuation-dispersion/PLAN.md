# PLAN — Bilateral Repo Default Closeout Valuation Dispersion
Design only. Market: US/European bilateral repo.

**Pipeline:** Capture Contract version and base currency, positions, quote sizes, timestamps, fills, costs and notice/valuation windows; normalize to agreement × security × quote timestamp × executable size; apply clock policy: Freeze contract and information available at authorized valuation time; later fills separate validation labels. Preserve release manifests, source version and rights. Use source-specific explicit unknown values rather than zero-filling.

**Baseline and candidate:** Build Last available midpoint with standard spread before Size-stratified quote interval and constrained signed valuation. Keep feature construction and available opportunity sets identical; advanced alternative Robust liquidation schedule with liquidity impact and price uncertainty only after baseline comparison. Decision output: Provide an independently reviewed range for contractual closeout amounts and valuation evidence.

**Implementation interfaces:** `adapters/repo_closeout_valuation_dispersion.py` → `schemas.py` (grain/units/time) → `baseline.py` → `model.py` → `policy.py` (constraints from SPEC) → `eval.py`. Each interface receives immutable as_of and config; no direct source retrieval during holdout scoring. Shared temporal joins, evidence and cost modules reuse across ideas.

**Risk-specific design:** Defaults rare; stressed trade sample selection; hypothetical bids not executable; legal terms differ. Require negative fixtures: Crossed/stale bids, missing agreement scope, sign reversal, invalid quote size, no market case. Holdout metric Absolute pricing error, interval coverage, audit evidence completeness; gate 15% lower error and 85–95% empirical coverage on independent episodes; zero unsupported legal valuations. Route missing evidence to BLOCKED, preserve failed runs.

**Cost and capacity:** Assume 400 independently reviewed valuation cases/year × $250 saved review cost = $100k/year; exclude unobserved default loss gains. Independent economic signoff required. Medium pending quote and contract access.
