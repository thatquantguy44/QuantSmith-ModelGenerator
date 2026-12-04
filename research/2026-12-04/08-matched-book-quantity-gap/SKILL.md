---
name: matched-book-quantity-gap
description: "Design and evaluate Matched-Book Security-Specific Quantity Gap Control using point-in-time evidence and independently checked baseline."
---
# Reusable skill
Trigger: research request to choose permitted borrow/return adjustments to limit uncovered security-specific share gaps.

1. Read SPEC/SOURCES and identify security × book × decision timestamp; inventory approved Shares lent/borrowed, owned eligible supply, contractual return rights, borrow quote sizes, restrictions, event timestamps.
2. Enforce After confirmed inventory events, before proposed borrow/return; quotes must be executable at action size. Freeze source versions and release manifest. Missing evidence -> BLOCKED.
3. Create negative fixture Zero inventory, borrow termination, quote capacity shock, locked restricted stock; verify economic and temporal invariants.
4. Build Fixed maximum uncovered shares per security; test against synthetic cost scenario and feasible decisions.
5. Fit Convex asymmetric replacement cost inventory controller on train only; compare Robust multi-period control with borrow supply scenarios and transaction fees only on preregistered validation.
6. Score Net replacement cost, uncovered duration, fill rate, tail shortage on untouched holdout; apply 10% reduction in replacement cost; no deterioration in fill beyond 1pp; zero unapproved shortfalls. Record negative/inconclusive outcomes.
7. Emit claim ledger, run manifest, evaluation report and HANDOFF; independent reviewer verifies numerical artifacts and permissions.

No execution authority or unrestricted data access. Reusable skill is a design document.
