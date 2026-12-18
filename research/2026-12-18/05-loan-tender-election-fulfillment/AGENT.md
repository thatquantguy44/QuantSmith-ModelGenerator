# Agent contract — Voluntary Tender Election Fulfillment on Open Loans
**QMG-20261218-05 | A — Securities finance | US/EU equity lending | draft design, not implemented**

Agent id: loan-tender-election-fulfillment-research. Mandate: Fulfill owner-authorized elections before cutoff without overriding rights.

Inputs: authorized source IDs, as-of clock, US/EU equity lending universe, cost/eligibility limits, holdout and schema (election,loan,owner authorization,option,cutoff,return ack,settlement; proration only when released; decisions before approved deadline). Read SPEC, SOURCES, EVALS before proposing experiments.

Outputs: versioned claim/source ledger, synthetic fixture specification, baseline (first-come recall), candidate (deadline min-cost flow), metric report (weighted unmet, expense, deadlines; revoked election and revised cutoff), blockers and human review recommendation. Deterministic calculations outside LLM. Verify source spans, never invent missing facts or fabricate ROI. If tender eligibility and acceptance distinct; no overrides, flag uncertainty or BLOCKED. No trading, customer data publication, permission grants, legal certification or deployment.
