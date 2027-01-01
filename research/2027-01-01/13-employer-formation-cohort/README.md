# README — US employer formation cohort and small-business credit
B — Domestic/global quant | US macro and regional banks | 13 | DESIGN ONLY — implementation/empirical validation BLOCKED.

Category: B — Domestic/global quant; US macro and regional banks; score 94/100.

Problem/decision: Business applications may not convert into employers; high-propensity and wage-planned cohorts may improve future credit-demand forecasts.

Hypothesis/go threshold: 10% lower next-four-quarter employer formation RMSE; secondary bank credit MAE improvement preregistered. Null: no material improvement over feasible baseline or any hard constraint violation.

Mathematics: F_t=Σ_k A_{t−k}p_k+u_t; A applications, F realized employer formations, p_k≥0, Σp≤1 over horizon; separate high-propensity subgroup without double counting; future bank loan growth panel y=α+β Fhat+γX.

Baseline: Total applications and lagged lending growth. Candidate: Constrained cohort conversion regression. Advanced: Hierarchical nowcast with vintage and composition uncertainty.

Input contract: region, NAICS, application_cohort, subtype, release_date, realized_formation, loan_growth. Timing: Monthly at actual Census release; projected formations are baseline features not realized labels. Leakage/survivorship risks: Revised seasonal factors; cohort labels mature after holdout; overlapping high-propensity categories.

1. Public first: Census BFS publishes applications and 4/8-quarter formation series. Verified source pages (not datasets downloaded):
- https://www.census.gov/data/tables/time-series/econ/bfs/business-formation-statistics.html
2. Licensed: licensed regional bank equity and credit data. Obtain written research and retention rights; no redistribution.
3. Permissioned: permissioned analyst exposure mappings. No actual records or identifiers in public repo. Verify granular availability, historical vintages and licensing before use.

Illustrative, undiscounted 24-month project ROI only: budget $100k (development/data/maintenance), annual net benefit $90k after direct execution friction, launch delay 4 months, driver $180m monitored bank exposure × 5 bp. ROI=(B*(24-d)/12-C)/C=50.0%; at 50% benefit -25.0%; zero benefit −100%; annual break-even $60.0k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.

Feasibility: Medium difficulty; high public research feasibility. Publication contribution: Business entry composition and regional credit transmission. Novelty screen: Unlike approvals-to-construction: conversion into employer firms and credit demand.

