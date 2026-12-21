# 05 — Securities-Lending Benchmark Self-Inclusion Bias

**A — Securities finance | US/EU equity lending | Priority 93/100 | Proposal only**

## Traceable planned work (not started)
- T01 / REQ-01: archive public metadata and inventory security_id, date, fee, weight, approved peer cohort, coverage, own contribution, fee convention; obtain rights for Licensed anonymized benchmark and composition metadata. Done when every field has unit/clock and access status; BLOCKED on rights.
- T02 / AC-01: construct as-of joins with Peer snapshots as originally disseminated, not revised constituents; exclude evaluated participant only when permitted. Done when future/version mutation fixture is rejected.
- T03 / REQ-02: implement Published aggregate benchmark; independent reference check and same universe. T04: implement Leave-one-out matched peer estimator; verify formula against hand-worked synthetic cases.
- T05 / AC-03: adversarial cases Single contributor, unknown weights, cash rebate sign mismatch; assert invalid actions fail closed, no silent imputation.
- T06 / AC-02: evaluate Bias, MAE, coverage, uncertainty width; Leave-one-participant-out benchmark cuts known self-inclusion bias by 50% on independently adjudicated aggregates and improves holdout fee attribution MAE by 10%. BLOCKED until authorized labels and holdout.
- T07 / AC-04: lock dependencies, manifest, cost audit and independent review. No deployment until approval.
