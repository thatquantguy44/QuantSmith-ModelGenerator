# 02 — Loaned-share rights subscription funding optimizer

Category: A — Securities Finance | Priority 95/100 | US equities / transferable and nontransferable rights

## Problem and decision
A rights issue requires rights delivery and subscription cash, not just an entitlement quantity; select owner-authorized exercise or sale workflow under cash and deadline constraints.

## Preregistered hypothesis and falsification
Candidate outperforms credible baseline on independent eligible holdout only if: 10% lower weighted missed authorized election value; zero unauthorized actions; cash and rights reconcile exactly. Otherwise fail or inconclusive for insufficient support. Business value: 800 avoided events x $125 net cost (hypothetical).

## Mathematical design
max sum_s p_s [x(P_s-K)+z R_s]-costs; b*x+z<=Q; K*x<=C; x,z integer nonnegative, x shares subscribed, b rights/share, z rights sold, Q confirmed rights, K subscription price, C approved funding, R_s right sale value, P_s resulting share value. Only owner-authorized actions; uncertain oversubscription not available.

## Methods
Baseline: Manual exercise/sale workflow using announced deadline. Suggested candidate: Integer allocation with rights and cash conservation. Advanced challenger: Scenario model with oversubscription uncertainty and late delivery risk.

## Data and timing
Public: Public terms and DTC workflow do not establish borrower obligations or owner elections.
Licensed: Corporate action feed, rights quotes and settlement fees.
Permissioned: Approved elections, contract rights, actual rights and cash balances.
Decision clock: After announcement version and owner instruction are received, before applicable rights cutoff; later allotment excluded.
Leakage/survivorship: Lookahead via final subscription allotment; invalid transferable-right assumption.
- https://dtcclearning.com/helpfiles/enterprise/ptspbs/Content/Topics/asset_svc/psop/about/about_psop.htm — public source page checked 2026-12-28; access does not imply redistribution rights.
- https://www.sec.gov/search-filings/edgar-application-programming-interfaces — public source page checked 2026-12-28; access does not imply redistribution rights.

## Economics and feasibility
All values USD thousands, assumptions only: 24-month build/data/maintenance cost 105; annual benefit 100 net of incremental execution frictions, launch delay 4 months; driver 800 avoided events x $125 net cost. Undiscounted ROI = (B*(24-d)/12-C)/C = +58.7%; at 50% benefit -20.6%; zero benefit -100%; break-even annual benefit 63.0k. Capacity and value are not demonstrated; estimate spreads, fees, market impact, opportunity cost and adoption before approval.
Difficulty/production: Medium; high synthetic, conditional operations. Publication potential: Joint financing and corporate action election feasibility; originality unverified. Novelty: Different from tender fulfillment and spinoff entitlement: simultaneous strike cash and rights consumption.

## Status
Design only; empirical work, access, rights review and runtime implementation BLOCKED. No actual trading, measured savings or deployment.
