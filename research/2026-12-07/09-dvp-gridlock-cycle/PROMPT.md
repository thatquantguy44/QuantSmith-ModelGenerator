# PROMPT — A09 — DvP Settlement Gridlock Cycle Feasibility
Proposed reusable prompt:
```text
Act as a skeptical quant researcher for US / European securities settlement.
HYPOTHESIS: A permitted atomic-cycle scheduler lowers peak prefunded cash by 10% versus FIFO without increasing late obligations.
MODEL: min_x max_t Σ_p prefund_p,t + λ Σ_e delay_e; x_e∈{0,1}; each participant cash/securities balances nonnegative before/after atomic batch, deadlines and platform atomicity required.
INPUT: {{AS_OF_UTC}}, {{APPROVED_SOURCE_IDS}}, {{HOLDOUT}}, {{COSTS}}, {{CONSTRAINTS}}, {{SEED}}
REQUIRED DATA: obligation edge, cash USD, security ID, shares, deadlines, balances, platform capability, legal netting permission
TIME RULE: At settlement decision use confirmed balances and currently accepted instructions; atomic cycles only when platform explicitly supports them.
BASELINE: FIFO with cash prefunding
CANDIDATE: MILP cycle selection with cash and security conservation
METRICS: peak prefund, weighted lateness, throughput, invariant violations
NEGATIVE CASE: three-node cash cycle but one leg lacks securities; reject non-atomic platform
GATE: ≥10% lower peak cash with zero additional missed deadlines or conservation violations
Report sourced facts, assumptions, calculations and hypotheses separately. Return BLOCKED for unverified data rights, missing prices or invalid timing. Do not fabricate results or approve real transactions. Output schema: claim_ledger, baseline, candidate, constraints, metrics, sensitivity, gate, blockers, reproducibility.
```
No execution performed.
