---
name: callable-collateral-redemption
description: Research Callable bond collateral early-redemption risk with temporal evidence and independent evaluation.
---

# 06 — Callable bond collateral early-redemption risk

Category: A — Securities finance | Geography: US/Asian corporate repo collateral

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

1. Retrieve the public source listed in SOURCES; verify source rights and call schedules, notice timestamps, bond prices, eligible inventory, scenario issuer call probability.
2. Set decision clock to daily before collateral decision; confirmed calls only after notice; run future-record and callable but not called; notice cancelled; ineligible cash negative fixtures.
3. Independently implement min_x sum_s p_s [k_s x_s + penalty max(0,R-V_s)] + carry(x); V_s surviving eligible collateral after scenario call, R coverage, x authorized replacement schedule; never count unconfirmed cash as collateral.; preserve units and hard constraints.
4. Fit final maturity only, then discrete-time call hazard plus scenario buffer; compare robust survival-driven replacement optimization only with a development-set justification.
5. Evaluate 10% lower simulated coverage-shortfall expected shortfall at equal carry; no seeded breaches; inspect using actual call date early, survivor-only bond master, confusion of notice and redemption; publish negative or inconclusive results with manifest and costs.
6. Return read-only report; request independent review, never execute a decision. Independent reviewer must reproduce baseline and candidate on locked holdout. For statistical comparisons use paired time-block bootstrap, require point estimate meeting target and 95% interval excluding no improvement; correct across 20 preregistered primary hypotheses (Holm). If insufficient power, report inconclusive and stop rather than optimize thresholds. For deterministic tests require all hard invariants, mutation tests and exact expected synthetic outputs. Shadow mode only for at least 30 eligible sessions or two publication cycles, longer if rare events; no automatic trades.
