---
name: clearing-migration-bounds
description: Research Cleared repo adoption versus genuine migration with temporal evidence and independent evaluation.
---

# 01 — Cleared repo adoption versus genuine migration

Category: A — Securities finance | Geography: US Treasury repo

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

1. Retrieve the public source listed in SOURCES; verify source rights and ISDA-Actrix monthly cleared ADV; harmonized OFR total and uncleared turnover, venue coverage and counting basis.
2. Set decision clock to monthly after actual report publication; predict next-month cleared share; run future-record and No migration with identical observed turnover increase; incompatible gross/net definitions negative fixtures.
3. Independently implement M in [max(0,C1-C0-G), min(C1,U0)] under no cleared exits, where C is comparable cleared turnover, U0 initial uncleared turnover, G upper bound on new cleared flow; relax no-exit assumption in sensitivity.; preserve units and hard constraints.
4. Fit trailing cleared share, then interval accounting + constrained panel; compare optimal transport bounds with entry/exit scenarios only with a development-set justification.
5. Evaluate 10% lower next-month share MAE; 90% synthetic migration-bound coverage; do not identify participants; inspect double-counted matched legs; inconsistent ADV denominators; unknown entry; publish negative or inconclusive results with manifest and costs.
6. Return read-only report; request independent review, never execute a decision. Independent reviewer must reproduce baseline and candidate on locked holdout. For statistical comparisons use paired time-block bootstrap, require point estimate meeting target and 95% interval excluding no improvement; correct across 20 preregistered primary hypotheses (Holm). If insufficient power, report inconclusive and stop rather than optimize thresholds. For deterministic tests require all hard invariants, mutation tests and exact expected synthetic outputs. Shadow mode only for at least 30 eligible sessions or two publication cycles, longer if rare events; no automatic trades.
