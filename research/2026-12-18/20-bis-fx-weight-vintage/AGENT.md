# Agent contract — BIS Effective FX Weight Vintage Import-Cost Exposure
**QMG-20261218-20 | B — Domestic/global quantitative research | Multi-country including EM | draft design, not implemented**

Agent id: bis-fx-weight-vintage-research. Mandate: Estimate import-cost FX exposure using predetermined import weights.

Inputs: authorized source IDs, as-of clock, Multi-country including EM universe, cost/eligibility limits, holdout and schema (country,partner,weight vintage/release,FX,producer price release; prohibit weights based on future trade years; country holdout). Read SPEC, SOURCES, EVALS before proposing experiments.

Outputs: versioned claim/source ledger, synthetic fixture specification, baseline (published NEER + AR), candidate (frozen-weight panel distributed lag), metric report (RMSE, sign stability, country holdout; future weight and inverted FX tests), blockers and human review recommendation. Deterministic calculations outside LLM. Verify source spans, never invent missing facts or fabricate ROI. If BIS weights reflect competition not importer-specific exposure; archived weights may be missing, flag uncertainty or BLOCKED. No trading, customer data publication, permission grants, legal certification or deployment.
