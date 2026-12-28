# Repo partial unwind lot selection and remaining economics

Q27-08 | A — Securities Finance | US and European bilateral repo

Future modules (not implemented): `qmg_core.sources`, `qmg_core.pit`, `repo_partial_unwind_lot_selection.adapter`, `repo_partial_unwind_lot_selection.baseline`, `repo_partial_unwind_lot_selection.candidate`, `repo_partial_unwind_lot_selection.evals`. Config fields: decision_at UTC, horizon, manifest URI, approved risk limits, seed 27108, cost scenario, holdout IDs. Domain computation: min sum_j x_j (k_j + PV_j); sum x_j=Q; 0<=x_j<=q_j; x_j lot quantity closed, q_j open quantity, k_j authorized unwind fee, PV_j signed difference in remaining financing cost versus replacement on common horizon. Fixed allocation if agreement requires it; no unauthorized netting.

Future commands only (will not run until implemented):
```sh
python -m repo_partial_unwind_lot_selection.adapter --manifest synthetic.json --cutoff 2026-12-28T13:00:00Z
python -m repo_partial_unwind_lot_selection.evals --config research-config.json --seed 27108
```
Output JSON schema: decision_id, as_of, status, score_or_allocation, uncertainty, cost, hard_violations, evidence_ids, manifest_hash. On Two same-CUSIP lots have different rate/maturity; mandatory FIFO overrides apparent cheaper close. return explicit diagnostic. No credentials, network writes or execution adapters in public prototype. Status BLOCKED.
