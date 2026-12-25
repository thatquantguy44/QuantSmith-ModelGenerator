---
name: uk-rpi-reform-hedge
description: Research UK RPI reform liability hedge basis with temporal evidence and independent evaluation.
---

# 12 — UK RPI reform liability hedge basis

Category: B — Domestic/global quant | Geography: UK rates and inflation derivatives

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

1. Retrieve the public source listed in SOURCES; verify source rights and DMO index-linked cash flows, ONS RPI/CPIH releases, liability index definition, reform announcement history, hedge quotes.
2. Set decision clock to after policy releases, monthly before hedge rebalance; only then-known reform assumptions; run future-record and 8-month vs 3-month lag; CPI-linked liability; reform scenario shift negative fixtures.
3. Independently implement min_w sum_s p_s(L_s-H_s w)^2+sum c_j|w_j|; L liability cash flow under clause-specific inflation paths, H gilt/swap payoff matrix, w positions; duration, collateral and approved gross limits.; preserve units and hard constraints.
4. Fit single RPI duration hedge, then scenario cash-flow matched quadratic optimizer; compare robust reform-basis and inflation regime optimization only with a development-set justification.
5. Evaluate 10% lower scenario hedge RMSE at same cost and liquidity; stress across reform basis paths; inspect known future realized RPI, mixing lag conventions, liability caps/floors omitted; publish negative or inconclusive results with manifest and costs.
6. Return read-only report; request independent review, never execute a decision. Independent reviewer must reproduce baseline and candidate on locked holdout. For statistical comparisons use paired time-block bootstrap, require point estimate meeting target and 95% interval excluding no improvement; correct across 20 preregistered primary hypotheses (Holm). If insufficient power, report inconclusive and stop rather than optimize thresholds. For deterministic tests require all hard invariants, mutation tests and exact expected synthetic outputs. Shadow mode only for at least 30 eligible sessions or two publication cycles, longer if rare events; no automatic trades.
