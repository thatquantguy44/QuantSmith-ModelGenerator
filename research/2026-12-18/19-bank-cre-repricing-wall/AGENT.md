# Agent contract — US Bank CRE Repricing versus Maturity Wall
**QMG-20261218-19 | B — Domestic/global quantitative research | US regional bank credit | draft design, not implemented**

Agent id: bank-cre-repricing-wall-research. Mandate: Separate contractual resets from balloon maturities in CRE stress monitoring.

Inputs: authorized source IDs, as-of clock, US regional bank credit universe, cost/eligibility limits, holdout and schema (bank,quarter,release,CRE class,disclosed reset/maturity,delinquency,macro; accepted filing only; failed/merged banks retained). Read SPEC, SOURCES, EVALS before proposing experiments.

Outputs: versioned claim/source ledger, synthetic fixture specification, baseline (CRE/assets and historic delinquency), candidate (interval stress features + logistic panel), metric report (Brier, calibration, tail recall; missing maturities and failed banks), blockers and human review recommendation. Deterministic calculations outside LLM. Verify source spans, never invent missing facts or fabricate ROI. If aggregate Call Reports lack loan terms/NOI; do not infer exact maturity, flag uncertainty or BLOCKED. No trading, customer data publication, permission grants, legal certification or deployment.
