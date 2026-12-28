# Debt-ceiling bill maturity collateral substitution premium

Q27-09 | A — Securities Finance | US Treasury bill repo / money markets

Future modules (not implemented): `qmg_core.sources`, `qmg_core.pit`, `debt_ceiling_repo_bill_eligibility.adapter`, `debt_ceiling_repo_bill_eligibility.baseline`, `debt_ceiling_repo_bill_eligibility.candidate`, `debt_ceiling_repo_bill_eligibility.evals`. Config fields: decision_at UTC, horizon, manifest URI, approved risk limits, seed 27109, cost scenario, holdout IDs. Domain computation: y_it=alpha_i+gamma_t+beta*p_it+theta X_it+e_it; p_it scenario probability maturity falls in contemporaneously published X-date window; y issue repo spread versus matched bills or acceptance indicator. p in [0,1], predefine windows, no actual X-date hindsight.

Future commands only (will not run until implemented):
```sh
python -m debt_ceiling_repo_bill_eligibility.adapter --manifest synthetic.json --cutoff 2026-12-28T13:00:00Z
python -m debt_ceiling_repo_bill_eligibility.evals --config research-config.json --seed 27109
```
Output JSON schema: decision_id, as_of, status, score_or_allocation, uncertainty, cost, hard_violations, evidence_ids, manifest_hash. On A bill maturity inside later revised window but outside then-known window must not be relabeled. return explicit diagnostic. No credentials, network writes or execution adapters in public prototype. Status BLOCKED.
