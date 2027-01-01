# SKILL — JGB liquidity-enhancement auction off-the-run liquidity
B — Domestic/global quant | Japan rates | 14 | DESIGN ONLY — implementation/empirical validation BLOCKED.

---
name: jgb-liquidity-research
description: Research JGB liquidity-enhancement auction off-the-run liquidity with frozen input versions and explicit economic baseline.
---
1. Verify public source scope and rights: Japan MOF December 14 meeting minutes discuss Q1 2027 liquidity enhancement auction sizes; proposed, not realized.
2. Freeze JGB_issue, auction_bucket, announced_size, awarded_face, result_ts, float, bid_ask; Decision after auction result for next session; no future allocations in pre-event strategy.
3. Manually solve one synthetic example using Δliq_{i,t+h}=α_i+δ_t+β A_i/Float_i+γX_i+ε; A awarded face after result, Float pre-event outstanding, liq executable spread or price-impact measure; matched nonawarded eligible controls, pre-event weights fixed.; include zero/missing and boundary cases.
4. Fit/replay Age, duration and lagged liquidity, then Matched event panel and local projections; compare at identical capacity and friction.
5. Attack Endogenous targeting of illiquid bonds; missing quote days; future float; stop or abstain rather than fill missing inputs.
6. Deliver reproducible manifest, evidence table, primary metric and negative results; gate 10% lower five-session spread MAE; causal interpretation requires pretrend and allocation identification.
