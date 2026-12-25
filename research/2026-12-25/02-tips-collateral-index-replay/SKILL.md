---
name: tips-collateral-index-replay
description: Research TIPS collateral index-ratio convention replay with temporal evidence and independent evaluation.
---

# 02 — TIPS collateral index-ratio convention replay

Category: A — Securities finance | Geography: US Treasury collateral

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

1. Retrieve the public source listed in SOURCES; verify source rights and CUSIP, ratio schedule/vintage, clean price, accrual convention, haircut, independent reference mark.
2. Set decision clock to before margin calculation; known future ratio only if already published; run future-record and I=1.25 and adjusted price input; deflation ratio below 1 negative fixtures.
3. Independently implement V=q I (P+AI)/100 × (1-h); q original par, I published index ratio, P and AI unadjusted price and accrual per 100, h approved haircut. Reject adjusted inputs or unsupported convention; sum V>=required coverage.; preserve units and hard constraints.
4. Fit nominal face value mark, then typed decimal TIPS valuation adapter; compare independent dual calculation with interval marks only with a development-set justification.
5. Evaluate 100% seeded ratio errors; 25% fewer adjudicated false alerts; cent reconciliation; inspect retroactive ratios, price already adjusted, maturity floor incorrectly applied before redemption; publish negative or inconclusive results with manifest and costs.
6. Return read-only report; request independent review, never execute a decision. Independent reviewer must reproduce baseline and candidate on locked holdout. For statistical comparisons use paired time-block bootstrap, require point estimate meeting target and 95% interval excluding no improvement; correct across 20 preregistered primary hypotheses (Holm). If insufficient power, report inconclusive and stop rather than optimize thresholds. For deterministic tests require all hard invariants, mutation tests and exact expected synthetic outputs. Shadow mode only for at least 30 eligible sessions or two publication cycles, longer if rare events; no automatic trades.
