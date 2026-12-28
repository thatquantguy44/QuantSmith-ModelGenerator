# South Africa municipal arrears-to-sovereign contingent risk

Q27-17 | B — Domestic & Global Markets | South Africa utility credit and sovereign rates

Future modules (not implemented): `qmg_core.sources`, `qmg_core.pit`, `eskom_municipal_arrears_credit.adapter`, `eskom_municipal_arrears_credit.baseline`, `eskom_municipal_arrears_credit.candidate`, `eskom_municipal_arrears_credit.evals`. Config fields: decision_at UTC, horizon, manifest URI, approved risk limits, seed 27117, cost scenario, holdout IDs. Domain computation: A_t=A_(t-1)+Bill_t-Cash_t-Writeoff_t+u_t; L_s=max(0,OperatingNeed_s-Cash_s-verified funding_s); contingent sovereign draw G_s<=min(L_s,eligible guarantees_s) only with trigger. A arrears, all cash flows in ZAR.

Future commands only (will not run until implemented):
```sh
python -m eskom_municipal_arrears_credit.adapter --manifest synthetic.json --cutoff 2026-12-28T13:00:00Z
python -m eskom_municipal_arrears_credit.evals --config research-config.json --seed 27117
```
Output JSON schema: decision_id, as_of, status, score_or_allocation, uncertainty, cost, hard_violations, evidence_ids, manifest_hash. On Debt relief writeoff changes arrears but produces no immediate cash receipt. return explicit diagnostic. No credentials, network writes or execution adapters in public prototype. Status BLOCKED.
