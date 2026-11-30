# ROADMAP — FICC Intraday Margin Cash Buffer under Settlement Shocks
**QMG-20261130-04 | A — Securities finance | US cleared Treasury and agency repo | priority 94/100 | proposed design**

1. **Gate 0, evidence:** Validate official ficc page to file-level provenance, rights and release clocks. Stop if history cannot be reconstructed.
2. **Gate 1, synthetic design:** Test mathematical units, Funding lead time, CCP notice rules, authorized credit lines and no negative available cash. and Replay missing/inverted notices and 3-sigma price gap; fails closed to larger buffer. with fabricated events only. No empirical claim.
3. **Gate 2, retrospective:** Freeze US cleared Treasury and agency repo event windows; compare Fixed historical-peak buffer with scenario linear program using public methodology proxies. Stop: No-go if >0.5% simulated payment lateness or cost saving <8% after stresses.
4. **Gate 3, paper/shadow:** Human review of execution and legal scope; monitor Cost of carry, breach probability, missed deadlines, extreme shortfall USD in shadow mode over a pre-registered holdout horizon.
5. **Gate 4, possible production:** Require separate change approval, entitlements, operational owner, monitoring and rollback plan; no automatic trading or deployment.

**Dependencies/blockers:** licensed intraday rate/price and clearing methodology parameters; approved clearing notices, positions, account cash and credit line terms; actual executable liquidity and distinct event sample sizes.
