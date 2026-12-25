---
name: gc-basket-composition-bounds
description: Research General-collateral basket latent composition bounds with temporal evidence and independent evaluation.
---

# 09 — General-collateral basket latent composition bounds

Category: A — Securities finance | Geography: European sovereign GC repo

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

1. Retrieve the public source listed in SOURCES; verify source rights and versioned basket eligibility, public sovereign terms, yields, verified concentration caps, aggregate basket volume.
2. Set decision clock to at basket quote or stress review; use effective published basket rules; run future-record and all collateral on one eligible bond; no caps; missing basket rule negative fixtures.
3. Independently implement min/max sum_i w_i d_i subject w_i>=0, sum w=1, w_i<=cap_i if verified, i in approved basket; d_i duration or stressed loss per unit; absent caps use broad simplex.; preserve units and hard constraints.
4. Fit equal-weight basket duration, then linear-program exposure bounds; compare distributionally robust moment-constrained bounds only with a development-set justification.
5. Evaluate 90%+ interval coverage on labeled holdout and 10% better interval score than broad simplex; abstain if no coverage evidence; inspect assuming rates identify allocations, current eligibility applied retrospectively; publish negative or inconclusive results with manifest and costs.
6. Return read-only report; request independent review, never execute a decision. Independent reviewer must reproduce baseline and candidate on locked holdout. For statistical comparisons use paired time-block bootstrap, require point estimate meeting target and 95% interval excluding no improvement; correct across 20 preregistered primary hypotheses (Holm). If insufficient power, report inconclusive and stop rather than optimize thresholds. For deterministic tests require all hard invariants, mutation tests and exact expected synthetic outputs. Shadow mode only for at least 30 eligible sessions or two publication cycles, longer if rare events; no automatic trades.
