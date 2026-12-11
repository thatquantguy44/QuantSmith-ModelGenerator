# SPEC — Rule 201 Trigger and Stock-Loan Demand Elasticity
ID QMG-20261211-05; A — Securities finance; US listed equities; status draft.
## Decision and falsification
Price-test activation can change immediate short-selling demand; borrow requests may shift differently than trading volume.
H1: Near-threshold matched trigger events improve next-day locate-arrival forecasts 10% over returns and volume alone; causal label only if diagnostics pass.
H0: Return/volume Poisson count model is not materially worse at comparable opportunity, cost and risk.
## Mathematical contract
Y_i=α+τT_i+f(x_i)+γZ_i+ε_i; x intraday minimum return relative to −10%, T official trigger status, Y next-session eligible locate count; restrict symmetric bandwidth and pre-event Z.
## Inputs and clocks
security × timestamp: official restriction activation, quote/trade history, locates, security master incl delistings. At verified trigger timestamp or next open; never use final intraday low to decide earlier. Record observed_at, published_at, available_at, effective_at, source_id, version and license class; available_at must be no earlier than lawful actual receipt. Preserve missingness and corrections.
## Requirements and acceptance
- REQ-001: establish input grain, units and clock; AC-001 rejects future and invalid records.
- REQ-002: implement Return/volume Poisson count model; AC-002 independent synthetic comparator with exact units and costs.
- REQ-003: implement Threshold-local event panel with matching; AC-003 compares on matched holdout with preregistered scope.
- REQ-004: AC-004 Count deviance, fill noninferiority; ≥10% lower deviance, density/balance and placebo checks; otherwise predictive only.
- NFR-001: AC-005 reproducible configuration, event lineage and independent validation; fail closed on unknown permissions.
## Risks
Price crossing endogenous; repeated triggers, halts, exceptions and close-to-close misclassification.
## Economics
Illustrative only: total 24-month project cost $150k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $100k after 7 months. Lever: $500m eligible avg inventory × 2bp annual incremental net fee = $100k/year, only if live shadow confirms. Base ROI -5.6%, 50% benefit ROI -52.8%, zero benefit −100%; break-even annual benefit $105.9k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.
No execution, legal/tax determination or financial performance claim.
