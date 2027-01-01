# SKILL — US employer formation cohort and small-business credit
B — Domestic/global quant | US macro and regional banks | 13 | DESIGN ONLY — implementation/empirical validation BLOCKED.

---
name: employer-cohort-research
description: Research US employer formation cohort and small-business credit with frozen input versions and explicit economic baseline.
---
1. Verify public source scope and rights: Census BFS publishes applications and 4/8-quarter formation series.
2. Freeze region, NAICS, application_cohort, subtype, release_date, realized_formation, loan_growth; Monthly at actual Census release; projected formations are baseline features not realized labels.
3. Manually solve one synthetic example using F_t=Σ_k A_{t−k}p_k+u_t; A applications, F realized employer formations, p_k≥0, Σp≤1 over horizon; separate high-propensity subgroup without double counting; future bank loan growth panel y=α+β Fhat+γX.; include zero/missing and boundary cases.
4. Fit/replay Total applications and lagged lending growth, then Constrained cohort conversion regression; compare at identical capacity and friction.
5. Attack Revised seasonal factors; cohort labels mature after holdout; overlapping high-propensity categories; stop or abstain rather than fill missing inputs.
6. Deliver reproducible manifest, evidence table, primary metric and negative results; gate 10% lower next-four-quarter employer formation RMSE; secondary bank credit MAE improvement preregistered.
