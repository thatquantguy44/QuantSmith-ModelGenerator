# Money-fund repo maturity-headroom pricing

Q27-01 | A — Securities Finance | US government money funds / Treasury repo

Future modules (not implemented): `qmg_core.sources`, `qmg_core.pit`, `mmf_repo_maturity_headroom.adapter`, `mmf_repo_maturity_headroom.baseline`, `mmf_repo_maturity_headroom.candidate`, `mmf_repo_maturity_headroom.evals`. Config fields: decision_at UTC, horizon, manifest URI, approved risk limits, seed 27101, cost scenario, holdout IDs. Domain computation: max sum_j x_j r_j d_j/365 - costs; sum x_j = cash; sum x_j m_j + existing WAM numerator <= WAM_limit*A; impose analogous WAL and daily/weekly liquidity inequalities. x_j cash, r_j annual yield, d_j actual accrual days, m_j rule-specific maturity days, A total assets. Existing holdings and liquidity classifications are fixed at decision; no legal limit inferred.

Future commands only (will not run until implemented):
```sh
python -m mmf_repo_maturity_headroom.adapter --manifest synthetic.json --cutoff 2026-12-28T13:00:00Z
python -m mmf_repo_maturity_headroom.evals --config research-config.json --seed 27101
```
Output JSON schema: decision_id, as_of, status, score_or_allocation, uncertainty, cost, hard_violations, evidence_ids, manifest_hash. On A demand repo notice period differs from economic expected holding period; invalid classification must block allocation. return explicit diagnostic. No credentials, network writes or execution adapters in public prototype. Status BLOCKED.
