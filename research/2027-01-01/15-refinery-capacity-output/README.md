# README — US refinery capacity denominator and product-yield risk
B — Domestic/global quant | US energy commodities and equities | 15 | DESIGN ONLY — implementation/empirical validation BLOCKED.

Category: B — Domestic/global quant; US energy commodities and equities; score 92/100.

Problem/decision: Utilization can rise while physical output falls if capacity shrinks; product yields vary with slate.

Hypothesis/go threshold: 10% lower four-week distillate output MAE; secondary crack hedge only after cost test. Null: no material improvement over feasible baseline or any hard constraint violation.

Mathematics: Q_{p,t}=K_t u_t y_{p,t}; K operable capacity barrels/day, u comparable utilization, y product yield; account for processing gains, product aggregation and unit conversions, no forced sum-to-one; forecast product supply.

Baseline: Utilization-only seasonal regression. Candidate: Capacity × utilization × yield bridge. Advanced: Hierarchical PADD state-space yield and maintenance scenarios.

Input contract: PADD, capacity_vintage, utilization, input_bpd, product_output, publication_ts. Timing: At EIA weekly release; capacity vintage frozen; no future maintenance reports. Leakage/survivorship risks: Latest capacity denominator, future output, processing gain mishandling.

1. Public first: EIA Oct 22 analysis notes high 2026 utilization despite lower capacity; WPSR inputs and production. Verified source pages (not datasets downloaded):
- https://www.eia.gov/petroleum/supply/weekly/index.php
- https://www.eia.gov/TodayinEnergy/detail.php?id=68344
2. Licensed: licensed product futures and executable spreads. Obtain written research and retention rights; no redistribution.
3. Permissioned: permissioned exposure/cost scenarios optional. No actual records or identifiers in public repo. Verify granular availability, historical vintages and licensing before use.

Illustrative, undiscounted 24-month project ROI only: budget $110k (development/data/maintenance), annual net benefit $90k after direct execution friction, launch delay 5 months, driver $180m monitored exposure × 5 bp. ROI=(B*(24-d)/12-C)/C=29.5%; at 50% benefit -35.2%; zero benefit −100%; annual break-even $69.5k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.

Feasibility: Medium difficulty; public physical model feasible. Publication contribution: Capacity denominator effects in commodity supply. Novelty screen: Different from OPEC/crack forecasts: denominator and physical product-yield identification.

