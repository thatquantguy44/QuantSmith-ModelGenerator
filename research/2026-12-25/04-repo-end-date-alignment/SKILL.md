---
name: repo-end-date-alignment
description: Research Repo end-date alignment netting value with temporal evidence and independent evaluation.
---

# 04 — Repo end-date alignment netting value

Category: A — Securities finance | Geography: US cleared Treasury repo

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

1. Retrieve the public source listed in SOURCES; verify source rights and eligible quotes, signed settlement legs, clearing acceptance, maturity alternatives, cash needs and movement fees.
2. Set decision clock to at quote selection before execution; only accepted existing legs; run future-record and opposite legs on different dates cannot net; no feasible alternative negative fixtures.
3. Independently implement min_x sum_j c_j x_j + k sum_d |b_d+sum_j a_dj x_j|; x_j binary quote selection, sum x=1, a signed par by settlement date and security, b existing eligible net obligations, k movement cost; enforce cash ladder, legal netting sets and approved tenor.; preserve units and hard constraints.
4. Fit lowest all-in quote without movement cost, then mixed-integer date-specific netting objective; compare scenario MILP with uncertain future obligations only with a development-set justification.
5. Evaluate 5% lower modeled all-in costs with zero hard violations; match independent CCP obligation replay; inspect future trades, assumed clearing acceptance, mismatched CUSIPs; publish negative or inconclusive results with manifest and costs.
6. Return read-only report; request independent review, never execute a decision. Independent reviewer must reproduce baseline and candidate on locked holdout. For statistical comparisons use paired time-block bootstrap, require point estimate meeting target and 95% interval excluding no improvement; correct across 20 preregistered primary hypotheses (Holm). If insufficient power, report inconclusive and stop rather than optimize thresholds. For deterministic tests require all hard invariants, mutation tests and exact expected synthetic outputs. Shadow mode only for at least 30 eligible sessions or two publication cycles, longer if rare events; no automatic trades.
