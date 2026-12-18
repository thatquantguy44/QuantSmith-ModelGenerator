# Agent contract — Municipal Tax-Equivalent Crossover Curve
**QMG-20261218-16 | B — Domestic/global quantitative research | US munis/Treasuries | draft design, not implemented**

Agent id: muni-tax-crossover-research. Mandate: Estimate mandate-specific tax-adjusted relative value with credit/call/liquidity controls.

Inputs: authorized source IDs, as-of clock, US munis/Treasuries universe, cost/eligibility limits, holdout and schema (CUSIP,trade time,yield convention,call schedule,tax status,curve,bid/ask; known terms and quotes only; no future corrections). Read SPEC, SOURCES, EVALS before proposing experiments.

Outputs: versioned claim/source ledger, synthetic fixture specification, baseline (nominal muni/Treasury ratio), candidate (matched key-rate/call-adjusted curve), metric report (net yield error, tracking risk, turnover; AMT/taxable munis and call fixtures), blockers and human review recommendation. Deterministic calculations outside LLM. Verify source spans, never invent missing facts or fabricate ROI. If tax rates heterogeneous; public trades not executable quotes, flag uncertainty or BLOCKED. No trading, customer data publication, permission grants, legal certification or deployment.
