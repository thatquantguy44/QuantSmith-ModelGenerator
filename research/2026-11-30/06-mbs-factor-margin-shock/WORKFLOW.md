# WORKFLOW — Agency MBS Factor-Release Repo Coverage Shock
**QMG-20261130-06 | A — Securities finance | US Fannie Mae agency MBS pools | priority 92/100 | proposed design**

1. **Data:** Check fannie provider page, file clocks, entitlement and missing events; keep publication corrections as separate versions.
2. **Hypothesis:** Pre-register Does a first-release factor model lower next-day coverage shortfalls >=10% versus prior-month roll-forward with no larger cash buffer? Outcome and decision are measured after Receive MBS factor file, record file-level time; decide only after release and before repo margin call cutoff.
3. **Baseline:** Replay Prior-month factor with fixed prepayment rate using only as-of fields and constraints: Factor revision vintage and publication time; no price or agreement term after next-day decision.
4. **Candidate:** Try pool-level factor surprise model plus deterministic coverage calculator; use hierarchical prepayment state model and robust liquidity buffer only if net incremental value and sample permit.
5. **Validation:** Chronological/issuer or country holdout, falsification (Stop if fewer than 10% simulated shortfalls prevented or buffer rises relative to baseline.) and negative test (Replace first-release factors with revisions and ensure later corrections cannot improve historical decisions.).
6. **Review:** Independent finance and data-rights review examines Published factor is public; repo balances and eligible pool agreements are private. Escalate no-go and rights blockers; subsequent shadow run requires separate authorization.

Each transition records input version, output checksum, time and evidence status. This workflow is proposed and has not run.
