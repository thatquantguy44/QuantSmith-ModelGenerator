# ROADMAP — Matched-Book Security-Specific Quantity Gap Control
Illustrative planning durations, no promised delivery. Difficulty High.

- **Weeks 1–2: source gate.** Confirm Shares lent/borrowed, owned eligible supply, contractual return rights, borrow quote sizes, restrictions, event timestamps, availability policy and licensed needs. Stop if no decision-relevant grain or legal rights.
- **Weeks 3–4: baseline gate.** Build synthetic security × book × decision timestamp fixtures, Fixed maximum uncovered shares per security, negative controls (Zero inventory, borrow termination, quote capacity shock, locked restricted stock). Stop if baseline infeasible or temporal clock unclear.
- **Weeks 5–8: candidate gate.** Implement Convex asymmetric replacement cost inventory controller; freeze independent test design and capacity assumptions. Evaluate Net replacement cost, uncovered duration, fill rate, tail shortage. Stop if 10% reduction in replacement cost; no deterioration in fill beyond 1pp; zero unapproved shortfalls is not satisfied; record inconclusive outcomes.
- **Weeks 9–12: independent shadow review.** Test realistic costs, monitoring, abstention, fallback and approvals. Consider Robust multi-period control with borrow supply scenarios and transaction fees only if measurable improvement warrants added complexity.

Illustrative ROI uses 6-month launch delay; this is separate from initial research milestone estimates. No deployment authorized.
