---
name: sft-leverage-disclosure-basis
description: Research SFT leverage disclosure measurement-basis normalization with temporal evidence and independent evaluation.
---

# 10 — SFT leverage disclosure measurement-basis normalization

Category: A — Securities finance | Geography: Global bank balance sheets

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

1. Retrieve the public source listed in SOURCES; verify source rights and Pillar 3 LR2, accounting reconciliation, reporting basis and public release timestamps.
2. Set decision clock to quarterly after actual publication; no backfill of changed basis; run future-record and quarter-end switches to averaging; unchanged economics with changed convention negative fixtures.
3. Independently implement D_i=E_i/A_i where E SFT leverage exposure, A comparable total leverage exposure; compare changes only within identical reporting basis and scope, else use [L,U] if independently disclosed; never infer daily data from snapshots.; preserve units and hard constraints.
4. Fit rank raw disclosed SFT exposure ratios, then evidence-backed basis classification and matched panel; compare partially identified comparable rankings only with a development-set justification.
5. Evaluate 98% basis extraction precision; 20% fewer adjudicated false rank changes; no invented daily exposure; inspect mixing jurisdictions, retroactive reporting bases, missing banks; publish negative or inconclusive results with manifest and costs.
6. Return read-only report; request independent review, never execute a decision. Independent reviewer must reproduce baseline and candidate on locked holdout. For statistical comparisons use paired time-block bootstrap, require point estimate meeting target and 95% interval excluding no improvement; correct across 20 preregistered primary hypotheses (Holm). If insufficient power, report inconclusive and stop rather than optimize thresholds. For deterministic tests require all hard invariants, mutation tests and exact expected synthetic outputs. Shadow mode only for at least 30 eligible sessions or two publication cycles, longer if rare events; no automatic trades.
