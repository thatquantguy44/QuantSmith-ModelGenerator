# README — Australia gas nomination-to-flow imbalance
B — Domestic/global quant | Australian energy markets | 19 | DESIGN ONLY — implementation/empirical validation BLOCKED.

Category: B — Domestic/global quant; Australian energy markets; score 87/100.

Problem/decision: Pipeline nominations are schedules, not realized gas flows; forecast revisions and deviations can improve balancing risk estimates.

Hypothesis/go threshold: 10% lower next-day pinball loss; 5% lower modeled imbalance cost with zero capacity violations. Null: no material improvement over feasible baseline or any hard constraint violation.

Mathematics: e_{n,t}=F_{n,t}−N_{n,t|t0}; F realized flow, N frozen nomination, t0 pre-delivery cutoff; optimize buffer b≥0 min cb+E[p(e−b)^+]; facility capacity and direction limits.

Baseline: Historical seasonal absolute deviation. Candidate: Vintage-aligned quantile imbalance model. Advanced: Hierarchical network error model with correlated outages.

Input contract: facility_id, gas_day, nomination_vintage, published_at, actual_flow, direction, capacity. Timing: At nomination cutoff; actual flow and later revised nomination excluded; DST gas-day mapping. Leakage/survivorship risks: Historical overwrites, changing nominations, outage notices after decision.

1. Public first: AEMO GBB publishes nominations, flows and capacity outlooks; archive of first vintages unconfirmed. Verified source pages (not datasets downloaded):
- https://www.aemo.com.au/energy-systems/gas/gas-bulletin-board-gbb/data-gbb
2. Licensed: licensed gas balancing prices and hub quotes. Obtain written research and retention rights; no redistribution.
3. Permissioned: permissioned nomination version history if public archive absent. No actual records or identifiers in public repo. Verify granular availability, historical vintages and licensing before use.

Illustrative, undiscounted 24-month project ROI only: budget $135k (development/data/maintenance), annual net benefit $80k after direct execution friction, launch delay 7 months, driver $400m annual eligible balancing exposure × 2 bp. ROI=(B*(24-d)/12-C)/C=-16.0%; at 50% benefit -58.0%; zero benefit −100%; annual break-even $95.3k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.

Feasibility: High difficulty; first-vintage archive blocked. Publication contribution: Forecast vintage errors and physical balancing costs. Novelty screen: Not US takeaway network: planned-versus-realized nomination error and balancing buffer.

