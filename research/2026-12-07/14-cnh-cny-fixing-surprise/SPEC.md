# SPEC — B14 — China RMB Fixing Surprise and Offshore Hedge Basis
Status: proposed; China / Hong Kong FX.
## Decision and falsification
Official fixing and offshore tradable exchange rates may diverge; hedgers need to distinguish a policy signal from ordinary carry. H1: A pre-fix expected-parity residual improves one-day CNH hedge-error MAE by 10% over prior-close basis. H0: candidate fails the preregistered gate against credible baseline. ≥10% lower hedge RMSE and no worse 95% ES at same cost; no CNY access assumption
## Model
s_t=log(Fix_t)−log(E_{t−}[Fix_t]); b_t=log(CNH_t)−log(CNY_t); min_h E[(r_exposure−h r_hedge)^2]+c|Δh|; h bounded by authorized offshore notional. Quotes USD/CNY convention fixed.
## Contract
official central parity, prior CNY close, basket currencies, CNH/CNY quotes, forward points, holidays. Expectation frozen before fixing; trading decision only after actual publication and executable offshore quote; align local clocks. Record source ID, observation/effective, published, available_at, ingestion and immutable revision. No later record in earlier decision. Missing permissions or material inputs block.
## Traceability
REQ-01 represent domain state and constraints; AC-01 exact synthetic state reconstruction including holiday mismatch, inverted quote sign, revised expectation.
REQ-02 implement baseline Prior-close basis and fixed hedge; AC-02 verify matched opportunity set and complete costs.
REQ-03 implement Release-aligned residual + error-correction hedge; AC-03 evaluate hedge RMSE, cost-adjusted tracking error, tail loss against gate ≥10% lower hedge RMSE and no worse 95% ES at same cost; no CNY access assumption.
REQ-04 produce source-linked uncertainty and capacity report; AC-04 document Offshore instruments only where approved; depth/spread, rollover and capital constraints. and sensitivity to Fixing formation may change and offshore/onshore access differs; no claim of intervention..
NFR-01 deterministic run ID/seed, version hashes and negative fixtures; NFR-02 no private disclosure or automatic actions; AC-05 reject future/unauthorized inputs, exact replay and independent review.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $145k (development, data and maintenance); launch after 7 months; annual operating benefit net of direct incremental execution costs $105k, assumed from $100m eligible hedge exposure × 10.5 bps annual net tracking-cost saving scenario. Gross 24-month benefit $148.8k; net ROI +2.6% = (benefit−cost)/cost. At 50% benefit realization ROI -48.7%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $102.4k.
## Non-goals
No live action, legal certification, proven P&L or completed test. Fixing formation may change and offshore/onshore access differs; no claim of intervention.
