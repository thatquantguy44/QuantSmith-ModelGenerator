# PLAN — Treasury Tax-Flow Reserve Drain and Repo Tail Alerts
Design only. Market: US secured dollar funding.

**Pipeline:** Capture Daily TGA receipts/outlays, H.4.1 reserve vintages, OFR repo rates, policy/calendar controls, bid/ask proxy; normalize to publication event × next eligible session; apply clock policy: DTS ordinarily next-business-day by 16:00 ET; H.4.1 Thursday afternoon; OFR cleared/tri-party lags; next available session only. Preserve release manifests, source version and rights. Use source-specific explicit unknown values rather than zero-filling.

**Baseline and candidate:** Build Calendar dummy plus lagged spread quantile before Quantile regression with flow surprise relative to rolling seasonal expectation. Keep feature construction and available opportunity sets identical; advanced alternative Mixed-frequency state-space quantile model with structural breaks only after baseline comparison. Decision output: Adjust next-session funding contingency buffer after public cash-flow surprises.

**Implementation interfaces:** `adapters/tax_flow_reserve_drain_repo_tail.py` → `schemas.py` (grain/units/time) → `baseline.py` → `model.py` → `policy.py` (constraints from SPEC) → `eval.py`. Each interface receives immutable as_of and config; no direct source retrieval during holdout scoring. Shared temporal joins, evidence and cost modules reuse across ideas.

**Risk-specific design:** Treasury cash flows endogenous to debt management; reserve data weekly, not intraday; calendar confounding. Require negative fixtures: Shift release forward illegally and require rejection; holiday lag; placebo unrelated cash categories. Holdout metric Pinball loss, coverage, false alarms, economic contingency cost; gate 10% lower held-out pinball loss and coverage within ±3 percentage points; risk alert only if tradability unverified. Route missing evidence to BLOCKED, preserve failed runs.

**Cost and capacity:** $1bn contingent funding × 1 bp annual avoided premium = $100k; validate substitute pricing and event frequency. Independent economic signoff required. High for lag-safe monitoring.
