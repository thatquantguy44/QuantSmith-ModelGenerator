---
name: india-smallcap-flow-impact
description: "Research India Small-Cap Mutual Fund Flow Pressure and Exit Costs with point-in-time evidence and falsifiable evaluation."
---
# Skill — B16 — India Small-Cap Mutual Fund Flow Pressure and Exit Costs
Trigger: Fund category subscriptions and redemptions may be large relative to small-cap trading depth; ownership snapshots alone miss flow pressure.
Prerequisites: source rights, decision clock, approved constraints and schema (AMFI release category flows, fund-level flows/AUM, lagged disclosed holdings, ADV, quotes, fees).
1. Verify Only published monthly reports and previously available holdings; fund-level missingness not imputed from aggregate as fact. and archive source/vintage.
2. Generate flow release after month end; dissolved fund; stale holdings; record expected negative outcome.
3. Build ADV/volatility-only liquidity risk with matched costs; implement Flow-weighted pressure quantile panel only after baseline gate.
4. Evaluate pinball loss, tail alert recall, realized slippage; stress Flows react to returns; public aggregate insufficient for stock attribution.; compare Hierarchical fund redemption scenarios and nonlinear impact only if justified.
5. Stop if ≥10% lower pinball loss with matched alert rate; stable across excluded fund families is not satisfied. Preserve negative findings.
6. Emit claim ledger, run_manifest, metrics, limitations, reviewer decision. Proposed artifacts only.
Reuse qmg_core temporal, economics and evidence services. No private data or live actions.
