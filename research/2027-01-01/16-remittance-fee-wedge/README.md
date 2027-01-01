# README — Remittance fee wedge and recipient-currency cash receipts
B — Domestic/global quant | Emerging-market FX, Mexico/Central America | 16 | DESIGN ONLY — implementation/empirical validation BLOCKED.

Category: B — Domestic/global quant; Emerging-market FX, Mexico/Central America; score 85/100.

Problem/decision: The same gross remittance value can yield different recipient purchasing power when corridor fees and FX spreads vary.

Hypothesis/go threshold: 10% lower next-quarter comparable net-receipt forecast MAE; if target unavailable stop, no tradable FX claim. Null: no material improvement over feasible baseline or any hard constraint violation.

Mathematics: NetReceipt_{c,t}=Gross_{c,t}(1−κ_{c,v}) × FX_{c,t}; κ effective cost share from known corridor survey vintage, 0≤κ≤1; distinguish sender-paid from deducted fees, report scenario bounds. Forecast official comparable receipts only if definitions align.

Baseline: Gross flows, seasonality and FX. Candidate: Corridor-weighted cost scenario regression. Advanced: Hierarchical fee-incidence bounds and selection sensitivity.

Input contract: corridor, survey_quote_date, release_ts, cost_component, flow, fx, fee_incidence. Timing: At actual quarterly survey publication; no latest fee backfill; flow release lag. Leakage/survivorship risks: Survey quote not transaction; official flows may already net costs; route selection.

1. Public first: World Bank Remittance Prices Worldwide public catalog; licenses and restrictions differ. Verified source pages (not datasets downloaded):
- https://datacatalog.worldbank.org/search/dataset/0037898/remittance-prices-worldwide
2. Licensed: licensed FX and corridor transaction aggregates. Obtain written research and retention rights; no redistribution.
3. Permissioned: permissioned fee incidence and actual receipts if obtainable. No actual records or identifiers in public repo. Verify granular availability, historical vintages and licensing before use.

Illustrative, undiscounted 24-month project ROI only: budget $130k (development/data/maintenance), annual net benefit $65k after direct execution friction, launch delay 7 months, driver $130m monitored exposure × 5 bp hypothetical decision value. ROI=(B*(24-d)/12-C)/C=-29.2%; at 50% benefit -64.6%; zero benefit −100%; annual break-even $91.8k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.

Feasibility: High difficulty; target data blocked. Publication contribution: Measurement bounds for cross-border transfer frictions. Novelty screen: Different from Philippines origin mix: recipient cash cost and fee incidence.

