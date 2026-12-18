# Handoff — Collateral Security Maturity Coverage Cliff
**QMG-20261218-09 | A — Securities finance | US Treasury collateral | draft design, not implemented**

**Status:** documentation only; no implementation, tests, training, dependency lock, actual data or ROI validation. Owner unassigned. First task: verify CUSIP,maturity,coupon,lot,pledge,coverage,lead time; issue terms known before planning; no unsettled proceeds counted and construct a minimal synthetic fixture for replace on maturity day.

**BLOCKED:** bond marks and funding prices access unverified; encumbrances and authorized routes requires permission. public Treasury stock not pledged inventory; contract rights differ. Novelty screen: Prior maturity gap is financing liabilities, not collateral asset expiry. Conceptual comparison only.

Preserve source versions, decision clock, holdout, seed, code/config hashes and solver tolerance. No private records in this public repo. Illustrative only, not measured: 24-month project expenditure $130k (engineering, data, maintenance); annual operating benefit $100k net of incremental execution costs, assumed after 6 months. Driver: $500m collateral × 2bp assumed net annual transfer/buffer cost reduction. ROI=(B*(24-d)/12−C)/C=+15.4%; 50% benefit=-42.3%; zero benefit=−100%; break-even annual benefit $86.7k. No double counting; actual capacity/adoption/costs unverified.
