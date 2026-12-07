---
name: futures-margin-repo-demand
description: "Research Treasury Futures Margin Shock to Repo Demand with point-in-time evidence and falsifiable evaluation."
---
# Skill — A02 — Treasury Futures Margin Shock to Repo Demand
Trigger: Variation margin on leveraged Treasury hedges may induce funding demand separately from price or issuance shocks.
Prerequisites: source rights, decision clock, approved constraints and schema (contract, signed category position, futures settlement price, multiplier, rate/volume vintage, issuance controls).
1. Verify Weekly COT after actual Friday publication; settlement and OFR releases after their published timestamps; forecast next five sessions. and archive source/vintage.
2. Generate Tuesday position observed only Friday; futures roll must not create cash loss; record expected negative outcome.
3. Build Historical repo volume and rate lags with matched costs; implement Quantile regression using signed margin shock proxies only after baseline gate.
4. Evaluate pinball loss, exceedance calibration, alert precision; stress COT categories do not identify basis trades; reverse causality and double counting.; compare State-space latent leverage with regime-dependent impulse responses only if justified.
5. Stop if ≥10% lower holdout 90th-percentile pinball loss at comparable coverage; robust excluding 2020 is not satisfied. Preserve negative findings.
6. Emit claim ledger, run_manifest, metrics, limitations, reviewer decision. Proposed artifacts only.
Reuse qmg_core temporal, economics and evidence services. No private data or live actions.
