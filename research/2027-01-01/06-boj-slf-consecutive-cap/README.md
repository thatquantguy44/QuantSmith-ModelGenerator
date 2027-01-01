# README — BOJ SLF consecutive-use ceiling and scarcity
A — Securities finance | Japan government bond repo | 06 | DESIGN ONLY — implementation/empirical validation BLOCKED.

Category: A — Securities finance; Japan government bond repo; score 95/100.

Problem/decision: Facility usage can stop because eligibility is exhausted rather than because collateral scarcity abates.

Hypothesis/go threshold: 10% lower five-session pinball loss; stable across issue holdouts; no causal claim absent identification. Null: no material improvement over feasible baseline or any hard constraint violation.

Mathematics: Qτ(specialness_{i,t+5}|X)=α_i+β max(0,n_it-L_it+1)+γX; n observed consecutive issue-use proxy, L published cap, X prior scarcity and issue controls; actual counterparty eligibility unobserved; use bounds and exceptions.

Baseline: Lagged specialness and aggregate SLF amount. Candidate: Policy-versioned panel quantile model. Advanced: Latent counterparty eligibility model with interval bounds and regime holdouts.

Input contract: issue_id, public_operation_date, accepted_qty, rule_version, publication_ts, specific_repo_rate. Timing: Daily after BOJ result publication; rule changes from published effective dates; unknown issue user counts bounded. Leakage/survivorship risks: Treating public issue run as individual participant run; policy endogeneity; exempt rolls.

1. Public first: BOJ publishes issue-level SLF results and July 2026 operation outline. Verified source pages (not datasets downloaded):
- https://www.boj.or.jp/en/statistics/boj/fm/ope/d_release/slf/index.htm
- https://www.boj.or.jp/en/mopo/measures/mkt_ope/ope_b/opetori11.htm
2. Licensed: licensed JGB specific repo and GC rates. Obtain written research and retention rights; no redistribution.
3. Permissioned: permissioned facility-eligibility histories if ever accessible. No actual records or identifiers in public repo. Verify granular availability, historical vintages and licensing before use.

Illustrative, undiscounted 24-month project ROI only: budget $125k (development/data/maintenance), annual net benefit $100k after direct execution friction, launch delay 6 months, driver $500m monitored eligible funding × 2 bp assumed annual decision value. ROI=(B*(24-d)/12-C)/C=20.0%; at 50% benefit -40.0%; zero benefit −100%; annual break-even $83.3k. Not empirical, not validated capacity; assume no overlapping savings, verify adoption and actual market impact independently.

Feasibility: Medium-high difficulty; public structural monitor feasible. Publication contribution: Censored facility demand under administrative eligibility. Novelty screen: Different from SOMA extension persistence: explicit administrative consecutive-use cap.

