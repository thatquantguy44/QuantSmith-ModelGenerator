# Implementation plan — Pre-Match Settlement Exception Intervention Value
**QMG-20261218-08 | A — Securities finance | US/EU settlements | draft design, not implemented**

**Pipeline:** source adapters → temporal schema → sft-prematch-intervention-value features → oldest unmatched first → randomized cost-weighted intervention study → matched replay → evidence review.

instruction,status,reason,arrival,cutoff,action,duration,outcome; freeze at triage; randomize eligible review or log propensities. Store observed_at, published_at, available_at, decision_at, source_id, immutable vintage, license class. Reject unknown or future availability; do not backfill corrections into earlier decisions.

Define schema from the specific data fields above; retain missingness and reason codes. Fit/train only on past windows; select hyperparameters on validation, then freeze holdout. For deterministic engines use synthetic boundary fixtures first. Compare advanced doubly robust uplift + assignment only after initial model, with complexity ablation. Do not assume data exists because a public portal is available.

Modules: contracts.py validates fields; baseline.py implements comparator; model.py implements candidate; policy.py enforces eligibility and costs; evaluate.py produces timely resolutions/hour, net cost; randomized holdout; mandatory and fairness fixtures. Reject selection bias; CTM source does not establish SFT coverage. Track REQ-001..004 via TASKS. Rollback to baseline; no automatic deployment.
