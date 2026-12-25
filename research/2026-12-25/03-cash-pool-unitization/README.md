# 03 — Cash collateral reinvestment pool unitization dilution

Category: A — Securities finance | Geography: US securities lending

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Priority: 94/100 (editorial assessment of decision relevance, tractability and distinctness). Difficulty: medium; production feasibility conditional on evidence, synthetic prototype feasible.

## Problem and value
Subscriptions and withdrawals at stale pooled NAV can transfer value among participating lenders; distinguish pool return from owner flows.

## Falsifiable hypothesis
Candidate exceeds baseline under the following preregistered gate: 100% seeded wealth transfers found; 20% lower reconciliation expense; zero unexplained units. Null: no improvement or hard constraint breach.

## Mathematical design
U'=U+F/n; A'=A+F; n=A/U; F signed owner cash flow, A pool NAV assets net liabilities, U units; U'>0, approved valuation cutoff and no unauthorized transfers.

## Methods
Baseline: allocate return by end-of-day cash balance. Candidate: decimal unit ledger with cash flow timing. Advanced: uncertainty bounds on stale NAV + event replay.

## Data and timing
pool holdings, approved NAV marks, participant subscriptions/redemptions, cash accrual and fees. Decision: at authorized dealing cutoff, before allocating units; freeze NAV version. Principal risk: backdated subscriptions, corrected NAV, treating unavailable pool marks as known.

## Economics
Illustrative only: 24-month all-in project budget $110k; annual benefit $100k, driven by 1000 avoided errors × $100 net; delay 4 months. Net undiscounted ROI = (annual benefit × (24-delay)/12 − budget)/budget = 51.5%. At 50% realization: -24.2%; zero benefit: −100%; break-even annual benefit $66.0k. Assume benefits net of marginal spread/impact/fees or review labor as applicable; budget includes build, data and upkeep. No measured return or capacity; overlapping benefits cannot be summed.

## Publication contribution
flow-neutral return attribution for lending pools; academic originality unproven. Archive distinction: reinvestment runoff/downgrade: owner-level unit pricing not asset liquidation.

## Evidence
1. Public first: https://www.sec.gov/data-research/sec-markets-data/form-n-port-data-sets — Public fund holdings provide reinvestment context, not owner unit ledgers. Page located 2026-12-25; historical data and redistribution terms not audited.
2. Licensed if necessary: licensed underlying asset prices; access, price and usage rights unconfirmed, do not download without approval.
3. Permissioned only: approved unit registry, pool contracts and cash flows; no such records included in this public package. Synthetic fixtures precede any access.
