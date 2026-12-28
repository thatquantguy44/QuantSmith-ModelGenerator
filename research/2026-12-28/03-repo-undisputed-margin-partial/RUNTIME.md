# Repo margin dispute undisputed-portion payment policy

Q27-03 | A — Securities Finance | US and European bilateral repo

Future modules (not implemented): `qmg_core.sources`, `qmg_core.pit`, `repo_undisputed_margin_partial.adapter`, `repo_undisputed_margin_partial.baseline`, `repo_undisputed_margin_partial.candidate`, `repo_undisputed_margin_partial.evals`. Config fields: decision_at UTC, horizon, manifest URI, approved risk limits, seed 27103, cost scenario, holdout IDs. Domain computation: min sum_t (k_t y_t + p_t U_t + c_t z_t); U_t=max(0,M_t-sum_{u<=t} y_u); 0<=sum y<=authorized cumulative obligation; y cash transfers, M independently confirmed amount due, U uncovered due, z transfer count, k funding cost, p exposure penalty. Disputed incremental amount only after authorized resolution; mandatory deadlines hard.

Future commands only (will not run until implemented):
```sh
python -m repo_undisputed_margin_partial.adapter --manifest synthetic.json --cutoff 2026-12-28T13:00:00Z
python -m repo_undisputed_margin_partial.evals --config research-config.json --seed 27103
```
Output JSON schema: decision_id, as_of, status, score_or_allocation, uncertainty, cost, hard_violations, evidence_ids, manifest_hash. On A revised call arrives after a partial payment; only residual authorized payment is permitted. return explicit diagnostic. No credentials, network writes or execution adapters in public prototype. Status BLOCKED.
