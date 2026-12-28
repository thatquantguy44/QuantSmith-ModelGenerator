# 17 — South Africa municipal arrears-to-sovereign contingent risk

Category: B — Domestic & Global Markets | Priority 91/100 | South Africa utility credit and sovereign rates

## Problem and decision
Municipal arrears can constrain utility liquidity without being immediately equivalent to sovereign debt; estimate conditional cash shortfall and guarantee risk.

## Preregistered hypothesis and falsification
Candidate outperforms credible baseline on independent eligible holdout only if: 10% lower next-report liquidity shortfall MAE; no unsupported guarantee recognition; sparse labels inconclusive. Otherwise fail or inconclusive for insufficient support. Business value: $170m monitored credit exposure x 5 bp assumed decision value (hypothetical).

## Mathematical design
A_t=A_(t-1)+Bill_t-Cash_t-Writeoff_t+u_t; L_s=max(0,OperatingNeed_s-Cash_s-verified funding_s); contingent sovereign draw G_s<=min(L_s,eligible guarantees_s) only with trigger. A arrears, all cash flows in ZAR.

## Methods
Baseline: Lagged Eskom debt and sovereign spread. Suggested candidate: Evidence-backed arrears bridge and scenario cash deficit. Advanced challenger: Hierarchical municipal collection transition and partial-ID guarantee draw.

## Data and timing
Public: Government Dec 14 announcement reports arrears at September 30; not guarantee calls or municipal-level payment history.
Licensed: Eskom and sovereign executable bond spreads, issuer financial history.
Permissioned: Optional approved credit exposures and guarantee terms.
Decision clock: At official release or issuer filing; separate arrears reference date from announcement date.
Leakage/survivorship: Assuming writeoffs are cash receipts, conflating utility arrears with sovereign liabilities.
- https://www.gov.za/news/media-advisories/government-activities/minister-kgosientsho-ramokgopa-engages-municipalities — public source page checked 2026-12-28; access does not imply redistribution rights.

## Economics and feasibility
All values USD thousands, assumptions only: 24-month build/data/maintenance cost 130; annual benefit 85 net of incremental execution frictions, launch delay 6 months; driver $170m monitored credit exposure x 5 bp assumed decision value. Undiscounted ROI = (B*(24-d)/12-C)/C = -1.9%; at 50% benefit -51.0%; zero benefit -100%; break-even annual benefit 86.7k. Capacity and value are not demonstrated; estimate spreads, fees, market impact, opportunity cost and adoption before approval.
Difficulty/production: High; data/guarantee details gate. Publication potential: Contingent sovereign risk through municipal utility collection; originality unverified. Novelty: Unlike SA outage earnings and budget breakevens: financial collections, contingent support.

## Status
Design only; empirical work, access, rights review and runtime implementation BLOCKED. No actual trading, measured savings or deployment.
