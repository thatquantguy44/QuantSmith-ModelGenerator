# SPEC — B17 — UK Gilt LDI Nonlinear Duration-Liquidity Feedback
Status: proposed; United Kingdom rates.
## Decision and falsification
A linear DV01 stress ignores nonlinear forced selling when derivative margin drains pension liquidity. H1: Liquidity-triggered convex feedback improves held-out gilt curve stress-tail calibration over duration-only stress. H0: candidate fails the preregistered gate against credible baseline. ≥10% lower holdout stress quantile loss; no calibration exclusively on 2022; bounded results under shocks
## Model
Sell_s=max(0,VM_s−B_s)/cash_per_unit; Δy_s=shock_s+λ Sell_s; VM_s from signed derivative value change GBP, B liquid cash GBP, λ yield bps/unit sold; cap sales by eligible holdings, require stable or bounded fixed point.
## Contract
nominal/real gilt curves, swap DV01 proxies, stress buffer scenarios, market depth and historical liquidity. BoE curves only after published following-day update; no use of same-day future public curve; stress scenarios use as-of exposures. Record source ID, observation/effective, published, available_at, ingestion and immutable revision. No later record in earlier decision. Missing permissions or material inputs block.
## Traceability
REQ-01 represent domain state and constraints; AC-01 exact synthetic state reconstruction including negative cash, illiquid sale cap, nonconvergent feedback.
REQ-02 implement baseline Linear duration shock with fixed liquidity cost; AC-02 verify matched opportunity set and complete costs.
REQ-03 implement Piecewise threshold feedback simulation; AC-03 evaluate tail exceedance calibration, stress yield error, sensitivity against gate ≥10% lower holdout stress quantile loss; no calibration exclusively on 2022; bounded results under shocks.
REQ-04 produce source-linked uncertainty and capacity report; AC-04 document Scenario/risk tool only initially; no implied tradable gilt levels. and sensitivity to Public curves do not reveal actual LDI leverage; microdata access required to validate causality..
NFR-01 deterministic run ID/seed, version hashes and negative fixtures; NFR-02 no private disclosure or automatic actions; AC-05 reject future/unauthorized inputs, exact replay and independent review.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $160k (development, data and maintenance); launch after 8 months; annual operating benefit net of direct incremental execution costs $80k, assumed from 400 stress-review hours × $150 plus $20k annual scenario tooling savings. Gross 24-month benefit $106.7k; net ROI -33.3% = (benefit−cost)/cost. At 50% benefit realization ROI -66.7%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $120.0k.
## Non-goals
No live action, legal certification, proven P&L or completed test. Public curves do not reveal actual LDI leverage; microdata access required to validate causality.
