# Agent contract — SOMA Small-Value Exercise Demand Decontamination
**QMG-20261218-04 | A — Securities finance | US Treasury lending | draft design, not implemented**

Agent id: soma-exercise-decontamination-research. Mandate: Separate test exercises from ordinary auction scarcity features.

Inputs: authorized source IDs, as-of clock, US Treasury lending universe, cost/eligibility limits, holdout and schema (operation_id,CUSIP,submission,acceptance,availability,type,announcement and result time; version amended dates; abstain on unknown type). Read SPEC, SOURCES, EVALS before proposing experiments.

Outputs: versioned claim/source ledger, synthetic fixture specification, baseline (pool operations by date), candidate (tagged quantile forecast), metric report (alert false-positive, pinball loss, tag precision 98%; same-day dual auctions and reschedule), blockers and human review recommendation. Deterministic calculations outside LLM. Verify source spans, never invent missing facts or fabricate ROI. If voluntary participants not whole market; public availability may be incomplete, flag uncertainty or BLOCKED. No trading, customer data publication, permission grants, legal certification or deployment.
