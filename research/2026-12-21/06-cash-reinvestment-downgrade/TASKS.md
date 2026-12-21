# 06 — Cash-Collateral Reinvestment Downgrade Liquidation Policy

**A — Securities finance | US agency securities lending | Priority 92/100 | Proposal only**

## Traceable planned work (not started)
- T01 / REQ-01: archive public metadata and inventory holding_id, rating event, policy version, position, executable quotes, liquidity needs, approved deadline; obtain rights for Rating history, market depth, instrument terms. Done when every field has unit/clock and access status; BLOCKED on rights.
- T02 / AC-01: construct as-of joins with Rating action and rule version must be known at decision; executable bid/offer at sale, not future realized price. Done when future/version mutation fixture is rejected.
- T03 / REQ-02: implement Immediate sale on confirmed downgrade; independent reference check and same universe. T04: implement Deadline-constrained liquidation schedule; verify formula against hand-worked synthetic cases.
- T05 / AC-03: adversarial cases Mandatory immediate sale, gap risk, no bids, unavailable exemption; assert invalid actions fail closed, no silent imputation.
- T06 / AC-02: evaluate Net liquidation cost, mandate violations, stressed cash shortfall; Within approved policy windows reduce stressed liquidation cost by 10% without any mandate or liquidity violation relative to immediate sale. BLOCKED until authorized labels and holdout.
- T07 / AC-04: lock dependencies, manifest, cost audit and independent review. No deployment until approval.
