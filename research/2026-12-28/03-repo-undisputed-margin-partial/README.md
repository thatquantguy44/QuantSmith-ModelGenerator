# 03 — Repo margin dispute undisputed-portion payment policy

Category: A — Securities Finance | Priority 94/100 | US and European bilateral repo

## Problem and decision
Disputing the total call need not imply deferring an approved undisputed amount; reduce uncovered exposure while preventing duplicate or excess cash transfers.

## Preregistered hypothesis and falsification
Candidate outperforms credible baseline on independent eligible holdout only if: 15% lower overdue undisputed dollar-hours; zero seeded duplicate/unauthorized payments; no missed hard deadlines. Otherwise fail or inconclusive for insufficient support. Business value: 1,000 avoided escalations x $100 net cost (hypothetical).

## Mathematical design
min sum_t (k_t y_t + p_t U_t + c_t z_t); U_t=max(0,M_t-sum_{u<=t} y_u); 0<=sum y<=authorized cumulative obligation; y cash transfers, M independently confirmed amount due, U uncovered due, z transfer count, k funding cost, p exposure penalty. Disputed incremental amount only after authorized resolution; mandatory deadlines hard.

## Methods
Baseline: All-or-nothing dispute workflow. Suggested candidate: Event-sourced constrained payment scheduler. Advanced challenger: Robust stochastic resolution-time optimization with idempotent transfer keys.

## Data and timing
Public: Policy report is general margin background, not a repo contractual rule; public aggregates omit disputes.
Licensed: Reference valuations and payment charges.
Permissioned: Call versions, approved undisputed amounts, settlement confirmations and agreement-specific deadlines.
Decision clock: At receipt of each authorized call or resolution event; payment initiation is not confirmation.
Leakage/survivorship: Post-resolution amounts contaminating original decisions; repeated messages.
- https://www.bis.org/publications/streamlining-variation-margin-processes-and-initial-margin-responsiveness-margin-models-non-centrally-cleared-markets — public source page checked 2026-12-28; access does not imply redistribution rights.
- https://www.financialresearch.gov/short-term-funding-monitor/datasets/repo/ — public source page checked 2026-12-28; access does not imply redistribution rights.

## Economics and feasibility
All values USD thousands, assumptions only: 24-month build/data/maintenance cost 110; annual benefit 100 net of incremental execution frictions, launch delay 5 months; driver 1,000 avoided escalations x $100 net cost. Undiscounted ROI = (B*(24-d)/12-C)/C = +43.9%; at 50% benefit -28.0%; zero benefit -100%; break-even annual benefit 69.5k. Capacity and value are not demonstrated; estimate spreads, fees, market impact, opportunity cost and adoption before approval.
Difficulty/production: Medium; high synthetic, conditional operations. Publication potential: Operational decision optimization with partial obligations; originality unverified. Novelty: Prior margin dispute triage predicts root cause; this chooses lawful partial cash performance.

## Status
Design only; empirical work, access, rights review and runtime implementation BLOCKED. No actual trading, measured savings or deployment.
