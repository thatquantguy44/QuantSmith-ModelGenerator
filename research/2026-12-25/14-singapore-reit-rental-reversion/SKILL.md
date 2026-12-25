---
name: singapore-reit-rental-reversion
description: Research Singapore REIT lease-expiry rental reversion with temporal evidence and independent evaluation.
---

# 14 — Singapore REIT lease-expiry rental reversion

Category: B — Domestic/global quant | Geography: Singapore real estate equities

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

1. Retrieve the public source listed in SOURCES; verify source rights and SGX quarterly lease expiry schedules, rent reversion, occupancy, property type and NOI.
2. Set decision clock to after issuer announcement; next four quarters forecast; run future-record and zero expiry despite higher spot rents; vacancy and incentives negative fixtures.
3. Independently implement Delta NOI=sum_b A_b p_b (r_new,b-r_old,b)(1-d_b) - incentives - incremental expenses; A expiring area, p renewal/reletting probability, d downtime fraction, r annual rent per area; 0<=p,d<=1.; preserve units and hard constraints.
4. Fit lagged NOI and current occupancy, then lease-cohort cash-flow bridge; compare hierarchical competing-risk renewal and vacancy model only with a development-set justification.
5. Evaluate 10% lower next-year NOI MAE; >=98% evidence mapping precision; inspect weighted-average lease expiry not actual schedule, hindsight rent, disposed properties; publish negative or inconclusive results with manifest and costs.
6. Return read-only report; request independent review, never execute a decision. Independent reviewer must reproduce baseline and candidate on locked holdout. For statistical comparisons use paired time-block bootstrap, require point estimate meeting target and 95% interval excluding no improvement; correct across 20 preregistered primary hypotheses (Holm). If insufficient power, report inconclusive and stop rather than optimize thresholds. For deterministic tests require all hard invariants, mutation tests and exact expected synthetic outputs. Shadow mode only for at least 30 eligible sessions or two publication cycles, longer if rare events; no automatic trades.
