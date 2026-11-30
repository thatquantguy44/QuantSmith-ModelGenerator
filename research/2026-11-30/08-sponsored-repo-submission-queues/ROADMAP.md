# ROADMAP — Sponsored Repo Trade Submission and Settlement Queue Control
**QMG-20261130-08 | A — Securities finance | US FICC sponsored Treasury repo | priority 90/100 | proposed design**

1. **Gate 0, evidence:** Validate official sponsor page to file-level provenance, rights and release clocks. Stop if history cannot be reconstructed.
2. **Gate 1, synthetic design:** Test mathematical units, Trade eligibility, sponsor/member workflow, authorization and cutoff/time-zone calendar hard-coded. and Simulate day-end outage and duplicate trade submission; ensure idempotent deduplication. with fabricated events only. No empirical claim.
3. **Gate 2, retrospective:** Freeze US FICC sponsored Treasury repo event windows; compare FIFO submission with fixed buffer with deadline-aware earliest-due-date with rejection priority. Stop: Stop if relative late novation drop <20% or rejects/rework increase.
4. **Gate 3, paper/shadow:** Human review of execution and legal scope; monitor On-time novation rate, rework, throughput, processing cost and aged exceptions in shadow mode over a pre-registered holdout horizon.
5. **Gate 4, possible production:** Require separate change approval, entitlements, operational owner, monitoring and rollback plan; no automatic trading or deployment.

**Dependencies/blockers:** licensed market execution and clearing times; approved sponsor RTTM submission, reject and settlement logs; actual executable liquidity and distinct event sample sizes.
