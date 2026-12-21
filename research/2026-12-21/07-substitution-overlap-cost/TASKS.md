# 07 — Repo Substitution In-Flight Collateral Overlap Cost

**A — Securities finance | US DVP and bilateral repo | Priority 91/100 | Proposal only**

## Traceable planned work (not started)
- T01 / REQ-01: archive public metadata and inventory substitution_id, original_lot, replacement_lot, reserve/settle/release times, coverage, transfer fee, cutoffs; obtain rights for Service rules, market carry quotes. Done when every field has unit/clock and access status; BLOCKED on rights.
- T02 / AC-01: construct as-of joins with Only confirmed release/settlement states and available cutoff rules; no assumed instant swap. Done when future/version mutation fixture is rejected.
- T03 / REQ-02: implement First-available replacement and immediate reservation; independent reference check and same universe. T04: implement Event replay plus feasible start-time optimization; verify formula against hand-worked synthetic cases.
- T05 / AC-03: adversarial cases Late original release, replacement fail, duplicate events, missing finality; assert invalid actions fail closed, no silent imputation.
- T06 / AC-02: evaluate Overlap USD-hours, carry cost, completion rate, coverage; Reduce overlap-value-hours by 15% at equal completed substitutions and zero incremental coverage deficits. BLOCKED until authorized labels and holdout.
- T07 / AC-04: lock dependencies, manifest, cost audit and independent review. No deployment until approval.
