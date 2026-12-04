# PLAN — 13F Reported Ownership Crowding and Liquidity Exit Sensitivity
Design only. Market: US equity long-only institutional ownership.

**Pipeline:** Capture 13F original/amended holdings, CUSIP/issuer, corporate actions, manager reporting relationships, market spreads/ADV and delistings; normalize to manager × security × accession × public time; apply clock policy: Actual accession dissemination; quarter-end holdings not immediately public; no inferred current shorts; freeze latest available report. Preserve release manifests, source version and rights. Use source-specific explicit unknown values rather than zero-filling.

**Baseline and candidate:** Build Institutional ownership share and ADV before Sparse overlap graph with stale-vintage confidence weights. Keep feature construction and available opportunity sets identical; advanced alternative Dynamic low-rank ownership overlap and stress propagation bounds only after baseline comparison. Decision output: Size liquidity-risk budgets for crowded long holdings after disclosures become public.

**Implementation interfaces:** `adapters/13f_ownership_exit_sensitivity.py` → `schemas.py` (grain/units/time) → `baseline.py` → `model.py` → `policy.py` (constraints from SPEC) → `eval.py`. Each interface receives immutable as_of and config; no direct source retrieval during holdout scoring. Shared temporal joins, evidence and cost modules reuse across ideas.

**Risk-specific design:** 13F missing shorts, derivatives and nonreporting institutions; double-counted managers, corporate actions. Require negative fixtures: Same gross ownership different overlap, confidential omission, stale amendment, delisted issue. Holdout metric Tail loss pinball, market impact prediction, calibration, capacity; gate 10% lower tail pinball loss after lag controls; no causal forced-sale claim; net risk utility nonnegative. Route missing evidence to BLOCKED, preserve failed runs.

**Cost and capacity:** $100m illustrative monitored equity book × 8 bps annual avoided impact = $80k; no assumption of realizable sales from old holdings. Independent economic signoff required. High public graph; execution needs quotes.
