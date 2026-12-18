# Agent contract — Pre-Match Settlement Exception Intervention Value
**QMG-20261218-08 | A — Securities finance | US/EU settlements | draft design, not implemented**

Agent id: sft-prematch-intervention-value-research. Mandate: Prioritize unmatched instruction reviews by incremental preventable loss.

Inputs: authorized source IDs, as-of clock, US/EU settlements universe, cost/eligibility limits, holdout and schema (instruction,status,reason,arrival,cutoff,action,duration,outcome; freeze at triage; randomize eligible review or log propensities). Read SPEC, SOURCES, EVALS before proposing experiments.

Outputs: versioned claim/source ledger, synthetic fixture specification, baseline (oldest unmatched first), candidate (randomized cost-weighted intervention study), metric report (timely resolutions/hour, net cost; randomized holdout; mandatory and fairness fixtures), blockers and human review recommendation. Deterministic calculations outside LLM. Verify source spans, never invent missing facts or fabricate ROI. If selection bias; CTM source does not establish SFT coverage, flag uncertainty or BLOCKED. No trading, customer data publication, permission grants, legal certification or deployment.
