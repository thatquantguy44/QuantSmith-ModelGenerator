---
name: closing-auction-allocation
description: Research US closing auction imbalance-aware execution allocation with temporal evidence and independent evaluation.
---

# 16 — US closing auction imbalance-aware execution allocation

Category: B — Domestic/global quant | Geography: US equities microstructure

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

1. Retrieve the public source listed in SOURCES; verify source rights and timestamped imbalance messages, quotes, closing auction prints, fees, eligible order outcomes.
2. Set decision clock to only messages known before venue-specific submission cutoff; no final cross price as feature; run future-record and late message, halt, no auction fill negative fixtures.
3. Independently implement min_x E[C_pre(Q-x)+C_cross(x)+k unfilled] + lambda ES(loss); Q signed order size, x auction allocation same sign with |x|<=|Q|, participation and deadlines enforced; model impact and fill separately.; preserve units and hard constraints.
4. Fit fixed percentage auction allocation, then constrained quantile impact model; compare offline policy evaluation with conservative fill bounds only with a development-set justification.
5. Evaluate 5% lower all-in implementation shortfall; fill noninferiority within 2pp, no cutoff breaches; inspect future imbalance updates, assuming own order has no impact, selection of filled orders; publish negative or inconclusive results with manifest and costs.
6. Return read-only report; request independent review, never execute a decision. Independent reviewer must reproduce baseline and candidate on locked holdout. For statistical comparisons use paired time-block bootstrap, require point estimate meeting target and 95% interval excluding no improvement; correct across 20 preregistered primary hypotheses (Holm). If insufficient power, report inconclusive and stop rather than optimize thresholds. For deterministic tests require all hard invariants, mutation tests and exact expected synthetic outputs. Shadow mode only for at least 30 eligible sessions or two publication cycles, longer if rare events; no automatic trades.
