# Handoff — BIS Effective FX Weight Vintage Import-Cost Exposure
**QMG-20261218-20 | B — Domestic/global quantitative research | Multi-country including EM | draft design, not implemented**

**Status:** documentation only; no implementation, tests, training, dependency lock, actual data or ROI validation. Owner unassigned. First task: verify country,partner,weight vintage/release,FX,producer price release; prohibit weights based on future trade years; country holdout and construct a minimal synthetic fixture for published NEER + AR.

**BLOCKED:** archived import weights/FX and tradable quotes access unverified; optional cross-country risk budgets requires permission. BIS weights reflect competition not importer-specific exposure; archived weights may be missing. Novelty screen: Trade shocks and portfolio FX hedge differ from vintage-weighted import-cost exposure. Conceptual comparison only.

Preserve source versions, decision clock, holdout, seed, code/config hashes and solver tolerance. No private records in this public repo. Illustrative only, not measured: 24-month project expenditure $120k (engineering, data, maintenance); annual operating benefit $75k net of incremental execution costs, assumed after 5 months. Driver: $150m hypothetical monitoring exposure × 5bp annual net value. ROI=(B*(24-d)/12−C)/C=-1.0%; 50% benefit=-50.5%; zero benefit=−100%; break-even annual benefit $75.8k. No double counting; actual capacity/adoption/costs unverified.
