# PROMPT — B11 — Euro-Area Signed Wage Agreement Coverage and Services Inflation
Proposed reusable prompt:
```text
Act as a skeptical quant researcher for Euro area, country panels.
HYPOTHESIS: Coverage-weighted signed-wage signals improve six-month services inflation MAE by 10% over autoregression and lagged wages.
MODEL: π_c,t+h=α_c+ρπ_c,t+β w_c,t(h)·κ_c,t(h)+γZ_c,t+ε; π annualized services inflation, w signed negotiated wage growth, κ employee coverage [0,1], h=6 months; compare unweighted wage model.
INPUT: {{AS_OF_UTC}}, {{APPROVED_SOURCE_IDS}}, {{HOLDOUT}}, {{COSTS}}, {{CONSTRAINTS}}, {{SEED}}
REQUIRED DATA: wage tracker release vintage, coverage, smoothed/unsmoothed wages, HICP flash/final, productivity, country
TIME RULE: After tracker public release, forecast future HICP; separate flash/final and freeze vintage; horizon coverage not realized wage data.
BASELINE: AR services inflation plus lagged wages
CANDIDATE: Coverage-weighted hierarchical distributed lag
METRICS: MAE pp, interval coverage, country holdout stability
NEGATIVE CASE: later agreement backfilled into old vintage; low coverage at far horizon
GATE: ≥10% lower MAE vs both baselines; ≥80% empirical coverage for 90% interval; no one-country dependence
Report sourced facts, assumptions, calculations and hypotheses separately. Return BLOCKED for unverified data rights, missing prices or invalid timing. Do not fabricate results or approve real transactions. Output schema: claim_ledger, baseline, candidate, constraints, metrics, sensitivity, gate, blockers, reproducibility.
```
No execution performed.
