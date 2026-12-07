# SPEC — B19 — International ETF Holiday Fair-Value Hedge Error
Status: proposed; US-listed funds holding Asia/Europe equities.
## Decision and falsification
Underlying exchanges may be closed while ETFs trade, so reported premium can mix stale valuation with genuine liquidity cost. H1: Market-clock-adjusted proxy fair value reduces next-open basket hedge error by 10% versus unadjusted local-close NAV and simple regional beta. H0: candidate fails the preregistered gate against credible baseline. ≥10% lower RMSE vs both baselines; report official fair-valued NAV separately; no arbitrage claim
## Model
FV_t=Σ_i w_i P_i,last FX_i,t exp(β_i r_proxy,t); weights known at t, P local close and FX USD conversion; hedge z minimizes expected squared reopening error plus costs; cap participation and no claim of creation access.
## Contract
ETF quotes, public holdings snapshots, official NAV methodology, local calendars/closes, FX and proxy futures. Freeze as-of holdings and local market close; only proxy moves observed before decision; next open is outcome, not feature. Record source ID, observation/effective, published, available_at, ingestion and immutable revision. No later record in earlier decision. Missing permissions or material inputs block.
## Traceability
REQ-01 represent domain state and constraints; AC-01 exact synthetic state reconstruction including US holiday/local market open, daylight saving, already fair-valued official NAV.
REQ-02 implement baseline Local-close NAV and simple regional beta; AC-02 verify matched opportunity set and complete costs.
REQ-03 implement Market-clock conditional fair-value interval; AC-03 evaluate next-open hedge RMSE, interval coverage, net spread cost against gate ≥10% lower RMSE vs both baselines; report official fair-valued NAV separately; no arbitrage claim.
REQ-04 produce source-linked uncertainty and capacity report; AC-04 document Shadow only for liquid ETFs; include FX and hedge bid/ask, no AP assumption. and sensitivity to ETF portfolio may change and fair valuation vendor methodology is unknown..
NFR-01 deterministic run ID/seed, version hashes and negative fixtures; NFR-02 no private disclosure or automatic actions; AC-05 reject future/unauthorized inputs, exact replay and independent review.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $135k (development, data and maintenance); launch after 6 months; annual operating benefit net of direct incremental execution costs $100k, assumed from $100m annual eligible hedge turnover × 10 bps avoided tracking cost. Gross 24-month benefit $150.0k; net ROI +11.1% = (benefit−cost)/cost. At 50% benefit realization ROI -44.4%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $90.0k.
## Non-goals
No live action, legal certification, proven P&L or completed test. ETF portfolio may change and fair valuation vendor methodology is unknown.
