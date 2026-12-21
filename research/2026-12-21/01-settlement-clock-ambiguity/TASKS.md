# 01 — SFT Settlement Clock Ambiguity and False-Fail Classification

**A — Securities finance | US securities finance / cross-border message feeds | Priority 97/100 | Proposal only**

## Traceable planned work (not started)
- T01 / REQ-01: archive public metadata and inventory message_id, service, message_type, source_zone, offset, fold, local_time, business_date, received_at, finality_at, cutoff_version; obtain rights for Custodian message schemas and calendar history. Done when every field has unit/clock and access status; BLOCKED on rights.
- T02 / AC-01: construct as-of joins with At each receipt compare only known cutoff notices and confirmed finality messages; later extensions become new versions. Done when future/version mutation fixture is rejected.
- T03 / REQ-02: implement Naive local date plus fixed cutoff; independent reference check and same universe. T04: implement Typed temporal validator with interval classification; verify formula against hand-worked synthetic cases.
- T05 / AC-03: adversarial cases DST fold/gap, offset disagreement, Sunday funds business date, late cutoff notice; assert invalid actions fail closed, no silent imputation.
- T06 / AC-02: evaluate False alert precision/recall, ambiguity abstention, p99 latency; Detect 100% of seeded ambiguous or invalid clocks and reduce adjudicated false-fail alerts by 25%, with zero missed known genuine fails. BLOCKED until authorized labels and holdout.
- T07 / AC-04: lock dependencies, manifest, cost audit and independent review. No deployment until approval.
