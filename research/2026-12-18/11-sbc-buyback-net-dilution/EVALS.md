# Evaluation — Stock Compensation Net Dilution versus Buyback Offset
**QMG-20261218-11 | B — Domestic/global quantitative research | US equities | draft design, not implemented**

Null: no material improvement against feasible buyback yield and lagged share growth. Candidate accession-aware share bridge + panel regression; compare interval issuance residual and delisted-issuer panel only with frozen validation.

Primary gate: Improve next-year share growth MAE 10% over buyback yield and lagged growth. Treat this as a proposed threshold; preregister before looking at holdout. Reject if threshold fails or any mandatory constraint is violated; inconclusive if insufficient observations.

Metrics and negative fixtures: MAE, residual, evidence precision 98%; split and treasury retirement. Stress SBC expense not shares; weighted-average versus endpoint distinction. Temporal holdouts with embargo for overlapping targets, include failed/delisted entities when applicable, no future revisions; synthetic deterministic cases must pass all invariants. For predictive models report paired block-bootstrap intervals and multiple-testing adjustment; compare uncertainty and no-action. For deterministic models report fixture coverage and adjudicated false positives independently. Match costs, legal limits and opportunity sets. Illustrative only, not measured: 24-month project expenditure $115k (engineering, data, maintenance); annual operating benefit $125k net of incremental execution costs, assumed after 4 months. Driver: $250m monitored equity × 5bp assumed annual net decision value. ROI=(B*(24-d)/12−C)/C=+81.2%; 50% benefit=-9.4%; zero benefit=−100%; break-even annual benefit $69.0k. No double counting; actual capacity/adoption/costs unverified.

Shadow gate: human review of source rights, exact implementation, out-of-sample performance and independent replication; no automatic action. No tests run.
