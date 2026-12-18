# Agent contract — Japanese Cross-Shareholding Unwind and Free-Float Supply
**QMG-20261218-15 | B — Domestic/global quantitative research | Japan equities | draft design, not implemented**

Agent id: japan-crossholding-unwind-research. Mandate: Separate announced strategic stake reductions from realized float changes.

Inputs: authorized source IDs, as-of clock, Japan equities universe, cost/eligibility limits, holdout and schema (issuer,holder,report,share count,classification,release,split; freeze ownership and listing universe at decision). Read SPEC, SOURCES, EVALS before proposing experiments.

Outputs: versioned claim/source ledger, synthetic fixture specification, baseline (lagged turnover + announcement flag), candidate (bitemporal ownership graph panel), metric report (MAE, edge precision; merger/split/placebo), blockers and human review recommendation. Deterministic calculations outside LLM. Verify source spans, never invent missing facts or fabricate ROI. If transfer/reclassification not necessarily sale, flag uncertainty or BLOCKED. No trading, customer data publication, permission grants, legal certification or deployment.
