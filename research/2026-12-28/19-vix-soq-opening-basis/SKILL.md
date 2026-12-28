---
name: vix-soq-opening-basis
description: Evaluate vix settlement soq versus opening-index hedge basis with point-in-time inputs and explicit falsification.
---

# VIX settlement SOQ versus opening-index hedge basis

Q27-19 | B — Domestic & Global Markets | US volatility derivatives

1. Resolve decision and units: b_t=SOQ_t-VIX_open,t; Q_tau(b_t|X_pre)=a+b*X_pre; X pre-settlement option quote coverage/spreads and term structure; hedge x minimizes E[(L_s-x H_s)^2]+c|x| subject to approved positions and margin. Settlement prices labels only.
2. Load public references; document Cboe publishes settlement series and methodology; executable pre-auction option quotes remain licensed. and never substitute aggregates for missing granular labels.
3. Freeze cutoff: Before settlement auction order cutoff; SOQ and ordinary open are later outcomes.
4. Build Previous close or ordinary opening VIX forecast, then Pre-auction quantile basis model; optional Scenario option-strip replication with missing-opening and liquidity uncertainty.
5. Replay A delayed opening option may not have a pre-auction executable price; abstain instead of forward fill. and check Using opening constituents or final strike set not observable at decision; expiries missing.
6. Apply gate 10% lower settlement basis pinball loss; cost-adjusted hedge RMSE improvement at equal margin. Return evidence manifest, metrics, costs, failed tests and abstentions. Do not declare deployment or benefits. BLOCKED: implementation and rights.
