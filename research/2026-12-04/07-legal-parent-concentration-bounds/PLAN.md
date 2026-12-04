# PLAN — Legal-Parent Concentration Limits under Ownership Uncertainty
Design only. Market: Global repo and securities lending.

**Pipeline:** Capture LEI relationship and exception codes, effective/record times, approved limit groups, exposures, legal overrides; normalize to LEI × effective relationship vintage × exposure date; apply clock policy: Before allocation; use GLEIF snapshot available then and approved effective legal grouping; never infer guarantee from accounting consolidation. Preserve release manifests, source version and rights. Use source-specific explicit unknown values rather than zero-filling.

**Baseline and candidate:** Build Immediate LEI limit check plus manual review before Interval graph grouping and robust limit test. Keep feature construction and available opportunity sets identical; advanced alternative Mixed-integer assignment bounds with uncertainty provenance only after baseline comparison. Decision output: Escalate collateral or counterparty exposure limits robustly across legally plausible group mappings.

**Implementation interfaces:** `adapters/legal_parent_concentration_bounds.py` → `schemas.py` (grain/units/time) → `baseline.py` → `model.py` → `policy.py` (constraints from SPEC) → `eval.py`. Each interface receives immutable as_of and config; no direct source retrieval during holdout scoring. Shared temporal joins, evidence and cost modules reuse across ideas.

**Risk-specific design:** Accounting ownership not legal risk group; orphan/suppressed records; stale links. Require negative fixtures: Parent change, missing LEI, multiple plausible parents, invalid guarantee inference. Holdout metric Seeded breach recall, false escalations, unknown coverage, solver latency; gate 100% seeded breach recall; 20% fewer false escalations versus all-unknown-worst-case; zero unapproved automatic passes. Route missing evidence to BLOCKED, preserve failed runs.

**Cost and capacity:** 2,000 escalations/year × 0.5h × $100/hour = $100k maximum labor pool; assume 60% realized = $60k/year. Independent economic signoff required. High synthetic; legal review mandatory.
