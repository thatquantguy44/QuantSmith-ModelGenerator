# TASKS — Indonesia Nickel Intermediate-to-Class-1 Conversion Bottleneck
B — Domestic/global quant | Indonesia/global metals | ID 12
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

| Task | Work | Trace and done criteria | Status |
|---|---|---|---|
| T01 | Verify rights and fields: annual USGS production vintage, project start/ramp announcements, grade inventory, spreads; after actual release only. | REQ-01; approved schema and clock | BLOCKED: access not verified |
| T02 | Build synthetic case: zero conversion capacity despite abundant ore | NFR-01/AC-01; expected output and time tests | Not started |
| T03 | Implement total mined nickel growth | REQ-02/AC-02; independent economics | Not started |
| T04 | Build physical flow balance with constrained conversion; ablate network flow with uncertain ramp and substitution elasticity | REQ-03; versioned reproducibility | BLOCKED: baseline and data |
| T05 | Holdout: ≥10% lower holdout spread or margin MAE; mass-balance error≤1% | REQ-04/AC-03; metric and uncertainty | BLOCKED: no empirical dataset |
| T06 | Validate grade definitions and capacity ramp actuals unavailable; no immediate supply assumption and rights | NFR-02/AC-04; independent signoff | BLOCKED: no implementation |
Test names proposed: test_indonesia_nickel_conversion_asof, test_indonesia_nickel_conversion_negative, test_indonesia_nickel_conversion_baseline, test_indonesia_nickel_conversion_gate. No tests run.
