# WORKFLOW — Segment Geography Disclosure Change Detector for Equity Risk
1. Define Abstain from geographic risk updates when segment definitions change without a reconcilable bridge. and freeze H1/metric threshold.
2. Capture source snapshots for 10-K/20-F geography table, taxonomy contexts, amendments, reported totals, prior segment labels and definition passages; validate timing: First public filing dissemination; prior as-of mapping frozen; later recast values only as new information.
3. Run synthetic negative cases (Recast prior year, mixed dimension, missing total, overlapping region, prompt injection in filing); quarantine missing/invalid observations.
4. Generate feasible baseline (Latest standardized geography tags with name matching) and cost ledger.
5. Train or construct Evidence-span extraction and constrained revenue bridge with abstention; compare advanced alternative on validation only.
6. Replay same frozen holdout with Precision, reconciliation error, false exposure changes, coverage; stress Segment labels ambiguous, overlapping geography and customer location, reporting currency, issuer selection; compute actual capacity and costs only with evidence.
7. Gate: 98% precision; >=30% false-change reduction on blinded labeled filings; >=70% coverage; zero silently unbalanced tables. If failed, archive negative; if insufficient data, BLOCKED; if passed, independent review before shadow.
8. Human reviews report, claims, code hash, source rights and reproducibility. No trading or automatic approval.

Proposed DAG: ingest -> rights/time -> fixtures -> baseline -> candidate -> holdout -> evidence -> human review.
