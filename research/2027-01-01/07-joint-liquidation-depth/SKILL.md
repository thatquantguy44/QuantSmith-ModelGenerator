# SKILL — Shared collateral liquidation depth budget
A — Securities finance | US corporate bond repo | 07 | DESIGN ONLY — implementation/empirical validation BLOCKED.

---
name: joint-depth-research
description: Research Shared collateral liquidation depth budget with frozen input versions and explicit economic baseline.
---
1. Verify public source scope and rights: FINRA TRACE public trade context and securities financing liquidity literature; trades not quotes.
2. Freeze scenario_id, bond_id, depth_bucket, holdings_by_netting_set, liquidation_deadline, spread, recovery; Stress decision before scenario; realized trades only labels; no sharing private records.
3. Manually solve one synthetic example using min_{q_it} Σ_i,t (spread_i q_it+η_i q_it²/D_it)+Σ_i penalty_i residual_i; q sales in scenario, D executable depth, Σ_counterparty q_it≤D_it, residual inventory conservation and approved liquidation windows.; include zero/missing and boundary cases.
4. Fit/replay Independent per-netting-set liquidation haircut, then Joint convex liquidation optimizer; compare at identical capacity and friction.
5. Attack Survivorship of liquid issues; double-counting dealer quotes; unrealizable fills; stop or abstain rather than fill missing inputs.
6. Deliver reproducible manifest, evidence table, primary metric and negative results; gate 10% lower stressed closeout loss forecast MAE with zero aggregate depth violations.
