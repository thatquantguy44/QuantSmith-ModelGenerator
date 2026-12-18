# Handoff — Municipal Tax-Equivalent Crossover Curve
**QMG-20261218-16 | B — Domestic/global quantitative research | US munis/Treasuries | draft design, not implemented**

**Status:** documentation only; no implementation, tests, training, dependency lock, actual data or ROI validation. Owner unassigned. First task: verify CUSIP,trade time,yield convention,call schedule,tax status,curve,bid/ask; known terms and quotes only; no future corrections and construct a minimal synthetic fixture for nominal muni/Treasury ratio.

**BLOCKED:** historical executable quotes and reference data access unverified; approved mandate tax scenarios only requires permission. tax rates heterogeneous; public trades not executable quotes. Novelty screen: Prior muni calls and insurance focus exercise/credit, not tax crossover. Conceptual comparison only.

Preserve source versions, decision clock, holdout, seed, code/config hashes and solver tolerance. No private records in this public repo. Illustrative only, not measured: 24-month project expenditure $135k (engineering, data, maintenance); annual operating benefit $85k net of incremental execution costs, assumed after 6 months. Driver: $170m eligible hypothetical exposure × 5bp annual net value. ROI=(B*(24-d)/12−C)/C=-5.6%; 50% benefit=-52.8%; zero benefit=−100%; break-even annual benefit $90.0k. No double counting; actual capacity/adoption/costs unverified.
