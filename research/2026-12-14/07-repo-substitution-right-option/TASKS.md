# TASKS — Repo Collateral Substitution Right Option Premium
A — Securities finance | US and European repo | ID 07
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

| Task | Work | Trace and done criteria | Status |
|---|---|---|---|
| T01 | Verify rights and fields: agreement right and notice period, eligible collateral state, forward carry, substitution fee and observed quotes; freeze initial information before trade. | REQ-01; approved schema and clock | BLOCKED: access not verified |
| T02 | Build synthetic case: no eligible replacement and prohibited substitution | NFR-01/AC-01; expected output and time tests | Not started |
| T03 | Implement same rate for optional and nonoptional deals | REQ-02/AC-02; independent economics | Not started |
| T04 | Build scenario option value with constrained exercise; ablate least-squares Monte Carlo and robust eligibility scenarios | REQ-03; versioned reproducibility | BLOCKED: baseline and data |
| T05 | Holdout: ≥10% lower cost forecast MAE; option value≥0 under free exercise | REQ-04/AC-03; metric and uncertainty | BLOCKED: no empirical dataset |
| T06 | Validate counterfactual quotes sparse; rights may be conditional or costly and rights | NFR-02/AC-04; independent signoff | BLOCKED: no implementation |
Test names proposed: test_repo_substitution_right_option_asof, test_repo_substitution_right_option_negative, test_repo_substitution_right_option_baseline, test_repo_substitution_right_option_gate. No tests run.
