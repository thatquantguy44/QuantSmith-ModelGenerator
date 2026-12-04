# PLAN — Matched-Book Security-Specific Quantity Gap Control
Design only. Market: US equity stock-loan intermediation.

**Pipeline:** Capture Shares lent/borrowed, owned eligible supply, contractual return rights, borrow quote sizes, restrictions, event timestamps; normalize to security × book × decision timestamp; apply clock policy: After confirmed inventory events, before proposed borrow/return; quotes must be executable at action size. Preserve release manifests, source version and rights. Use source-specific explicit unknown values rather than zero-filling.

**Baseline and candidate:** Build Fixed maximum uncovered shares per security before Convex asymmetric replacement cost inventory controller. Keep feature construction and available opportunity sets identical; advanced alternative Robust multi-period control with borrow supply scenarios and transaction fees only after baseline comparison. Decision output: Choose permitted borrow/return adjustments to limit uncovered security-specific share gaps.

**Implementation interfaces:** `adapters/matched_book_quantity_gap.py` → `schemas.py` (grain/units/time) → `baseline.py` → `model.py` → `policy.py` (constraints from SPEC) → `eval.py`. Each interface receives immutable as_of and config; no direct source retrieval during holdout scoring. Shared temporal joins, evidence and cost modules reuse across ideas.

**Risk-specific design:** Borrow quote selection, hidden owner recalls; shared lots double-counted. Require negative fixtures: Zero inventory, borrow termination, quote capacity shock, locked restricted stock. Holdout metric Net replacement cost, uncovered duration, fill rate, tail shortage; gate 10% reduction in replacement cost; no deterioration in fill beyond 1pp; zero unapproved shortfalls. Route missing evidence to BLOCKED, preserve failed runs.

**Cost and capacity:** $300m assumed addressable gross matched-book notional × 4 bps annual net gap saving = $120k; ensure no overlapping inventory benefits. Independent economic signoff required. Medium-high with private event history.
