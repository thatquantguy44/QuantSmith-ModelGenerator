# ROADMAP — Treasury Fail-Charge Pass-Through Chain Ledger
**QMG-20261130-05 | A — Securities finance | US Treasury delivery chains | priority 93/100 | proposed design**

1. **Gate 0, evidence:** Validate official tmpg page to file-level provenance, rights and release clocks. Stop if history cannot be reconstructed.
2. **Gate 1, synthetic design:** Test mathematical units, No double-counting of charges; contract/legal reviewer determines charge applicability and waiver. and Introduce duplicate/cancelled legs, stale corrections and different day-count; assert no duplicate recoveries. with fabricated events only. No empirical claim.
3. **Gate 2, retrospective:** Freeze US Treasury delivery chains event windows; compare Weekly net fails by issue and counterparty with deterministic event-sourced leg matching with tolerance windows. Stop: Stop if incremental valid recovery <10% or unsupported claim rate >1% in blind sample.
4. **Gate 3, paper/shadow:** Human review of execution and legal scope; monitor Validated recovery USD net of cost, false charge rate, unmatched legs, reviewer hours in shadow mode over a pre-registered holdout horizon.
5. **Gate 4, possible production:** Require separate change approval, entitlements, operational owner, monitoring and rollback plan; no automatic trading or deployment.

**Dependencies/blockers:** licensed settlement status confirmations; approved settlements, contract terms, dispute and charge ledger; actual executable liquidity and distinct event sample sizes.
