# Repo firm-quote validity and execution timing

Q27-06 | A — Securities Finance | US Treasury repo RFQ

Future modules (not implemented): `qmg_core.sources`, `qmg_core.pit`, `repo_quote_validity_hazard.adapter`, `repo_quote_validity_hazard.baseline`, `repo_quote_validity_hazard.candidate`, `repo_quote_validity_hazard.evals`. Config fields: decision_at UTC, horizon, manifest URI, approved risk limits, seed 27106, cost scenario, holdout IDs. Domain computation: min_j E[C_j*I(fill)+(C_alt+penalty)*I(no fill)]; P(fill|age,size,tenor,market) via survival; C dollars for same notional/horizon, age measured from actual quote receipt; size <= firm quote size, current validity required.

Future commands only (will not run until implemented):
```sh
python -m repo_quote_validity_hazard.adapter --manifest synthetic.json --cutoff 2026-12-28T13:00:00Z
python -m repo_quote_validity_hazard.evals --config research-config.json --seed 27106
```
Output JSON schema: decision_id, as_of, status, score_or_allocation, uncertainty, cost, hard_violations, evidence_ids, manifest_hash. On Quote canceled before decision must be excluded even if price remains in screen cache. return explicit diagnostic. No credentials, network writes or execution adapters in public prototype. Status BLOCKED.
