# SPEC — A02 — Treasury Futures Margin Shock to Repo Demand
Status: proposed; US Treasury futures and repo.
## Decision and falsification
Variation margin on leveraged Treasury hedges may induce funding demand separately from price or issuance shocks. H1: Lag-safe futures-margin proxies improve five-day funding-volume tail forecasts by 10% over repo-only history. H0: candidate fails the preregistered gate against credible baseline. ≥10% lower holdout 90th-percentile pinball loss at comparable coverage; robust excluding 2020
## Model
Qτ(V_{t+5}|X_t)=aτ+bτ M_t+cτ Z_t; M_t=Σ_k max(0,-q_k ΔF_k m_k), q_k signed futures positions, m_k dollar multiplier, V future repo volume USD. q from last released aggregate; proxy not trader-level VM.
## Contract
contract, signed category position, futures settlement price, multiplier, rate/volume vintage, issuance controls. Weekly COT after actual Friday publication; settlement and OFR releases after their published timestamps; forecast next five sessions. Record source ID, observation/effective, published, available_at, ingestion and immutable revision. No later record in earlier decision. Missing permissions or material inputs block.
## Traceability
REQ-01 represent domain state and constraints; AC-01 exact synthetic state reconstruction including Tuesday position observed only Friday; futures roll must not create cash loss.
REQ-02 implement baseline Historical repo volume and rate lags; AC-02 verify matched opportunity set and complete costs.
REQ-03 implement Quantile regression using signed margin shock proxies; AC-03 evaluate pinball loss, exceedance calibration, alert precision against gate ≥10% lower holdout 90th-percentile pinball loss at comparable coverage; robust excluding 2020.
REQ-04 produce source-linked uncertainty and capacity report; AC-04 document Weekly risk alerts first; no inferred actionable CUSIP quote; licensed settlement history for sizing. and sensitivity to COT categories do not identify basis trades; reverse causality and double counting..
NFR-01 deterministic run ID/seed, version hashes and negative fixtures; NFR-02 no private disclosure or automatic actions; AC-05 reject future/unauthorized inputs, exact replay and independent review.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $145k (development, data and maintenance); launch after 6 months; annual operating benefit net of direct incremental execution costs $110k, assumed from 550 risk-review hours × $160 plus $22k avoided investigation per year. Gross 24-month benefit $165.0k; net ROI +13.8% = (benefit−cost)/cost. At 50% benefit realization ROI -43.1%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $96.7k.
## Non-goals
No live action, legal certification, proven P&L or completed test. COT categories do not identify basis trades; reverse causality and double counting.
