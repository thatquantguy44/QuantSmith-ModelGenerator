# PLAN — Segment Geography Disclosure Change Detector for Equity Risk
Design only. Market: US and foreign SEC-reporting multinational equities.

**Pipeline:** Capture 10-K/20-F geography table, taxonomy contexts, amendments, reported totals, prior segment labels and definition passages; normalize to issuer × filing accession × segment label × fiscal period; apply clock policy: First public filing dissemination; prior as-of mapping frozen; later recast values only as new information. Preserve release manifests, source version and rights. Use source-specific explicit unknown values rather than zero-filling.

**Baseline and candidate:** Build Latest standardized geography tags with name matching before Evidence-span extraction and constrained revenue bridge with abstention. Keep feature construction and available opportunity sets identical; advanced alternative Human-labeled semantic matching with uncertainty calibration and change-point detection only after baseline comparison. Decision output: Abstain from geographic risk updates when segment definitions change without a reconcilable bridge.

**Implementation interfaces:** `adapters/segment_geography_disclosure_change.py` → `schemas.py` (grain/units/time) → `baseline.py` → `model.py` → `policy.py` (constraints from SPEC) → `eval.py`. Each interface receives immutable as_of and config; no direct source retrieval during holdout scoring. Shared temporal joins, evidence and cost modules reuse across ideas.

**Risk-specific design:** Segment labels ambiguous, overlapping geography and customer location, reporting currency, issuer selection. Require negative fixtures: Recast prior year, mixed dimension, missing total, overlapping region, prompt injection in filing. Holdout metric Precision, reconciliation error, false exposure changes, coverage; gate 98% precision; >=30% false-change reduction on blinded labeled filings; >=70% coverage; zero silently unbalanced tables. Route missing evidence to BLOCKED, preserve failed runs.

**Cost and capacity:** 4,000 filings/year × 0.25h × $100/hour = $100k/year assumed time savings; don't count overlapping XBRL pipeline benefits. Independent economic signoff required. Very high for public filing prototype.
