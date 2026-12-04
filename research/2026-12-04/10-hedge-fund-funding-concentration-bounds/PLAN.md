# PLAN — Hedge-Fund Financing Concentration Partial-Identification Monitor
Design only. Market: US hedge funds and global dealer financing.

**Pipeline:** Capture OFR Form PF aggregate leverage/counterparty metrics, SCOOS credit terms, sponsored repo aggregates, stress target; normalize to public release vintage × aggregate segment × quarter/month; apply clock policy: Only monthly/quarterly public release vintage; no bilateral reconstruction or current-position claims. Preserve release manifests, source version and rights. Use source-specific explicit unknown values rather than zero-filling.

**Baseline and candidate:** Build Trailing aggregate gross leverage percentile before Linear/conic partial-identification bounds and stress flag. Keep feature construction and available opportunity sets identical; advanced alternative Distributionally robust correlated funding scenarios with break detection only after baseline comparison. Decision output: Flag periods when aggregate funding vulnerability bounds widen enough to warrant scenario review.

**Implementation interfaces:** `adapters/hedge_fund_funding_concentration_bounds.py` → `schemas.py` (grain/units/time) → `baseline.py` → `model.py` → `policy.py` (constraints from SPEC) → `eval.py`. Each interface receives immutable as_of and config; no direct source retrieval during holdout scoring. Shared temporal joins, evidence and cost modules reuse across ideas.

**Risk-specific design:** Aggregate definitions change, rare events, mixed frequency and ecological fallacy. Require negative fixtures: Two latent allocations with same marginals; wide-bound negative control; missing segment. Holdout metric Stress recall at fixed false alarm rate, bound width, calibration, lead time; gate 10pp better stress recall at same alert rate over independent holdout episodes or classify inconclusive; no point exposures. Route missing evidence to BLOCKED, preserve failed runs.

**Cost and capacity:** Monitoring efficiency scenario: 8 analysts × 1h/week × 48 weeks × $150 = $57.6k/year ceiling; use $55k annually, no avoided systemic-loss claim. Independent economic signoff required. High for public risk monitor; low for individual exposures.
