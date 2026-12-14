# TASKS — Sponsored Repo Contingent Guaranty Cost Allocation
A — Securities finance | US centrally cleared Treasury repo | ID 10
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

| Task | Work | Trace and done criteria | Status |
|---|---|---|---|
| T01 | Verify rights and fields: sponsor agreement, member rules, positions, stress loss and approved resource costs; decision before pricing from then-current terms. | REQ-01; approved schema and clock | BLOCKED: access not verified |
| T02 | Build synthetic case: two offsetting trades and guarantee termination | NFR-01/AC-01; expected output and time tests | Not started |
| T03 | Implement flat basis-point surcharge | REQ-02/AC-02; independent economics | Not started |
| T04 | Build marginal scenario expected loss; ablate cooperative-game allocation of nonlinear contingent liquidity cost | REQ-03; versioned reproducibility | BLOCKED: baseline and data |
| T05 | Holdout: ≥10% lower heldout stress cost MAE; reconciled portfolio charge within 1% | REQ-04/AC-03; metric and uncertainty | BLOCKED: no empirical dataset |
| T06 | Validate rare stress and rule interpretation; no assumed guarantee scope and rights | NFR-02/AC-04; independent signoff | BLOCKED: no implementation |
Test names proposed: test_sponsor_guaranty_cost_asof, test_sponsor_guaranty_cost_negative, test_sponsor_guaranty_cost_baseline, test_sponsor_guaranty_cost_gate. No tests run.
