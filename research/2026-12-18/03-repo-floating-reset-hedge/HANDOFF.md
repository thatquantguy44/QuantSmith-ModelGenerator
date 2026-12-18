# Handoff — Floating Repo Reset Exposure Hedge
**QMG-20261218-03 | A — Securities finance | US dollar repo | draft design, not implemented**

**Status:** documentation only; no implementation, tests, training, dependency lock, actual data or ROI validation. Owner unassigned. First task: verify reset date, index, lag, notional, day count, futures/OIS bid/ask; only pre-decision quotes and first available fixings and construct a minimal synthetic fixture for static notional hedge.

**BLOCKED:** executable OIS/futures historical quotes access unverified; approved contracts and hedge budgets requires permission. benchmark not equivalent to book funding; hedge may worsen tail. Novelty screen: Prior term structure selects tenor; reset convention audits accrual, not risk hedge. Conceptual comparison only.

Preserve source versions, decision clock, holdout, seed, code/config hashes and solver tolerance. No private records in this public repo. Illustrative only, not measured: 24-month project expenditure $150k (engineering, data, maintenance); annual operating benefit $110k net of incremental execution costs, assumed after 6 months. Driver: $1bn eligible average funding × 1.1bp net annual risk-cost assumption. ROI=(B*(24-d)/12−C)/C=+10.0%; 50% benefit=-45.0%; zero benefit=−100%; break-even annual benefit $100.0k. No double counting; actual capacity/adoption/costs unverified.
