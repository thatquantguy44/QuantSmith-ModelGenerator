# WORKFLOW — STRIPS Reconstitution and Coupon-Collateral Scarcity
**QMG-20261130-09 | A — Securities finance | US Treasury stripped principal/coupon securities | priority 89/100 | proposed design**

1. **Data:** Check strip provider page, file clocks, entitlement and missing events; keep publication corrections as separate versions.
2. **Hypothesis:** Pre-register Does cost-aware strip reconstitution improve collateral-covered funding value >=3 bp versus holding the strip basket, after all fees and settlement latency? Outcome and decision are measured after Monthly Treasury activity is aggregate and lagged; live decision uses current dated eligible lot and executable quoted prices.
3. **Baseline:** Replay Do nothing; finance each strip independently using only as-of fields and constraints: All required legs and legal eligibility present; transformation and financing both settle before liability deadline.
4. **Candidate:** Try deterministic conversion cost and eligibility screen; use integer matching with time-window and stressed execution constraints only if net incremental value and sample permit.
5. **Validation:** Chronological/issuer or country holdout, falsification (Stop if verified executable improvement <3 bp or coverage breach occurs in stress.) and negative test (Remove one coupon leg; candidate must abstain rather than invent a reconstitution.).
6. **Review:** Independent finance and data-rights review examines Public monthly STRIPS totals do not identify who holds legs or prove transformation capacity. Escalate no-go and rights blockers; subsequent shadow run requires separate authorization.

Each transition records input version, output checksum, time and evidence status. This workflow is proposed and has not run.
