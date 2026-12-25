---
name: panama-slot-option
description: Research Panama Canal advance-slot option and freight exposure with temporal evidence and independent evaluation.
---

# 20 — Panama Canal advance-slot option and freight exposure

Category: B — Domestic/global quant | Geography: Global shipping and commodities

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

1. Retrieve the public source listed in SOURCES; verify source rights and Canal program announcements, booking availability, vessel classes, water restrictions, historical voyage and freight quotes.
2. Set decision clock to at booking decision; only published slot availability, not future realized waits; run future-record and unavailable slot, drought restriction, missed arrival window negative fixtures.
3. Independently implement min_a E[p_a + k T_a + fuel_a + penalty_a] subject a in eligible booking/wait/reroute choices; p reservation fee, k daily vessel cost, T elapsed days, fuel/penalty USD; respect draft and arrival windows.; preserve units and hard constraints.
4. Fit always regular booking or wait, then scenario discrete-choice cost model; compare stochastic queue model with capacity and option value only with a development-set justification.
5. Evaluate 10% lower simulated voyage cost at equal deadline performance; validate wait quantiles; inspect hindsight auction award, selection of completed voyages, route eligibility; publish negative or inconclusive results with manifest and costs.
6. Return read-only report; request independent review, never execute a decision. Independent reviewer must reproduce baseline and candidate on locked holdout. For statistical comparisons use paired time-block bootstrap, require point estimate meeting target and 95% interval excluding no improvement; correct across 20 preregistered primary hypotheses (Holm). If insufficient power, report inconclusive and stop rather than optimize thresholds. For deterministic tests require all hard invariants, mutation tests and exact expected synthetic outputs. Shadow mode only for at least 30 eligible sessions or two publication cycles, longer if rare events; no automatic trades.
