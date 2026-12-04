# PLAN — Declared Disaster Exposure and Property Insurer Earnings Jump Risk
Design only. Market: US listed property/casualty insurers, reinsurance and equity options.

**Pipeline:** Capture FEMA declarations/assistance, insurer disclosed geographic premiums, reported catastrophe loss and announcement times, options prices if licensed; normalize to insurer × state × declaration vintage × reporting period; apply clock policy: Use first publication snapshot, not incident date; hold exposure weights from pre-event filing; label outcomes only after insurer report. Preserve release manifests, source version and rights. Use source-specific explicit unknown values rather than zero-filling.

**Baseline and candidate:** Build Nationwide event count plus trailing loss ratio before Exposure-weighted hierarchical event classifier. Keep feature construction and available opportunity sets identical; advanced alternative Partial identification of unknown regional exposure plus severity covariates when approved only after baseline comparison. Decision output: Set research alerts and earnings-event risk budgets for insurers with disclosed geographic exposures.

**Implementation interfaces:** `adapters/disaster_insurer_earnings_jump.py` → `schemas.py` (grain/units/time) → `baseline.py` → `model.py` → `policy.py` (constraints from SPEC) → `eval.py`. Each interface receives immutable as_of and config; no direct source retrieval during holdout scoring. Shared temporal joins, evidence and cost modules reuse across ideas.

**Risk-specific design:** Administrative declaration selection, geographic exposure incomplete, policy coverage/reinsurance unknown. Require negative fixtures: Zero exposure state, amendment lag, duplicate declaration, severity absent, delisted insurer. Holdout metric Brier, calibration, tail earnings error, option hedge economics; gate 10% Brier improvement; no declaration-to-insured-loss causal assumption; no trading claim without quotes. Route missing evidence to BLOCKED, preserve failed runs.

**Cost and capacity:** $60m illustrative insurer risk coverage × 10 bps annual net decision value = $60k; no presumed catastrophic loss avoidance. Independent economic signoff required. Medium; exposure and severity data gates.
