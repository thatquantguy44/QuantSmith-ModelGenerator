---
name: us-gas-takeaway-network
description: Research US gas takeaway network binding capacity with temporal evidence and independent evaluation.
---

# 18 — US gas takeaway network binding capacity

Category: B — Domestic/global quant | Geography: US commodities

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

1. Retrieve the public source listed in SOURCES; verify source rights and EIA pipeline vintages, in-service dates, production, demand, regional prices, outage and firm capacity where licensed.
2. Set decision clock to daily/weekly after published operational status; forecast next-week Waha basis; run future-record and announced but not commissioned segment; outage; disconnected node negative fixtures.
3. Independently implement min_f sum_e c_e f_e + sum_n p_n u_n; flow conservation A f+s+u=d, 0<=f_e<=K_e effective capacity, u>=0 unmet demand; dual node price gap proxy, not executable quote.; preserve units and hard constraints.
4. Fit production and seasonal price history, then min-cost network flow plus residual regression; compare stochastic congestion and outage scenarios only with a development-set justification.
5. Evaluate 10% lower basis MAE; mass balance and capacity constraints always pass; inspect future project status, double-counted parallel segments, contractual capacity unknown; publish negative or inconclusive results with manifest and costs.
6. Return read-only report; request independent review, never execute a decision. Independent reviewer must reproduce baseline and candidate on locked holdout. For statistical comparisons use paired time-block bootstrap, require point estimate meeting target and 95% interval excluding no improvement; correct across 20 preregistered primary hypotheses (Holm). If insufficient power, report inconclusive and stop rather than optimize thresholds. For deterministic tests require all hard invariants, mutation tests and exact expected synthetic outputs. Shadow mode only for at least 30 eligible sessions or two publication cycles, longer if rare events; no automatic trades.
