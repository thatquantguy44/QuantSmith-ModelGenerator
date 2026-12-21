# 19 — Treasury Auction Bidder-Allotment Surprise and Curve Hedge

**B — Domestic/global quant | US rates | Priority 89/100 | Proposal only**

## Problem and value
Bid-to-cover can obscure shifts across bidder classifications; reported allocations may not identify ultimate owners. Decision value: $450m hypothetical eligible hedge exposure × 2 bp annual net value (hypothetical).

## Hypothesis and mathematics
Composition surprise improves next-session duration-neutral curve shock RMSE by 10% over auction tail and bid-to-cover alone.

Let w_k=A_k/sum_j A_j for mutually exclusive competitive allotments; z=w-E_train[w|tenor,size,calendar]; regress delta y_hedged=beta'z+gamma tail+epsilon. Enforce sum w=1, hedge weights satisfy DV01 neutrality and position bounds. Bidder categories are not investor nationality.

## Data and decision time
Domain fields: auction_id, tenor, offering, competitive category accepted amounts, result time, when-issued price, curve quotes. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
At official result dissemination; when-issued reference quote strictly pre-result; execute only next feasible quote.

- [Public foundation](https://www.treasurydirect.gov/auctions/announcements-data-results/announcement-results-press-releases/) — Historical auction announcements/results archive; bidder categories need field verification.
- [Public foundation](https://www.treasurydirect.gov/auctions/when-auctions-happen/schedule-auction-reopenings/) — Reopening increases outstanding amount under existing CUSIP; auction and issue dates differ.
Licensed: When-issued quotes and intraday executable yield curves. Permissioned: Approved hedge constraints and costs.

## Methods and evaluation
Primary gate (preregister): Composition surprise improves next-session duration-neutral curve shock RMSE by 10% over auction tail and bid-to-cover alone. Metrics: RMSE, tail risk, transaction-cost-adjusted hedge error. Compare Tail, bid-to-cover and lagged curve vs Composition residual ridge/local projection vs Compositional log-ratio hierarchical panel with regime changes with identical eligible universe, timestamp and execution constraints; include no-action control when applicable. Use walk-forward folds, embargo overlapping targets, untouched final holdout and time/entity block bootstrap; report confidence intervals and multiplicity-adjusted evidence across tested variants. Reject if primary threshold not met, material hard constraint breach, or performance vanishes under realistic costs. Negative fixtures: Noncompetitive included in denominator, classification changes, result timestamp leak. Shadow mode 30 decision days (or >=2 full release cycles for quarterly/seasonal data plus enough historical independent events), no execution, human adjudication; insufficient sample = BLOCKED.

## Economics and feasibility
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $125k; launch month 6; annual net operating benefit $90k, assumption $450m hypothetical eligible hedge exposure × 2 bp annual net value. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +8.0%; 50% realization -46.0%; zero benefit −100%; break-even annual benefit $83.3k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
Difficulty/feasibility: Medium-high / high public descriptive, trading gated. Publication contribution: Bidder-composition innovation and rates price discovery; academic novelty unproven. Archive distinction: Dealer intermediation capacity targets repo supply; this targets post-auction curve risk with bidder composition.

## Architecture and status
Propose Python adapter, feature builder, baseline/candidate, evaluator and audit manifest using statsmodels, scipy, polars; shared PIT/source/economics modules. BLOCKED for empirical validation: When-issued quotes and intraday executable yield curves; Approved hedge constraints and costs. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.

[Specification](SPEC.md) · [Evaluation](EVALS.md) · [Handoff](HANDOFF.md) · [Sources](SOURCES.md)
