# ROADMAP — ADR Conversion Latency and Lending Inventory Mobility
**QMG-20261130-10 | A — Securities finance | US ADRs and home-market underlying shares (Japan, UK examples) | priority 88/100 | proposed design**

1. **Gate 0, evidence:** Validate official adr page to file-level provenance, rights and release clocks. Stop if history cannot be reconstructed.
2. **Gate 1, synthetic design:** Test mathematical units, Depositary agreement, local holidays, FX settlement and custody ownership must all permit conversion. and Inject reverse split ratio change and holiday mismatch; must reject stale ratio conversion. with fabricated events only. No empirical claim.
3. **Gate 2, retrospective:** Freeze US ADRs and home-market underlying shares (Japan, UK examples) event windows; compare Zero conversion; serve ADR borrows from existing ADR inventory with cost-and-time threshold with hard calendar filter. Stop: Stop if fill improvement <4 pp or fails exceed existing ADR lending baseline.
4. **Gate 3, paper/shadow:** Human review of execution and legal scope; monitor Incremental executable fill pp, net fee USD, conversion miss, settlement fail rate in shadow mode over a pre-registered holdout horizon.
5. **Gate 4, possible production:** Require separate change approval, entitlements, operational owner, monitoring and rollback plan; no automatic trading or deployment.

**Dependencies/blockers:** licensed ADR/local prices, conversion quote and availability; approved inventory, depositary instruction, local custodian settlement evidence; actual executable liquidity and distinct event sample sizes.
