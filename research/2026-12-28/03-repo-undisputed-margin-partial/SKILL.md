---
name: repo-undisputed-margin-partial
description: Evaluate repo margin dispute undisputed-portion payment policy with point-in-time inputs and explicit falsification.
---

# Repo margin dispute undisputed-portion payment policy

Q27-03 | A — Securities Finance | US and European bilateral repo

1. Resolve decision and units: min sum_t (k_t y_t + p_t U_t + c_t z_t); U_t=max(0,M_t-sum_{u<=t} y_u); 0<=sum y<=authorized cumulative obligation; y cash transfers, M independently confirmed amount due, U uncovered due, z transfer count, k funding cost, p exposure penalty. Disputed incremental amount only after authorized resolution; mandatory deadlines hard.
2. Load public references; document Policy report is general margin background, not a repo contractual rule; public aggregates omit disputes. and never substitute aggregates for missing granular labels.
3. Freeze cutoff: At receipt of each authorized call or resolution event; payment initiation is not confirmation.
4. Build All-or-nothing dispute workflow, then Event-sourced constrained payment scheduler; optional Robust stochastic resolution-time optimization with idempotent transfer keys.
5. Replay A revised call arrives after a partial payment; only residual authorized payment is permitted. and check Post-resolution amounts contaminating original decisions; repeated messages.
6. Apply gate 15% lower overdue undisputed dollar-hours; zero seeded duplicate/unauthorized payments; no missed hard deadlines. Return evidence manifest, metrics, costs, failed tests and abstentions. Do not declare deployment or benefits. BLOCKED: implementation and rights.
