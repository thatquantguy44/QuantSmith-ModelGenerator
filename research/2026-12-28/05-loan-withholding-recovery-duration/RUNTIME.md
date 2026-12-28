# Securities-loan withholding recovery cash duration

Q27-05 | A — Securities Finance | US-source distributions / cross-border owners

Future modules (not implemented): `qmg_core.sources`, `qmg_core.pit`, `loan_withholding_recovery_duration.adapter`, `loan_withholding_recovery_duration.baseline`, `loan_withholding_recovery_duration.candidate`, `loan_withholding_recovery_duration.evals`. Config fields: decision_at UTC, horizon, manifest URI, approved risk limits, seed 27105, cost scenario, holdout IDs. Domain computation: PV_loss=W-sum_k p_k R_k/(1+r)^(t_k/365); W withheld cash, R_k eligible refund in scenario k, t_k days to receipt, r discount rate; sum p_k<=1, R_k<=W, no claim without verified eligibility. Compare authorized review priority by recoverable PV per analyst hour.

Future commands only (will not run until implemented):
```sh
python -m loan_withholding_recovery_duration.adapter --manifest synthetic.json --cutoff 2026-12-28T13:00:00Z
python -m loan_withholding_recovery_duration.evals --config research-config.json --seed 27105
```
Output JSON schema: decision_id, as_of, status, score_or_allocation, uncertainty, cost, hard_violations, evidence_ids, manifest_hash. On Unverified treaty documentation must return abstention, even if historical recovery is high. return explicit diagnostic. No credentials, network writes or execution adapters in public prototype. Status BLOCKED.
