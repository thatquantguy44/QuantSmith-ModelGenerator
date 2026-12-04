# TASKS — Segment Geography Disclosure Change Detector for Equity Risk
All tasks BLOCKED pending implementation/data approval, except research design drafted. No test marked passed.

| ID | Work and concrete evidence | Requirement / AC | State |
|---|---|---|---|
| T01 | Confirm issuer × filing accession × segment label × fiscal period and data rights, archive source timing | REQ-01 / AC-01 | BLOCKED: no samples |
| T02 | Build temporal/schema fixtures: Recast prior year, mixed dimension, missing total, overlapping region, prompt injection in filing | NFR-01 / AC-05 | BLOCKED: no code |
| T03 | Implement Latest standardized geography tags with name matching, test cost and unit reconciliation | REQ-02 / AC-02 | BLOCKED: no code |
| T04 | Implement Evidence-span extraction and constrained revenue bridge with abstention, enforce SPEC constraints | REQ-03 / AC-03 | BLOCKED: T01–03 |
| T05 | Compare Human-labeled semantic matching with uncertainty calibration and change-point detection only with justified complexity | REQ-03 / AC-03 | BLOCKED: T04 |
| T06 | Evaluate Precision, reconciliation error, false exposure changes, coverage with held-out uncertainty | REQ-04 / AC-04 | BLOCKED: no data |
| T07 | Stress Segment labels ambiguous, overlapping geography and customer location, reporting currency, issuer selection; document falsification and capacity | REQ-04 / AC-04 | BLOCKED: T06 |
| T08 | Review license, redaction, reproducibility and shadow gate | NFR-02 / AC-06 | BLOCKED: no approvals |

Proposed tests: test_segment_geography_disclosure_change_asof; test_segment_geography_disclosure_change_baseline; test_segment_geography_disclosure_change_negative; test_segment_geography_disclosure_change_holdout; test_segment_geography_disclosure_change_rights. Definition of done: 98% precision; >=30% false-change reduction on blinded labeled filings; >=70% coverage; zero silently unbalanced tables Independent evidence, not narrative completion.
