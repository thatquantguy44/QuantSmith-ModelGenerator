---
name: wage-services-inflation
description: "Research Euro-Area Signed Wage Agreement Coverage and Services Inflation with point-in-time evidence and falsifiable evaluation."
---
# Skill — B11 — Euro-Area Signed Wage Agreement Coverage and Services Inflation
Trigger: Forward wage tracker signals have uneven coverage and can mislead services-inflation forecasts.
Prerequisites: source rights, decision clock, approved constraints and schema (wage tracker release vintage, coverage, smoothed/unsmoothed wages, HICP flash/final, productivity, country).
1. Verify After tracker public release, forecast future HICP; separate flash/final and freeze vintage; horizon coverage not realized wage data. and archive source/vintage.
2. Generate later agreement backfilled into old vintage; low coverage at far horizon; record expected negative outcome.
3. Build AR services inflation plus lagged wages with matched costs; implement Coverage-weighted hierarchical distributed lag only after baseline gate.
4. Evaluate MAE pp, interval coverage, country holdout stability; stress Coverage endogeneity, overlapping wage horizons and energy/tax effects.; compare Measurement-error state-space model with partial pooling only if justified.
5. Stop if ≥10% lower MAE vs both baselines; ≥80% empirical coverage for 90% interval; no one-country dependence is not satisfied. Preserve negative findings.
6. Emit claim ledger, run_manifest, metrics, limitations, reviewer decision. Proposed artifacts only.
Reuse qmg_core temporal, economics and evidence services. No private data or live actions.
