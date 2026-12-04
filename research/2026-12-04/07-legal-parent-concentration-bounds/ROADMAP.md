# ROADMAP — Legal-Parent Concentration Limits under Ownership Uncertainty
Illustrative planning durations, no promised delivery. Difficulty Medium.

- **Weeks 1–2: source gate.** Confirm LEI relationship and exception codes, effective/record times, approved limit groups, exposures, legal overrides, availability policy and licensed needs. Stop if no decision-relevant grain or legal rights.
- **Weeks 3–4: baseline gate.** Build synthetic LEI × effective relationship vintage × exposure date fixtures, Immediate LEI limit check plus manual review, negative controls (Parent change, missing LEI, multiple plausible parents, invalid guarantee inference). Stop if baseline infeasible or temporal clock unclear.
- **Weeks 5–8: candidate gate.** Implement Interval graph grouping and robust limit test; freeze independent test design and capacity assumptions. Evaluate Seeded breach recall, false escalations, unknown coverage, solver latency. Stop if 100% seeded breach recall; 20% fewer false escalations versus all-unknown-worst-case; zero unapproved automatic passes is not satisfied; record inconclusive outcomes.
- **Weeks 9–12: independent shadow review.** Test realistic costs, monitoring, abstention, fallback and approvals. Consider Mixed-integer assignment bounds with uncertainty provenance only if measurable improvement warrants added complexity.

Illustrative ROI uses 5-month launch delay; this is separate from initial research milestone estimates. No deployment authorized.
