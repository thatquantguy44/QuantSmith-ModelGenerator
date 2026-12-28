# Loaned-share rights subscription funding optimizer

Q27-02 | A — Securities Finance | US equities / transferable and nontransferable rights

Future modules (not implemented): `qmg_core.sources`, `qmg_core.pit`, `loan_rights_subscription_funding.adapter`, `loan_rights_subscription_funding.baseline`, `loan_rights_subscription_funding.candidate`, `loan_rights_subscription_funding.evals`. Config fields: decision_at UTC, horizon, manifest URI, approved risk limits, seed 27102, cost scenario, holdout IDs. Domain computation: max sum_s p_s [x(P_s-K)+z R_s]-costs; b*x+z<=Q; K*x<=C; x,z integer nonnegative, x shares subscribed, b rights/share, z rights sold, Q confirmed rights, K subscription price, C approved funding, R_s right sale value, P_s resulting share value. Only owner-authorized actions; uncertain oversubscription not available.

Future commands only (will not run until implemented):
```sh
python -m loan_rights_subscription_funding.adapter --manifest synthetic.json --cutoff 2026-12-28T13:00:00Z
python -m loan_rights_subscription_funding.evals --config research-config.json --seed 27102
```
Output JSON schema: decision_id, as_of, status, score_or_allocation, uncertainty, cost, hard_violations, evidence_ids, manifest_hash. On Nontransferable rights and oversubscription rejected when not explicitly approved. return explicit diagnostic. No credentials, network writes or execution adapters in public prototype. Status BLOCKED.
