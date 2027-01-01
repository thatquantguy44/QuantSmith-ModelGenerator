# README — Concurrent SFT RFQ credit reservation races
A — Securities finance | US repo and stock loan | 10 | DESIGN ONLY — implementation/empirical validation BLOCKED.

Category: A — Securities finance; US repo and stock loan; score 97/100.

Problem/decision: Simultaneous firm quote commitments may individually pass credit checks but collectively exceed an approved limit; reserve exposure until quote expires or is accepted.

Hypothesis/go threshold: Zero seeded limit overshoots; 20% fewer false rejections at no increased actual limit breaches; synthetic p99 <100 ms target. Null: no material improvement over feasible baseline or any hard constraint violation.

Mathematics: E_c(t)+Σ_j R_j(t)≤L_c(t); R_j≥0 contingent incremental exposure under approved conservative scenario; atomic reserve/release/convert, no netting without authorization; optimize accepted net contribution subject to limits.

Baseline: Independent pre-trade snapshot check. Candidate: Serializable reservation state machine and race replay. Advanced: SMT concurrency model plus opportunity-cost admission policy.

Input contract: credit_scope, quote_id, expiry_ts, exposure_delta, reservation_status, event_version, limit_version. Timing: At firm commitment, atomic limit and reservation snapshot; release only confirmed expiry/cancel. Leakage/survivorship risks: Counting accepted trades and reserved quote twice; out-of-order acknowledgements; quote cancellation not final.

1. Public first: ICMA institutional repo background and Federal Reserve intermediary study; no quote logs. Verified source pages (not datasets downloaded):
- https://www.isma.org/market-practice-and-regulatory-policy/repo-and-collateral-markets/icma-ercc-publications/frequently-asked-questions-on-repo/12-what-is-an-open-repo/
- https://www.federalreserve.gov/econres/notes/feds-notes/the-12-trillion-u-s-repo-market-evidence-from-a-novel-panel-of-intermediaries-20250711.html
2. Licensed: licensed market quote context optional. Obtain written research and retention rights; no redistribution.
3. Permissioned: permissioned credit policy and lifecycle records; synthetic first. No actual records or identifiers in public repo. Verify granular availability, historical vintages and licensing before use.

Illustrative, undiscounted 24-month project ROI only: budget $105k (development/data/maintenance), annual net benefit $125k after direct execution friction, launch delay 4 months, driver 1,000 avoided false reviews × $125. ROI=(B*(24-d)/12-C)/C=98.4%; at 50% benefit -0.8%; zero benefit −100%; annual break-even $63.0k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.

Feasibility: Medium difficulty; high synthetic feasibility. Publication contribution: Concurrency-safe financial limit enforcement. Novelty screen: Prior double-pledge tracks inventory, prior credit-line optimization allocates limits; this is atomic concurrent contingent credit commitment.

