# Agent contract — Securities Loan Indemnity Deductible Attachment
**QMG-20261218-07 | A — Securities finance | US agency lending | draft design, not implemented**

Agent id: loan-indemnity-layer-pricing-research. Mandate: Estimate contract-specific contingent indemnity layers.

Inputs: authorized source IDs, as-of clock, US agency lending universe, cost/eligibility limits, holdout and schema (coverage ID, exclusions, limits, loss definition, collateral closeout; known approved scope before quote; realized loss labels later). Read SPEC, SOURCES, EVALS before proposing experiments.

Outputs: versioned claim/source ledger, synthetic fixture specification, baseline (proportional notional cost), candidate (payout waterfall Monte Carlo), metric report (payout exactness, stress MAE; exclusions and exhausted aggregate limit), blockers and human review recommendation. Deterministic calculations outside LLM. Verify source spans, never invent missing facts or fabricate ROI. If deductibles are hypothetical contract terms, not universal market features, flag uncertainty or BLOCKED. No trading, customer data publication, permission grants, legal certification or deployment.
