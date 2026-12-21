# 02 — Collateral Concentration Denominator-Cliff Stress

**A — Securities finance | US/EU collateralized financing | Priority 96/100 | Proposal only**

## Traceable planned work (not started)
- T01 / REQ-01: archive public metadata and inventory lot_id, issuer_id, valuation_basis, price, haircut, concentration_cap, scenario_id, withdrawal_status; obtain rights for Approved price and issuer master. Done when every field has unit/clock and access status; BLOCKED on rights.
- T02 / AC-01: construct as-of joins with Recompute after confirmed valuations or approved withdrawals; scenario shocks frozen before validation. Done when future/version mutation fixture is rejected.
- T03 / REQ-02: implement Static percentage cap check; independent reference check and same universe. T04: implement Scenario ratio stress and buffer optimizer; verify formula against hand-worked synthetic cases.
- T05 / AC-03: adversarial cases Unrelated asset shock, zero denominator, haircut basis mismatch; assert invalid actions fail closed, no silent imputation.
- T06 / AC-02: evaluate Stress breaches, buffer cost, coverage violations; Reduce stressed concentration breaches by 15% at equal initial coverage and no higher carrying cost than a 2% tolerance. BLOCKED until authorized labels and holdout.
- T07 / AC-04: lock dependencies, manifest, cost audit and independent review. No deployment until approval.
