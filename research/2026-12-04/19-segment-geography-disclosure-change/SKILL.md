---
name: segment-geography-disclosure-change
description: "Design and evaluate Segment Geography Disclosure Change Detector for Equity Risk using point-in-time evidence and independently checked baseline."
---
# Reusable skill
Trigger: research request to abstain from geographic risk updates when segment definitions change without a reconcilable bridge.

1. Read SPEC/SOURCES and identify issuer × filing accession × segment label × fiscal period; inventory approved 10-K/20-F geography table, taxonomy contexts, amendments, reported totals, prior segment labels and definition passages.
2. Enforce First public filing dissemination; prior as-of mapping frozen; later recast values only as new information. Freeze source versions and release manifest. Missing evidence -> BLOCKED.
3. Create negative fixture Recast prior year, mixed dimension, missing total, overlapping region, prompt injection in filing; verify economic and temporal invariants.
4. Build Latest standardized geography tags with name matching; test against synthetic cost scenario and feasible decisions.
5. Fit Evidence-span extraction and constrained revenue bridge with abstention on train only; compare Human-labeled semantic matching with uncertainty calibration and change-point detection only on preregistered validation.
6. Score Precision, reconciliation error, false exposure changes, coverage on untouched holdout; apply 98% precision; >=30% false-change reduction on blinded labeled filings; >=70% coverage; zero silently unbalanced tables. Record negative/inconclusive outcomes.
7. Emit claim ledger, run manifest, evaluation report and HANDOFF; independent reviewer verifies numerical artifacts and permissions.

No execution authority or unrestricted data access. Reusable skill is a design document.
