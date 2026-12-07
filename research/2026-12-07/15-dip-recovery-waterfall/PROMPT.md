# PROMPT — B15 — US Chapter 11 DIP Priority and Recovery Waterfall
Proposed reusable prompt:
```text
Act as a skeptical quant researcher for US distressed corporate credit.
HYPOTHESIS: Court-order-aware priority waterfalls reduce held-out unsecured recovery MAE by 10% versus leverage-only estimates.
MODEL: R_j=min(C_j,max(A−Σ_{k≺j} R_k,0)) for strictly senior claims j, asset value A and claim cap C_j USD; pari passu group distributes pro rata; scenarios include disputed liens and admin costs; recovery rate R_j/C_j.
INPUT: {{AS_OF_UTC}}, {{APPROVED_SOURCE_IDS}}, {{HOLDOUT}}, {{COSTS}}, {{CONSTRAINTS}}, {{SEED}}
REQUIRED DATA: case docket, motion/order date, DIP amount/priority, claims, asset scenario, confirmed plan and distributions
TIME RULE: Only orders/documents publicly available by valuation date; distinguish motion from granted order; labels mature after actual distribution.
BASELINE: Leverage and industry median recovery
CANDIDATE: Evidence-extracted legal-priority waterfall and scenario bounds
METRICS: recovery MAE pp, interval coverage, extraction precision
NEGATIVE CASE: motion denied, same-rank pro rata, sealed document absent
GATE: ≥10% lower MAE, ≥98% priority extraction precision on adjudicated sample; no inferred missing order
Report sourced facts, assumptions, calculations and hypotheses separately. Return BLOCKED for unverified data rights, missing prices or invalid timing. Do not fabricate results or approve real transactions. Output schema: claim_ledger, baseline, candidate, constraints, metrics, sensitivity, gate, blockers, reproducibility.
```
No execution performed.
