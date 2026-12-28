# Agent-versus-principal stock-loan capacity route

Q27-04 | A — Securities Finance | US securities lending

Future modules (not implemented): `qmg_core.sources`, `qmg_core.pit`, `agency_principal_capacity_route.adapter`, `agency_principal_capacity_route.baseline`, `agency_principal_capacity_route.candidate`, `agency_principal_capacity_route.evals`. Config fields: decision_at UTC, horizon, manifest URI, approved risk limits, seed 27104, cost scenario, holdout IDs. Domain computation: max sum_j x_j(f_j-c_j-k_j)-lambda*ES(L(x)); sum x_j<=Q; x_j<=eligible_j*cap_j; approved principal-level credit and inventory constraints. x shares, f/c annualized net cash per share, k capital/indemnity cost per share, Q demand, L scenario loss. Use consistent horizon and role-specific exposure.

Future commands only (will not run until implemented):
```sh
python -m agency_principal_capacity_route.adapter --manifest synthetic.json --cutoff 2026-12-28T13:00:00Z
python -m agency_principal_capacity_route.evals --config research-config.json --seed 27104
```
Output JSON schema: decision_id, as_of, status, score_or_allocation, uncertainty, cost, hard_violations, evidence_ids, manifest_hash. On Agent intermediary and two disclosed principals have different approved capacity; cannot pool absent authorization. return explicit diagnostic. No credentials, network writes or execution adapters in public prototype. Status BLOCKED.
