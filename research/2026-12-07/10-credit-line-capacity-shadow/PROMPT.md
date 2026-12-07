# PROMPT — A10 — Counterparty Credit-Line Capacity Allocation under Loan Demand
Proposed reusable prompt:
```text
Act as a skeptical quant researcher for Global institutional securities lending.
HYPOTHESIS: A credit-line shadow-price allocation increases realized net fee contribution by 5% at fixed approved exposure limits.
MODEL: max_x Σ_i (f_i−c_i)x_i; x_i eligible USD notional, f_i,c_i annualized margin/cost; Σ_i a_ci x_i≤L_c for approved stressed credit consumption a_ci; inventory caps and contractual minimums; no limit relaxation.
INPUT: {{AS_OF_UTC}}, {{APPROVED_SOURCE_IDS}}, {{HOLDOUT}}, {{COSTS}}, {{CONSTRAINTS}}, {{SEED}}
REQUIRED DATA: loan request, available inventory, fee, stressed marginal exposure coefficient, approved line and usage, response outcome
TIME RULE: At request arrival only approved current limits and observed quote; include rejects, cancellations and future-demand uncertainty.
BASELINE: Highest net fee per security then hard credit cap
CANDIDATE: Constrained LP/MILP with dual credit shadow prices
METRICS: net contribution USD, credit usage, fill rate, opportunity regret
NEGATIVE CASE: line reduced before quote expiry, concurrent requests, no eligible capacity
GATE: ≥5% higher cost-adjusted contribution with zero incremental limit breaches; noninferior fill rate
Report sourced facts, assumptions, calculations and hypotheses separately. Return BLOCKED for unverified data rights, missing prices or invalid timing. Do not fabricate results or approve real transactions. Output schema: claim_ledger, baseline, candidate, constraints, metrics, sensitivity, gate, blockers, reproducibility.
```
No execution performed.
