# SKILL — TRACE capped trade-size liquidity inference
B — Domestic/global quant | US corporate bond execution | 17 | DESIGN ONLY — implementation/empirical validation BLOCKED.

---
name: trace-censor-research
description: Research TRACE capped trade-size liquidity inference with frozen input versions and explicit economic baseline.
---
1. Verify public source scope and rights: FINRA public TRACE description, not free full-size historical data.
2. Freeze bond_id, execution_ts, dissemination_ts, cap_rule, displayed_par, corrected_flag, licensed_uncapped_par; Before order placement; only disseminated prints and contemporaneous cap rule; delayed full-size data labels.
3. Manually solve one synthetic example using Likelihood L=Π_uncapped f(q_i|X_i) Π_capped Pr(Q_i≥c_i|X_i); q par, c applicable cap, X issue/market features. Impact policy chooses size x≤approved participation and risk limits; no depth inferred solely from prints.; include zero/missing and boundary cases.
4. Fit/replay Treat displayed size as exact, then Right-censored size distribution plus impact regression; compare at identical capacity and friction.
5. Attack Using later uncapped volume as feature; cancellations; changed thresholds; print ≠ order depth; stop or abstain rather than fill missing inputs.
6. Deliver reproducible manifest, evidence table, primary metric and negative results; gate 10% lower size distribution CRPS on licensed uncapped holdout; 5% lower cost in defensible replay at fill noninferiority 2 pp.
