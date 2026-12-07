# SPEC — B16 — India Small-Cap Mutual Fund Flow Pressure and Exit Costs
Status: proposed; India domestic equities.
## Decision and falsification
Fund category subscriptions and redemptions may be large relative to small-cap trading depth; ownership snapshots alone miss flow pressure. H1: Flow-to-lagged-holdings pressure improves next-month liquidity-tail pinball loss by 10% vs ADV and volatility. H0: candidate fails the preregistered gate against credible baseline. ≥10% lower pinball loss with matched alert rate; stable across excluded fund families
## Model
P_i,t=Σ_f Flow_f,t w_i,f,t−1 / max(ADV_i,t−1,ε), in trading days; Flow INR, w lagged portfolio share, ADV INR/day. Estimate Q90(spread/impact|P,X); cap proposed trade ≤5% trailing ADV and actual mandate.
## Contract
AMFI release category flows, fund-level flows/AUM, lagged disclosed holdings, ADV, quotes, fees. Only published monthly reports and previously available holdings; fund-level missingness not imputed from aggregate as fact. Record source ID, observation/effective, published, available_at, ingestion and immutable revision. No later record in earlier decision. Missing permissions or material inputs block.
## Traceability
REQ-01 represent domain state and constraints; AC-01 exact synthetic state reconstruction including flow release after month end; dissolved fund; stale holdings.
REQ-02 implement baseline ADV/volatility-only liquidity risk; AC-02 verify matched opportunity set and complete costs.
REQ-03 implement Flow-weighted pressure quantile panel; AC-03 evaluate pinball loss, tail alert recall, realized slippage against gate ≥10% lower pinball loss with matched alert rate; stable across excluded fund families.
REQ-04 produce source-linked uncertainty and capacity report; AC-04 document Start category-level monitor; fund-level data and capacity constraints required for execution. and sensitivity to Flows react to returns; public aggregate insufficient for stock attribution..
NFR-01 deterministic run ID/seed, version hashes and negative fixtures; NFR-02 no private disclosure or automatic actions; AC-05 reject future/unauthorized inputs, exact replay and independent review.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $140k (development, data and maintenance); launch after 7 months; annual operating benefit net of direct incremental execution costs $110k, assumed from $100m turnover × 11 bps annual avoided execution cost. Gross 24-month benefit $155.8k; net ROI +11.3% = (benefit−cost)/cost. At 50% benefit realization ROI -44.3%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $98.8k.
## Non-goals
No live action, legal certification, proven P&L or completed test. Flows react to returns; public aggregate insufficient for stock attribution.
