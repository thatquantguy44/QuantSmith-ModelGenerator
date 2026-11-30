# WORKFLOW — Concurrent Locate Queue Fairness and Capacity Allocation
**QMG-20261130-03 | A — Securities finance | US equity stock-loan locates | priority 95/100 | proposed design**

1. **Data:** Check regsho provider page, file clocks, entitlement and missing events; keep publication corrections as separate versions.
2. **Hypothesis:** Pre-register Does expiration-aware allocation cut expired capacity by >=15% without worsening the minimum borrower fill ratio by >2 pp versus timestamp FIFO? Outcome and decision are measured after Snapshot inventory at locate receipt; decision at microbatch close before request expiry; never use later borrow fills as inputs.
3. **Baseline:** Replay Timestamp FIFO with hard capacity check using only as-of fields and constraints: One share cannot satisfy two locates; legal priority, borrower caps, expiration, and audit order override objective.
4. **Candidate:** Try min-cost flow with calibrated conversion probabilities; use online constrained bandit with conservative off-policy evaluation only if net incremental value and sample permit.
5. **Validation:** Chronological/issuer or country holdout, falsification (Stop if expired capacity reduction <15%, a protected group loses >2 pp fill, or duplicate commitment >0.) and negative test (Duplicate-inventory synthetic race and request-order randomization; assert zero over-allocation.).
6. **Review:** Independent finance and data-rights review examines No private lending quotes or client identities in public; all worked examples synthetic. Escalate no-go and rights blockers; subsequent shadow run requires separate authorization.

Each transition records input version, output checksum, time and evidence status. This workflow is proposed and has not run.
