# 02 — Collateral Concentration Denominator-Cliff Stress

**A — Securities finance | US/EU collateralized financing | Priority 96/100 | Proposal only**

## Problem and value
A compliant issuer weight can breach a cap when unrelated collateral falls or is withdrawn even with unchanged issuer exposure. Decision value: $600m eligible collateral × 2 bp annual net avoided replacement cost (hypothetical).

## Hypothesis and mathematics
Reduce stressed concentration breaches by 15% at equal initial coverage and no higher carrying cost than a 2% tolerance.

For scenario s, w_js=V_js/(sum_i V_is), V_is=q_i P_is (1-h_is) if contract uses haircut-adjusted value; otherwise use contract basis. Choose buffer b_j to minimize carry subject to w_js<=L_j in approved stress set, coverage>=R, no unauthorized assets. Reject zero denominator.

## Data and decision time
Domain fields: lot_id, issuer_id, valuation_basis, price, haircut, concentration_cap, scenario_id, withdrawal_status. Each record also carries source_id, version, observed_at, published_at, available_at, ingested_at, rights_scope, hash and units. available_at = latest of legitimate release, authorized availability and ingestion (or documented historical reconstruction); require <= decision_at. Unknown release times => exclude or conservative documented upper bound. Store append-only revisions, dead/delisted entities and rejected/failed records; never backfill future labels.
Recompute after confirmed valuations or approved withdrawals; scenario shocks frozen before validation.

- [Public foundation](https://dtcclearning.com/products-and-services/fixed-income-clearing/clearing-fund-management-cfm.html) — FICC deposit/withdrawal/substitution interface is documented; member records are not public.
- [Public foundation](https://www.sec.gov/data-research/sec-markets-data/form-n-port-data-sets) — Quarterly bulk postings of public fund holdings; not loan-level live exposure.
Licensed: Approved price and issuer master. Permissioned: Collateral holdings, legal cap definitions and withdrawal events.

## Methods and evaluation
Primary gate (preregister): Reduce stressed concentration breaches by 15% at equal initial coverage and no higher carrying cost than a 2% tolerance. Metrics: Stress breaches, buffer cost, coverage violations. Compare Static percentage cap check vs Scenario ratio stress and buffer optimizer vs Distributionally robust fractional constraints with joint withdrawals with identical eligible universe, timestamp and execution constraints; include no-action control when applicable. Use walk-forward folds, embargo overlapping targets, untouched final holdout and time/entity block bootstrap; report confidence intervals and multiplicity-adjusted evidence across tested variants. Reject if primary threshold not met, material hard constraint breach, or performance vanishes under realistic costs. Negative fixtures: Unrelated asset shock, zero denominator, haircut basis mismatch. Shadow mode 30 decision days (or >=2 full release cycles for quarterly/seasonal data plus enough historical independent events), no execution, human adjudication; insufficient sample = BLOCKED.

## Economics and feasibility
Illustrative only: 24-month all-in research/engineering/data/maintenance cost $125k; launch month 5; annual net operating benefit $120k, assumption $600m eligible collateral × 2 bp annual net avoided replacement cost. Benefit after direct execution frictions but before project costs. Base ROI = (annual benefit × (24−delay)/12 − cost)/cost = +52.0%; 50% realization -24.0%; zero benefit −100%; break-even annual benefit $78.9k. Not measured P&L or forecast; validate actual eligible volume, adoption, costs and overlap before approval.
Difficulty/feasibility: Medium-high / high synthetic feasibility. Publication contribution: Endogenous denominator risk in collateral controls; academic novelty unproven. Archive distinction: ETF look-through maps issuers; legal-parent bounds map groups; this stresses denominator dynamics holding identity fixed.

## Architecture and status
Propose Python adapter, feature builder, baseline/candidate, evaluator and audit manifest using numpy, scipy, cvxpy, hypothesis; shared PIT/source/economics modules. BLOCKED for empirical validation: Approved price and issuer master; Collateral holdings, legal cap definitions and withdrawal events. No entitlement, data licence, code, dependency lock, model fit, test, shadow run or production deployment verified. Synthetic fixtures may be constructed separately; no financial inference from them.

[Specification](SPEC.md) · [Evaluation](EVALS.md) · [Handoff](HANDOFF.md) · [Sources](SOURCES.md)
