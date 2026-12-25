---
name: norway-government-fx
description: Research Norway petroleum fiscal FX conversion and NOK hedging with temporal evidence and independent evaluation.
---

# 19 — Norway petroleum fiscal FX conversion and NOK hedging

Category: B — Domestic/global quant | Geography: Norway FX/global macro

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

1. Retrieve the public source listed in SOURCES; verify source rights and Norges Bank monthly announcements and historical daily conversion schedule, FX quotes, oil and rates.
2. Set decision clock to at 10:00 Oslo last business day announcement or later; next eligible execution window; run future-record and unchanged announcement; month-end holiday; negative amount negative fixtures.
3. Independently implement r_NOK,t+h=alpha+beta (F_t-E_{t-1}F_t)/ADV_t+gamma X_t+e; F signed announced daily conversion, ADV matched market turnover or omit normalization, X oil, rates, broad USD; use actual quote times.; preserve units and hard constraints.
4. Fit oil/rates/FX autoregression, then announcement surprise regression; compare state-dependent local projections with placebo dates only with a development-set justification.
5. Evaluate 10% lower next-week hedge RMSE net spread; no attribution to intervention without identification; inspect using next-month announcement early, sign inversion, inferred actual intraday order timing; publish negative or inconclusive results with manifest and costs.
6. Return read-only report; request independent review, never execute a decision. Independent reviewer must reproduce baseline and candidate on locked holdout. For statistical comparisons use paired time-block bootstrap, require point estimate meeting target and 95% interval excluding no improvement; correct across 20 preregistered primary hypotheses (Holm). If insufficient power, report inconclusive and stop rather than optimize thresholds. For deterministic tests require all hard invariants, mutation tests and exact expected synthetic outputs. Shadow mode only for at least 30 eligible sessions or two publication cycles, longer if rare events; no automatic trades.
