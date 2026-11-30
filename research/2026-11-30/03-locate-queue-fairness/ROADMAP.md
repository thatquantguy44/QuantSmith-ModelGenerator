# ROADMAP — Concurrent Locate Queue Fairness and Capacity Allocation
**QMG-20261130-03 | A — Securities finance | US equity stock-loan locates | priority 95/100 | proposed design**

1. **Gate 0, evidence:** Validate official regsho page to file-level provenance, rights and release clocks. Stop if history cannot be reconstructed.
2. **Gate 1, synthetic design:** Test mathematical units, One share cannot satisfy two locates; legal priority, borrower caps, expiration, and audit order override objective. and Duplicate-inventory synthetic race and request-order randomization; assert zero over-allocation. with fabricated events only. No empirical claim.
3. **Gate 2, retrospective:** Freeze US equity stock-loan locates event windows; compare Timestamp FIFO with hard capacity check with min-cost flow with calibrated conversion probabilities. Stop: Stop if expired capacity reduction <15%, a protected group loses >2 pp fill, or duplicate commitment >0.
4. **Gate 3, paper/shadow:** Human review of execution and legal scope; monitor Expired reserved shares, realized fill, fairness gaps, revoked-locate rate, processing latency in shadow mode over a pre-registered holdout horizon.
5. **Gate 4, possible production:** Require separate change approval, entitlements, operational owner, monitoring and rollback plan; no automatic trading or deployment.

**Dependencies/blockers:** licensed stock-loan indicative fee, quote and short interest; approved timestamped locate, actual fill, revocation and inventory logs; actual executable liquidity and distinct event sample sizes.
