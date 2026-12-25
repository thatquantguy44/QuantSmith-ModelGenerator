---
name: repo-fixing-revision-ledger
description: Research Repo benchmark same-day revision reconciliation with temporal evidence and independent evaluation.
---

# 07 — Repo benchmark same-day revision reconciliation

Category: A — Securities finance | Geography: US floating repo

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

1. Retrieve the public source listed in SOURCES; verify source rights and initial/revised benchmark timestamps, contract fixing policy, principal and accrual days.
2. Set decision clock to first publication then authorized revision window; replay as-of invoice cutoff; run future-record and revision after cutoff; contract first-fixing-only; duplicate revision event negative fixtures.
3. Independently implement Delta A=sum_d N_d alpha_d (r_final,d-r_used,d) 1{contract permits revision}; N principal, alpha year fraction, r versioned rate; final selection follows contract and timestamp, not always latest.; preserve units and hard constraints.
4. Fit overwrite fixing with latest observation, then bitemporal decimal rate revision ledger; compare versioned policy automaton with independent replay only with a development-set justification.
5. Evaluate 100% seeded prohibited revisions detected; 20% lower verified adjustment costs; inspect final-vintage overwrite, missing original snapshots, revisions after invoice lock; publish negative or inconclusive results with manifest and costs.
6. Return read-only report; request independent review, never execute a decision. Independent reviewer must reproduce baseline and candidate on locked holdout. For statistical comparisons use paired time-block bootstrap, require point estimate meeting target and 95% interval excluding no improvement; correct across 20 preregistered primary hypotheses (Holm). If insufficient power, report inconclusive and stop rather than optimize thresholds. For deterministic tests require all hard invariants, mutation tests and exact expected synthetic outputs. Shadow mode only for at least 30 eligible sessions or two publication cycles, longer if rare events; no automatic trades.
