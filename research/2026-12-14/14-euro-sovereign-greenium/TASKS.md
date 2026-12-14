# TASKS — Euro Sovereign Greenium Liquidity-Matched Twin Curve
B — Domestic/global quant | Germany/France euro rates | ID 14
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

| Task | Work | Trace and done criteria | Status |
|---|---|---|---|
| T01 | Verify rights and fields: bond issuance terms, point-in-time quotes and sizes, liquidity, matched universe; decision after synchronized executable quotes. | REQ-01; approved schema and clock | BLOCKED: access not verified |
| T02 | Build synthetic case: missing twin, stale bid or mismatch duration | NFR-01/AC-01; expected output and time tests | Not started |
| T03 | Implement nearest-maturity conventional bond yield difference | REQ-02/AC-02; independent economics | Not started |
| T04 | Build duration/key-rate constrained matching regression; ablate state-space liquidity and clientele decomposition | REQ-03; versioned reproducibility | BLOCKED: baseline and data |
| T05 | Holdout: ≥10% lower holdout RMSE and positive after-cost paper value before execution | REQ-04/AC-03; metric and uncertainty | BLOCKED: no empirical dataset |
| T06 | Validate selection and liquidity confounding; greenium not causal without identification and rights | NFR-02/AC-04; independent signoff | BLOCKED: no implementation |
Test names proposed: test_euro_sovereign_greenium_asof, test_euro_sovereign_greenium_negative, test_euro_sovereign_greenium_baseline, test_euro_sovereign_greenium_gate. No tests run.
