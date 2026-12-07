# PROMPT — B18 — South African PGM Powertrain-Mix Demand and Relative Margin
Proposed reusable prompt:
```text
Act as a skeptical quant researcher for South Africa / global autos / platinum and palladium.
HYPOTHESIS: Powertrain-weighted PGM demand scenarios improve annual producer margin forecasts by 10% vs aggregate auto sales and metal prices.
MODEL: D_m,t=Σ_p N_p,t ℓ_m,p,t; N vehicles by powertrain, ℓ grams of metal m per vehicle, D grams; margin=Σ_m P_m Q_m−cost; loading intervals, no assumed exact substitution, regional mix constraints.
INPUT: {{AS_OF_UTC}}, {{APPROVED_SOURCE_IDS}}, {{HOLDOUT}}, {{COSTS}}, {{CONSTRAINTS}}, {{SEED}}
REQUIRED DATA: IEA sales by powertrain, USGS supply, loadings ranges, producer volumes/cost, prices and FX
TIME RULE: Use only observed historical EV data released at t; projections explicit scenario, never actual; annual report release vintages.
BASELINE: Aggregate car sales and trailing PGM prices
CANDIDATE: Physical demand accounting with scenario ranges
METRICS: margin MAE, demand interval coverage, sensitivity
NEGATIVE CASE: EV projection misclassified as realized; zero tailpipe catalyst for BEV but other uses separate
GATE: ≥10% lower margin MAE; rank stability across loading bounds; if not, publish scenario only
Report sourced facts, assumptions, calculations and hypotheses separately. Return BLOCKED for unverified data rights, missing prices or invalid timing. Do not fabricate results or approve real transactions. Output schema: claim_ledger, baseline, candidate, constraints, metrics, sensitivity, gate, blockers, reproducibility.
```
No execution performed.
