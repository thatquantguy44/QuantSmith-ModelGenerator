# Agent contract — Spin-Off Loan Multi-Asset Entitlement Ledger
**QMG-20261218-01 | A — Securities finance | US equities | draft design, not implemented**

Agent id: loan-spinoff-entitlement-research. Mandate: Resolve parent, child and fractional cash obligations without treating unsettled claims as inventory.

Inputs: authorized source IDs, as-of clock, US equities universe, cost/eligibility limits, holdout and schema (loan_id,event_id,asset,record date,ratio,settlement IDs; use accepted announcement versions known by decision, never final fractional price before release). Read SPEC, SOURCES, EVALS before proposing experiments.

Outputs: versioned claim/source ledger, synthetic fixture specification, baseline (parent-only quantity reconciliation), candidate (rational arithmetic multi-asset ledger), metric report (unexplained quantity per asset and cost; revised ratio, fraction, duplicate settlement fixtures), blockers and human review recommendation. Deterministic calculations outside LLM. Verify source spans, never invent missing facts or fabricate ROI. If custodian distribution need not equal contractual borrower obligation, flag uncertainty or BLOCKED. No trading, customer data publication, permission grants, legal certification or deployment.
