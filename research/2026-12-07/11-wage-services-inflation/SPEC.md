# SPEC — B11 — Euro-Area Signed Wage Agreement Coverage and Services Inflation
Status: proposed; Euro area, country panels.
## Decision and falsification
Forward wage tracker signals have uneven coverage and can mislead services-inflation forecasts. H1: Coverage-weighted signed-wage signals improve six-month services inflation MAE by 10% over autoregression and lagged wages. H0: candidate fails the preregistered gate against credible baseline. ≥10% lower MAE vs both baselines; ≥80% empirical coverage for 90% interval; no one-country dependence
## Model
π_c,t+h=α_c+ρπ_c,t+β w_c,t(h)·κ_c,t(h)+γZ_c,t+ε; π annualized services inflation, w signed negotiated wage growth, κ employee coverage [0,1], h=6 months; compare unweighted wage model.
## Contract
wage tracker release vintage, coverage, smoothed/unsmoothed wages, HICP flash/final, productivity, country. After tracker public release, forecast future HICP; separate flash/final and freeze vintage; horizon coverage not realized wage data. Record source ID, observation/effective, published, available_at, ingestion and immutable revision. No later record in earlier decision. Missing permissions or material inputs block.
## Traceability
REQ-01 represent domain state and constraints; AC-01 exact synthetic state reconstruction including later agreement backfilled into old vintage; low coverage at far horizon.
REQ-02 implement baseline AR services inflation plus lagged wages; AC-02 verify matched opportunity set and complete costs.
REQ-03 implement Coverage-weighted hierarchical distributed lag; AC-03 evaluate MAE pp, interval coverage, country holdout stability against gate ≥10% lower MAE vs both baselines; ≥80% empirical coverage for 90% interval; no one-country dependence.
REQ-04 produce source-linked uncertainty and capacity report; AC-04 document Monthly risk nowcast first; trading requires executable rates costs and policy approval. and sensitivity to Coverage endogeneity, overlapping wage horizons and energy/tax effects..
NFR-01 deterministic run ID/seed, version hashes and negative fixtures; NFR-02 no private disclosure or automatic actions; AC-05 reject future/unauthorized inputs, exact replay and independent review.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $120k (development, data and maintenance); launch after 5 months; annual operating benefit net of direct incremental execution costs $110k, assumed from 550 analyst hours × $160 plus $22k avoided research duplication. Gross 24-month benefit $174.2k; net ROI +45.1% = (benefit−cost)/cost. At 50% benefit realization ROI -27.4%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $75.8k.
## Non-goals
No live action, legal certification, proven P&L or completed test. Coverage endogeneity, overlapping wage horizons and energy/tax effects.
