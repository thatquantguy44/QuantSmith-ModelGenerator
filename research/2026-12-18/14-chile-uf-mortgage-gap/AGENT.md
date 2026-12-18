# Agent contract — Chile UF Mortgage Indexation Asset-Liability Gap
**QMG-20261218-14 | B — Domestic/global quantitative research | Chile bank credit and CLP rates | draft design, not implemented**

Agent id: chile-uf-mortgage-gap-research. Mandate: Separate indexed mortgage exposures and UF funding mismatch from nominal rates.

Inputs: authorized source IDs, as-of clock, Chile bank credit and CLP rates universe, cost/eligibility limits, holdout and schema (bank,quarter,UF asset/liability,announced daily path,NII,curve; use monthly schedule only after publication and filing as-of). Read SPEC, SOURCES, EVALS before proposing experiments.

Outputs: versioned claim/source ledger, synthetic fixture specification, baseline (nominal rates and loan growth), candidate (indexation-aware distributed lag), metric report (NII MAE and stress calibration; unpublished UF schedule test), blockers and human review recommendation. Deterministic calculations outside LLM. Verify source spans, never invent missing facts or fabricate ROI. If hedges, repricing and accounting detail may be missing, flag uncertainty or BLOCKED. No trading, customer data publication, permission grants, legal certification or deployment.
