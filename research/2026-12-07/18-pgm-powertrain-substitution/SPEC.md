# SPEC — B18 — South African PGM Powertrain-Mix Demand and Relative Margin
Status: proposed; South Africa / global autos / platinum and palladium.
## Decision and falsification
EV and hybrid adoption affect autocatalyst demand differently; headline total vehicle sales can obscure PGM-specific demand. H1: Powertrain-weighted PGM demand scenarios improve annual producer margin forecasts by 10% vs aggregate auto sales and metal prices. H0: candidate fails the preregistered gate against credible baseline. ≥10% lower margin MAE; rank stability across loading bounds; if not, publish scenario only
## Model
D_m,t=Σ_p N_p,t ℓ_m,p,t; N vehicles by powertrain, ℓ grams of metal m per vehicle, D grams; margin=Σ_m P_m Q_m−cost; loading intervals, no assumed exact substitution, regional mix constraints.
## Contract
IEA sales by powertrain, USGS supply, loadings ranges, producer volumes/cost, prices and FX. Use only observed historical EV data released at t; projections explicit scenario, never actual; annual report release vintages. Record source ID, observation/effective, published, available_at, ingestion and immutable revision. No later record in earlier decision. Missing permissions or material inputs block.
## Traceability
REQ-01 represent domain state and constraints; AC-01 exact synthetic state reconstruction including EV projection misclassified as realized; zero tailpipe catalyst for BEV but other uses separate.
REQ-02 implement baseline Aggregate car sales and trailing PGM prices; AC-02 verify matched opportunity set and complete costs.
REQ-03 implement Physical demand accounting with scenario ranges; AC-03 evaluate margin MAE, demand interval coverage, sensitivity against gate ≥10% lower margin MAE; rank stability across loading bounds; if not, publish scenario only.
REQ-04 produce source-linked uncertainty and capacity report; AC-04 document Quarterly/annual scenario tool; commodity hedges require licensed price/depth and contract basis. and sensitivity to Unknown catalyst loadings and recycled supply; metal prices endogenous..
NFR-01 deterministic run ID/seed, version hashes and negative fixtures; NFR-02 no private disclosure or automatic actions; AC-05 reject future/unauthorized inputs, exact replay and independent review.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $140k (development, data and maintenance); launch after 7 months; annual operating benefit net of direct incremental execution costs $75k, assumed from 375 analyst hours × $160 plus $15k annual reusable data savings. Gross 24-month benefit $106.3k; net ROI -24.1% = (benefit−cost)/cost. At 50% benefit realization ROI -62.1%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $98.8k.
## Non-goals
No live action, legal certification, proven P&L or completed test. Unknown catalyst loadings and recycled supply; metal prices endogenous.
