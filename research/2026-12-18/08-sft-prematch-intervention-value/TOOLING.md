# Tooling — Pre-Match Settlement Exception Intervention Value
**QMG-20261218-08 | A — Securities finance | US/EU settlements | draft design, not implemented**

Proposed libraries: scikit-learn, statsmodels, OR-Tools, Polars. Select compatible versions after synthetic spike, lock hashes and run license/security checks; no versions installed or verified here.

Proposed package qmg.research.sft_prematch_intervention_value: contracts.py (instruction,status,reason,arrival,cutoff,action,duration,outcome; freeze at triage; randomize eligible review or log propensities), baseline.py (oldest unmatched first), model.py (randomized cost-weighted intervention study), policy.py (hard limits), evaluate.py (timely resolutions/hour, net cost; randomized holdout; mandatory and fairness fixtures), cli.py. Shared qmg_core.pit.asof_join, qmg_core.sources.check_rights, qmg_core.economics.net_value, qmg_core.evals.paired_holdout, qmg_core.evidence.manifest. Separate public and permissioned adapters; no tokens or raw data logged. Test selection bias; CTM source does not establish SFT coverage. No implemented interfaces claimed.
