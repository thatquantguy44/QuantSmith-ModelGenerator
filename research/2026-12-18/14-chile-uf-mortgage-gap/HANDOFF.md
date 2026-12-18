# Handoff — Chile UF Mortgage Indexation Asset-Liability Gap
**QMG-20261218-14 | B — Domestic/global quantitative research | Chile bank credit and CLP rates | draft design, not implemented**

**Status:** documentation only; no implementation, tests, training, dependency lock, actual data or ROI validation. Owner unassigned. First task: verify bank,quarter,UF asset/liability,announced daily path,NII,curve; use monthly schedule only after publication and filing as-of and construct a minimal synthetic fixture for nominal rates and loan growth.

**BLOCKED:** Chile security and curve history access unverified; optional approved bank exposure requires permission. hedges, repricing and accounting detail may be missing. Novelty screen: Canada renewals and J-REIT rate reset differ from UF asset/liability mismatch. Conceptual comparison only.

Preserve source versions, decision clock, holdout, seed, code/config hashes and solver tolerance. No private records in this public repo. Illustrative only, not measured: 24-month project expenditure $130k (engineering, data, maintenance); annual operating benefit $90k net of incremental execution costs, assumed after 6 months. Driver: $180m monitoring exposure × 5bp assumed annual risk value. ROI=(B*(24-d)/12−C)/C=+3.8%; 50% benefit=-48.1%; zero benefit=−100%; break-even annual benefit $86.7k. No double counting; actual capacity/adoption/costs unverified.
