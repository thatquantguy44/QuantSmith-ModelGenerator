---
name: vietnam-value-added-export
description: Research Vietnam domestic value-added export exposure with temporal evidence and independent evaluation.
---

# 15 — Vietnam domestic value-added export exposure

Category: B — Domestic/global quant | Geography: Vietnam/Asian macro and equities

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

1. Retrieve the public source listed in SOURCES; verify source rights and OECD TiVA vintages, Vietnam sector exports and production, FX and issuer geography.
2. Set decision clock to after monthly exports with latest published TiVA only; quarterly output forecast; run future-record and gross exports rise with lower domestic share; missing sector mapping negative fixtures.
3. Independently implement DVA_t=sum_s e_st theta_s,v; e sector gross exports, theta latest then-known domestic value-added share in [0,1]; scenario intervals for stale theta; no firm-level inference from country shares.; preserve units and hard constraints.
4. Fit gross export growth, then fixed-vintage value-added weighted export panel; compare state-space bounds for changing input mix only with a development-set justification.
5. Evaluate 10% lower industrial value-added growth MAE; sensitivity to stale weights; inspect using newest TiVA historically, sector mapping changes, reexports misclassified; publish negative or inconclusive results with manifest and costs.
6. Return read-only report; request independent review, never execute a decision. Independent reviewer must reproduce baseline and candidate on locked holdout. For statistical comparisons use paired time-block bootstrap, require point estimate meeting target and 95% interval excluding no improvement; correct across 20 preregistered primary hypotheses (Holm). If insufficient power, report inconclusive and stop rather than optimize thresholds. For deterministic tests require all hard invariants, mutation tests and exact expected synthetic outputs. Shadow mode only for at least 30 eligible sessions or two publication cycles, longer if rare events; no automatic trades.
