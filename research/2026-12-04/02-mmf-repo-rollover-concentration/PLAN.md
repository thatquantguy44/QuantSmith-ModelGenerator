# PLAN — Money-Fund Repo Counterparty Rollover Concentration
Design only. Market: US money-market funding.

**Pipeline:** Capture N-MFP repo holdings, fund family, reported counterparty, maturity, collateral category, fund assets and release timestamp; normalize to fund series × repo counterparty × disclosed maturity bucket × filing vintage; apply clock policy: Use first public accession or later bulk download timestamp; monthly planning only, no real-time rollover prediction. Preserve release manifests, source version and rights. Use source-specific explicit unknown values rather than zero-filling.

**Baseline and candidate:** Build Total maturing reported repo dollars by bucket before Family-clustered rollover regression plus concentration stress. Keep feature construction and available opportunity sets identical; advanced alternative Hierarchical correlated withdrawal simulator with robust bounds for unidentified affiliations only after baseline comparison. Decision output: Diversify funding sources and prearrange replacement capacity before concentrated external maturities.

**Implementation interfaces:** `adapters/mmf_repo_rollover_concentration.py` → `schemas.py` (grain/units/time) → `baseline.py` → `model.py` → `policy.py` (constraints from SPEC) → `eval.py`. Each interface receives immutable as_of and config; no direct source retrieval during holdout scoring. Shared temporal joins, evidence and cost modules reuse across ideas.

**Risk-specific design:** Sparse snapshots omit intervening trades; fund family links imperfect; repo amounts may be reported at different granularity. Require negative fixtures: Treat missing family as unknown; simulate same gross maturity with two different concentrations; remove overlapping funds. Holdout metric Contraction forecast MAE, concentration, replacement liquidity cost, coverage; gate 10% MAE improvement; 90% nominal stress interval coverage checked; no unsupported fund-level renewal prediction. Route missing evidence to BLOCKED, preserve failed runs.

**Cost and capacity:** $1bn assumed funding × 2 bps annual avoidable replacement premium = $200k; only feasible substitute capacity counts. Independent economic signoff required. High for aggregate dashboard; private validation for actions.
