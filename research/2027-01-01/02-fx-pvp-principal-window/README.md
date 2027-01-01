# README — Collateral FX payment-versus-payment principal window
A — Securities finance | Global cross-currency SFT | 02 | DESIGN ONLY — implementation/empirical validation BLOCKED.

Category: A — Securities finance; Global cross-currency SFT; score 92/100.

Problem/decision: Choose authorized FX settlement route for cash collateral conversions; replacement cost is not the same as full principal at risk.

Hypothesis/go threshold: 15% lower exposure dollar-hours at ≤2% execution-cost increase; zero unauthorized routes. Null: no material improvement over feasible baseline or any hard constraint violation.

Mathematics: min_x sum_j x_j(c_j+λ E[∫ P_j(t)dt]); x binary, one route per eligible conversion, P unsettled paid principal after irrevocable outflow before receipt, c execution fee; deadlines, currencies and liquidity constraints.

Baseline: Cheapest eligible FX route. Candidate: Timestamped principal-exposure ledger and route comparison. Advanced: Scenario network flow with settlement delays and currency-specific PvP eligibility.

Input contract: conversion_id, currency_pair, route, irrevocable_pay_at, final_receipt_at, amount, fee. Timing: Decision before instruction cutoff; final receipts are labels, not features. Leakage/survivorship risks: Using instruction time as finality; assuming all pairs PvP eligible; matched sample selection.

1. Public first: BIS article explains principal settlement risk; not SFT-level logs. Verified source pages (not datasets downloaded):
- https://www.bis.org/publications/qr-202212/fx-settlement-risk-unsettled-issue
2. Licensed: licensed FX execution and settlement fee schedules. Obtain written research and retention rights; no redistribution.
3. Permissioned: permissioned payment finality records and legal route eligibility. No actual records or identifiers in public repo. Verify granular availability, historical vintages and licensing before use.

Illustrative, undiscounted 24-month project ROI only: budget $140k (development/data/maintenance), annual net benefit $90k after direct execution friction, launch delay 7 months, driver $450m annual eligible conversions × 2 bp net avoided cost. ROI=(B*(24-d)/12-C)/C=-8.9%; at 50% benefit -54.5%; zero benefit −100%; annual break-even $98.8k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.

Feasibility: Read-only risk monitor; high difficulty; contract approval required. Publication contribution: Settlement principal risk versus mark-to-market risk. Novelty screen: Different from collateral FX hedge: principal exchange settlement risk.

