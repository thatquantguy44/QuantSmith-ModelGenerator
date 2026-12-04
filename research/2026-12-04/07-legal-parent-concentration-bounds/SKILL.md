---
name: legal-parent-concentration-bounds
description: "Design and evaluate Legal-Parent Concentration Limits under Ownership Uncertainty using point-in-time evidence and independently checked baseline."
---
# Reusable skill
Trigger: research request to escalate collateral or counterparty exposure limits robustly across legally plausible group mappings.

1. Read SPEC/SOURCES and identify LEI × effective relationship vintage × exposure date; inventory approved LEI relationship and exception codes, effective/record times, approved limit groups, exposures, legal overrides.
2. Enforce Before allocation; use GLEIF snapshot available then and approved effective legal grouping; never infer guarantee from accounting consolidation. Freeze source versions and release manifest. Missing evidence -> BLOCKED.
3. Create negative fixture Parent change, missing LEI, multiple plausible parents, invalid guarantee inference; verify economic and temporal invariants.
4. Build Immediate LEI limit check plus manual review; test against synthetic cost scenario and feasible decisions.
5. Fit Interval graph grouping and robust limit test on train only; compare Mixed-integer assignment bounds with uncertainty provenance only on preregistered validation.
6. Score Seeded breach recall, false escalations, unknown coverage, solver latency on untouched holdout; apply 100% seeded breach recall; 20% fewer false escalations versus all-unknown-worst-case; zero unapproved automatic passes. Record negative/inconclusive outcomes.
7. Emit claim ledger, run manifest, evaluation report and HANDOFF; independent reviewer verifies numerical artifacts and permissions.

No execution authority or unrestricted data access. Reusable skill is a design document.
