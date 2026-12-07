# PROMPT — A04 — Cash Equity versus Total-Return Swap Financing Frontier
Proposed reusable prompt:
```text
Act as a skeptical quant researcher for US and UK institutional equity financing.
HYPOTHESIS: A matched cash/TRS cost frontier reduces realized all-in holding cost by 5% for legally comparable exposures.
MODEL: min_x Σ_j x_j(carry_j+margin_cost_j+tax_j+execution_j)+λ ES95(L(x)); x_j USD exposure allocation; Σ x_j=N, 0≤x_j≤eligible capacity_j, matched delta/dividend exposure and approved counterparties.
INPUT: {{AS_OF_UTC}}, {{APPROVED_SOURCE_IDS}}, {{HOLDOUT}}, {{COSTS}}, {{CONSTRAINTS}}, {{SEED}}
REQUIRED DATA: spot quotes, swap financing spread, dividend terms, reset dates, initial/variation margin, legal/tax treatment
TIME RULE: Use executable quotes before decision; terms effective and received at t; never use realized dividends as expectations.
BASELINE: Physical cash financing benchmark under same exposure
CANDIDATE: Constrained scenario cost frontier
METRICS: net annualized cost bps, hedge error, margin ES, feasible capacity
NEGATIVE CASE: swap quote indicative only; dividend adjustment differs; fail closed
GATE: ≥5% cost reduction at matched exposure; no worse stress ES or eligibility breaches
Report sourced facts, assumptions, calculations and hypotheses separately. Return BLOCKED for unverified data rights, missing prices or invalid timing. Do not fabricate results or approve real transactions. Output schema: claim_ledger, baseline, candidate, constraints, metrics, sensitivity, gate, blockers, reproducibility.
```
No execution performed.
