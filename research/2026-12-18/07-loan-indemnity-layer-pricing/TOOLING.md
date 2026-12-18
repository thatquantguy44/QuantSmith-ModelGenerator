# Tooling — Securities Loan Indemnity Deductible Attachment
**QMG-20261218-07 | A — Securities finance | US agency lending | draft design, not implemented**

Proposed libraries: numpy, scipy, Decimal, Hypothesis. Select compatible versions after synthetic spike, lock hashes and run license/security checks; no versions installed or verified here.

Proposed package qmg.research.loan_indemnity_layer_pricing: contracts.py (coverage ID, exclusions, limits, loss definition, collateral closeout; known approved scope before quote; realized loss labels later), baseline.py (proportional notional cost), model.py (payout waterfall Monte Carlo), policy.py (hard limits), evaluate.py (payout exactness, stress MAE; exclusions and exhausted aggregate limit), cli.py. Shared qmg_core.pit.asof_join, qmg_core.sources.check_rights, qmg_core.economics.net_value, qmg_core.evals.paired_holdout, qmg_core.evidence.manifest. Separate public and permissioned adapters; no tokens or raw data logged. Test deductibles are hypothetical contract terms, not universal market features. No implemented interfaces claimed.
