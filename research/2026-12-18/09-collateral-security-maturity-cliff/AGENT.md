# Agent contract — Collateral Security Maturity Coverage Cliff
**QMG-20261218-09 | A — Securities finance | US Treasury collateral | draft design, not implemented**

Agent id: collateral-security-maturity-cliff-research. Mandate: Preposition replacements for maturing pledged securities.

Inputs: authorized source IDs, as-of clock, US Treasury collateral universe, cost/eligibility limits, holdout and schema (CUSIP,maturity,coupon,lot,pledge,coverage,lead time; issue terms known before planning; no unsettled proceeds counted). Read SPEC, SOURCES, EVALS before proposing experiments.

Outputs: versioned claim/source ledger, synthetic fixture specification, baseline (replace on maturity day), candidate (time-expanded LP ladder), metric report (shortfall ES, cost; holiday maturity and pending proceeds), blockers and human review recommendation. Deterministic calculations outside LLM. Verify source spans, never invent missing facts or fabricate ROI. If public Treasury stock not pledged inventory; contract rights differ, flag uncertainty or BLOCKED. No trading, customer data publication, permission grants, legal certification or deployment.
