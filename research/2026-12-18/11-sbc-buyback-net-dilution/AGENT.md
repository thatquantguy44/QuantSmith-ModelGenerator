# Agent contract — Stock Compensation Net Dilution versus Buyback Offset
**QMG-20261218-11 | B — Domestic/global quantitative research | US equities | draft design, not implemented**

Agent id: sbc-buyback-net-dilution-research. Mandate: Distinguish genuine net share shrinkage from employee issuance.

Inputs: authorized source IDs, as-of clock, US equities universe, cost/eligibility limits, holdout and schema (issuer,accession,period,end shares,repurchased shares,award settlement,split factor; accepted filing before next-session decision, preserve restatements). Read SPEC, SOURCES, EVALS before proposing experiments.

Outputs: versioned claim/source ledger, synthetic fixture specification, baseline (buyback yield and lagged share growth), candidate (accession-aware share bridge + panel regression), metric report (MAE, residual, evidence precision 98%; split and treasury retirement), blockers and human review recommendation. Deterministic calculations outside LLM. Verify source spans, never invent missing facts or fabricate ROI. If SBC expense not shares; weighted-average versus endpoint distinction, flag uncertainty or BLOCKED. No trading, customer data publication, permission grants, legal certification or deployment.
