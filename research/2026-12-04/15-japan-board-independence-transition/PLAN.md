# PLAN — Japan Board Independence Transition and Capital Allocation Persistence
Design only. Market: Japan equities.

**Pipeline:** Capture JPX board composition reports, original publication time, ownership, financials, capex, delisting records, local returns; normalize to listed company × governance report version × fiscal period; apply clock policy: First visible report after nightly update; archive historical versions, never reconstruct from latest-only search; next local session. Preserve release manifests, source version and rights. Use source-specific explicit unknown values rather than zero-filling.

**Baseline and candidate:** Build Lagged ROIC and industry medians before Staggered matched event study with pretrend diagnostics. Keep feature construction and available opportunity sets identical; advanced alternative Doubly robust cohort-specific treatment effects and selection sensitivity only after baseline comparison. Decision output: Identify governance transitions for fundamental research and risk-adjusted cash-flow monitoring.

**Implementation interfaces:** `adapters/japan_board_independence_transition.py` → `schemas.py` (grain/units/time) → `baseline.py` → `model.py` → `policy.py` (constraints from SPEC) → `eval.py`. Each interface receives immutable as_of and config; no direct source retrieval during holdout scoring. Shared temporal joins, evidence and cost modules reuse across ideas.

**Risk-specific design:** Reverse causality; company self-selection, translation lag, JPX latest-version search bias. Require negative fixtures: Future director disclosure placebo, unchanged boards, delisted companies, translation mismatch. Holdout metric ROIC/capex MAE, pretrends, effect persistence, net overlay; gate 10% MAE gain and acceptable pretrends; no causal claim under failed overlap or identification. Route missing evidence to BLOCKED, preserve failed runs.

**Cost and capacity:** $100m hypothetical research coverage × 8 bps annual net decision value = $80k; transaction and FX constraints apply. Independent economic signoff required. Medium-high subject to archived Japanese reports.
