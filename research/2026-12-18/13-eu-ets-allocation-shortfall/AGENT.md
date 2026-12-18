# Agent contract — EU ETS Free Allocation Shortfall and Industrial Margin
**QMG-20261218-13 | B — Domestic/global quantitative research | EU industrial equities/credit | draft design, not implemented**

Agent id: eu-ets-allocation-shortfall-research. Mandate: Measure carbon cost exposure after free allocations and uncertain allowance inventories.

Inputs: authorized source IDs, as-of clock, EU industrial equities/credit universe, cost/eligibility limits, holdout and schema (installation,operator,parent vintage,verified emissions,allocation,publication date,price; freeze ownership and released amounts). Read SPEC, SOURCES, EVALS before proposing experiments.

Outputs: versioned claim/source ledger, synthetic fixture specification, baseline (gross emissions × carbon price), candidate (exposure intervals and panel), metric report (margin MAE, mapping precision, coverage; operator sale and delay), blockers and human review recommendation. Deterministic calculations outside LLM. Verify source spans, never invent missing facts or fabricate ROI. If registry not hedge or allowance bank data; no forced zero inventories, flag uncertainty or BLOCKED. No trading, customer data publication, permission grants, legal certification or deployment.
