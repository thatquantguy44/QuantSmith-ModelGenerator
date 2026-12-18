# Agent contract — Tiered Securities-Loan Fee Schedule Marginal Economics
**QMG-20261218-10 | A — Securities finance | US/EU lending | draft design, not implemented**

Agent id: loan-volume-tier-marginal-research. Mandate: Optimize eligible volume subject to marginal versus all-volume rate schedules.

Inputs: authorized source IDs, as-of clock, US/EU lending universe, cost/eligibility limits, holdout and schema (schedule,scope,volume units,tiers,rule type,effective version,balances; freeze before allocation; final realized volumes only outcome). Read SPEC, SOURCES, EVALS before proposing experiments.

Outputs: versioned claim/source ledger, synthetic fixture specification, baseline (flat mean fee), candidate (piecewise fee ledger and allocation), metric report (marginal contribution and exact reconciliation; boundary, all-volume drop, overlap), blockers and human review recommendation. Deterministic calculations outside LLM. Verify source spans, never invent missing facts or fabricate ROI. If hypothetical structures; scope and legal approval critical, flag uncertainty or BLOCKED. No trading, customer data publication, permission grants, legal certification or deployment.
