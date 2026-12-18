# Handoff — US Bank CRE Repricing versus Maturity Wall
**QMG-20261218-19 | B — Domestic/global quantitative research | US regional bank credit | draft design, not implemented**

**Status:** documentation only; no implementation, tests, training, dependency lock, actual data or ROI validation. Owner unassigned. First task: verify bank,quarter,release,CRE class,disclosed reset/maturity,delinquency,macro; accepted filing only; failed/merged banks retained and construct a minimal synthetic fixture for CRE/assets and historic delinquency.

**BLOCKED:** bank spreads and loan histories access unverified; approved loan terms if needed requires permission. aggregate Call Reports lack loan terms/NOI; do not infer exact maturity. Novelty screen: Prior deposit beta and CMBS focus funding and securities, not loan reset vs maturity. Conceptual comparison only.

Preserve source versions, decision clock, holdout, seed, code/config hashes and solver tolerance. No private records in this public repo. Illustrative only, not measured: 24-month project expenditure $150k (engineering, data, maintenance); annual operating benefit $95k net of incremental execution costs, assumed after 7 months. Driver: $190m hypothetical bank exposure × 5bp assumed annual risk value. ROI=(B*(24-d)/12−C)/C=-10.3%; 50% benefit=-55.1%; zero benefit=−100%; break-even annual benefit $105.9k. No double counting; actual capacity/adoption/costs unverified.
