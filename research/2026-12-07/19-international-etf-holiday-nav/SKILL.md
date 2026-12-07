---
name: international-etf-holiday-nav
description: "Research International ETF Holiday Fair-Value Hedge Error with point-in-time evidence and falsifiable evaluation."
---
# Skill — B19 — International ETF Holiday Fair-Value Hedge Error
Trigger: Underlying exchanges may be closed while ETFs trade, so reported premium can mix stale valuation with genuine liquidity cost.
Prerequisites: source rights, decision clock, approved constraints and schema (ETF quotes, public holdings snapshots, official NAV methodology, local calendars/closes, FX and proxy futures).
1. Verify Freeze as-of holdings and local market close; only proxy moves observed before decision; next open is outcome, not feature. and archive source/vintage.
2. Generate US holiday/local market open, daylight saving, already fair-valued official NAV; record expected negative outcome.
3. Build Local-close NAV and simple regional beta with matched costs; implement Market-clock conditional fair-value interval only after baseline gate.
4. Evaluate next-open hedge RMSE, interval coverage, net spread cost; stress ETF portfolio may change and fair valuation vendor methodology is unknown.; compare Kalman latent value with asynchronous observations and robust hedge only if justified.
5. Stop if ≥10% lower RMSE vs both baselines; report official fair-valued NAV separately; no arbitrage claim is not satisfied. Preserve negative findings.
6. Emit claim ledger, run_manifest, metrics, limitations, reviewer decision. Proposed artifacts only.
Reuse qmg_core temporal, economics and evidence services. No private data or live actions.
