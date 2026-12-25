# 11 — Corporate interest-rate swap-adjusted debt exposure

Category: B — Domestic/global quant | Geography: US equities and credit

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Priority: 97/100 (editorial assessment of decision relevance, tractability and distinctness). Difficulty: medium; production feasibility conditional on evidence, synthetic prototype feasible.

## Problem and value
Reported floating debt share can misstate economic rate exposure when swaps convert fixed to floating or vice versa.

## Falsifiable hypothesis
Candidate exceeds baseline under the following preregistered gate: 10% lower next-quarter interest-expense MAE; >=98% evidence precision. Null: no improvement or hard constraint breach.

## Mathematical design
E_b=D_float,b+S_receive_fixed,b-S_pay_fixed,b; D and S are compatible benchmark reset notionals in bucket b; sign convention verified, no double count; scenario interest change=sum E_b delta r_b yearfraction.

## Methods
Baseline: reported floating debt share. Candidate: evidence-backed reset-bucket bridge plus panel regression. Advanced: partial identification of missing swap schedules and scenario cash-flow model.

## Data and timing
debt and swap footnotes, benchmark, maturities, notional, cash interest expense, filing accession. Decision: after filing dissemination; next quarter forecast. Principal risk: notional mistaken for fair value, hedges expire, current restated filings.

## Economics
Illustrative only: 24-month all-in project budget $115k; annual benefit $125k, driven by $250m monitored exposure × 5 bp assumed annual net; delay 4 months. Net undiscounted ROI = (annual benefit × (24-delay)/12 − budget)/budget = 81.2%. At 50% realization: -9.4%; zero benefit: −100%; break-even annual benefit $69.0k. Assume benefits net of marginal spread/impact/fees or review labor as applicable; budget includes build, data and upkeep. No measured return or capacity; overlapping benefits cannot be summed.

## Publication contribution
measurement of effective corporate floating-rate exposure; academic originality unproven. Archive distinction: covered bond refinancing and pension sensitivity: nonfinancial corporate swap-adjusted debt.

## Evidence
1. Public first: https://www.sec.gov/search-filings/edgar-application-programming-interfaces — EDGAR provides filings and XBRL, but derivative footnotes require evidence extraction. Page located 2026-12-25; historical data and redistribution terms not audited.
2. Licensed if necessary: licensed rates, issuer credit prices and historical financials; access, price and usage rights unconfirmed, do not download without approval.
3. Permissioned only: approved analyst labels; synthetic exposures; no such records included in this public package. Synthetic fixtures precede any access.
