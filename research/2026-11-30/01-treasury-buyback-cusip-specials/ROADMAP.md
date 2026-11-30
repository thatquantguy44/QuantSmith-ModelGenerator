# ROADMAP — Treasury Buyback Acceptance and CUSIP Repo Specialness
**QMG-20261130-01 | A — Securities finance | US off-the-run Treasury notes and bonds | priority 97/100 | proposed design**

1. **Gate 0, evidence:** Validate official buybacks page to file-level provenance, rights and release clocks. Stop if history cannot be reconstructed.
2. **Gate 1, synthetic design:** Test mathematical units, Cash, authorized CUSIP and concentration ceilings; no inventory commitment without live quote and settlement confirmation. and Shift buyback acceptance dates +20 trading days and compare unaccepted CUSIPs; no positive placebo. with fabricated events only. No empirical claim.
3. **Gate 2, retrospective:** Freeze US off-the-run Treasury notes and bonds event windows; compare Maturity-matched prior-day GC-minus-special spread with matched difference-in-differences with announcement-time controls. Stop: Falsify if matched lower confidence bound for incremental spread is <=0 bp or cost-inclusive gain is <=0 on holdout.
4. **Gate 3, paper/shadow:** Human review of execution and legal scope; monitor Out-of-event incremental bp after borrow/fail charges; 95% shortfall; matched event count in shadow mode over a pre-registered holdout horizon.
5. **Gate 4, possible production:** Require separate change approval, entitlements, operational owner, monitoring and rollback plan; no automatic trading or deployment.

**Dependencies/blockers:** licensed issue-level repo quotes and issue float; approved CUSIP positions, available borrow and funding limits; actual executable liquidity and distinct event sample sizes.
