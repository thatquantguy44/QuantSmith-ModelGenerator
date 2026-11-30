# ROADMAP — Convertible Delta-Hedge Rebalance Borrow Demand
**QMG-20261130-07 | A — Securities finance | US convertible issuers and listed common equity | priority 91/100 | proposed design**

1. **Gate 0, evidence:** Validate official trace page to file-level provenance, rights and release clocks. Stop if history cannot be reconstructed.
2. **Gate 1, synthetic design:** Test mathematical units, Issuance date and conversion adjustment effective dates; hedge sizing bounded by public issue outstanding. and Remove convertible term updates published after test decision; hold out issuers and restructurings. with fabricated events only. No empirical claim.
3. **Gate 2, retrospective:** Freeze US convertible issuers and listed common equity event windows; compare Short interest plus new issue notional rank with convertible terms parser + transparent delta approximation. Stop: Stop if NDCG lift <5% or realized net financing benefit <=0 in untouched issuers.
4. **Gate 3, paper/shadow:** Human review of execution and legal scope; monitor Borrow demand rank NDCG@20, top-decile recall-adjusted margin, calibration in shadow mode over a pre-registered holdout horizon.
5. **Gate 4, possible production:** Require separate change approval, entitlements, operational owner, monitoring and rollback plan; no automatic trading or deployment.

**Dependencies/blockers:** licensed convert terms, option surfaces, lendable inventory/fees; approved borrow locates, observed hedge flow and inventory; actual executable liquidity and distinct event sample sizes.
