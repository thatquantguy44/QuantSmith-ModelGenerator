# SPEC — A03 — Borrower-Initiated Return Batch Timing and Relending
Status: proposed; US and European equity lending.
## Decision and falsification
Borrower returns release inventory irregularly; batch timing can make same-day relending infeasible. H1: Return-event hazard with cutoff-aware relending lowers realized inventory idle hours by 10% without treating unsettled returns as free stock. H0: candidate fails the preregistered gate against credible baseline. ≥10% fewer idle-share-hours and no incremental failed delivery on matched replay
## Model
min_a E[Σ_t (c_i I_idle,t Δt + c_f F_t)] with I_idle,t settled free shares, c_i USD/share/hour, F_t failed relending shares, a approved reservations; a≤settled free shares, eligibility and cutoff constraints.
## Contract
loan_id, return_notice_time, actual_settlement_time, security, shares, relending demand, cutoffs. Predict on received return notice; only settlement confirmation permits new delivery; retain censored outstanding loans. Record source ID, observation/effective, published, available_at, ingestion and immutable revision. No later record in earlier decision. Missing permissions or material inputs block.
## Traceability
REQ-01 represent domain state and constraints; AC-01 exact synthetic state reconstruction including late partial return and cancellation after notice; censored loan still open.
REQ-02 implement baseline Fixed expected return lag plus settled-only FIFO; AC-02 verify matched opportunity set and complete costs.
REQ-03 implement Competing-risk return completion survival and time-window assignment; AC-03 evaluate idle-share-hours, settlement SLA, net fee, failed deliveries against gate ≥10% fewer idle-share-hours and no incremental failed delivery on matched replay.
REQ-04 produce source-linked uncertainty and capacity report; AC-04 document Pilot one market/eligible securities; include booking, messaging and fail costs. and sensitivity to Borrower return notices not guaranteed; competing recalls and endogenous demand..
NFR-01 deterministic run ID/seed, version hashes and negative fixtures; NFR-02 no private disclosure or automatic actions; AC-05 reject future/unauthorized inputs, exact replay and independent review.
## Economics
Illustrative assumptions only (USD): 24-month all-in project cost $125k (development, data and maintenance); launch after 5 months; annual operating benefit net of direct incremental execution costs $130k, assumed from 2.6m eligible share-days × $0.05 net fee-equivalent per year. Gross 24-month benefit $205.8k; net ROI +64.7% = (benefit−cost)/cost. At 50% benefit realization ROI -17.7%; zero benefit −100%. No empirical validation, discounting, or double-counting permission. Break-even annual benefit $78.9k.
## Non-goals
No live action, legal certification, proven P&L or completed test. Borrower return notices not guaranteed; competing recalls and endogenous demand.
