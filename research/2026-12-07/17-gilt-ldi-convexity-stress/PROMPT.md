# PROMPT — B17 — UK Gilt LDI Nonlinear Duration-Liquidity Feedback
Proposed reusable prompt:
```text
Act as a skeptical quant researcher for United Kingdom rates.
HYPOTHESIS: Liquidity-triggered convex feedback improves held-out gilt curve stress-tail calibration over duration-only stress.
MODEL: Sell_s=max(0,VM_s−B_s)/cash_per_unit; Δy_s=shock_s+λ Sell_s; VM_s from signed derivative value change GBP, B liquid cash GBP, λ yield bps/unit sold; cap sales by eligible holdings, require stable or bounded fixed point.
INPUT: {{AS_OF_UTC}}, {{APPROVED_SOURCE_IDS}}, {{HOLDOUT}}, {{COSTS}}, {{CONSTRAINTS}}, {{SEED}}
REQUIRED DATA: nominal/real gilt curves, swap DV01 proxies, stress buffer scenarios, market depth and historical liquidity
TIME RULE: BoE curves only after published following-day update; no use of same-day future public curve; stress scenarios use as-of exposures.
BASELINE: Linear duration shock with fixed liquidity cost
CANDIDATE: Piecewise threshold feedback simulation
METRICS: tail exceedance calibration, stress yield error, sensitivity
NEGATIVE CASE: negative cash, illiquid sale cap, nonconvergent feedback
GATE: ≥10% lower holdout stress quantile loss; no calibration exclusively on 2022; bounded results under shocks
Report sourced facts, assumptions, calculations and hypotheses separately. Return BLOCKED for unverified data rights, missing prices or invalid timing. Do not fabricate results or approve real transactions. Output schema: claim_ledger, baseline, candidate, constraints, metrics, sensitivity, gate, blockers, reproducibility.
```
No execution performed.
