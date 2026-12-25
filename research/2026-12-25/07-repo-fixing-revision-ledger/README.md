# 07 — Repo benchmark same-day revision reconciliation

Category: A — Securities finance | Geography: US floating repo

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Priority: 90/100 (editorial assessment of decision relevance, tractability and distinctness). Difficulty: low-medium; production feasibility conditional on evidence, synthetic prototype feasible.

## Problem and value
A first-published fixing can differ from an authorized revised fixing; avoid inappropriate retroactive billing or premature repricing.

## Falsifiable hypothesis
Candidate exceeds baseline under the following preregistered gate: 100% seeded prohibited revisions detected; 20% lower verified adjustment costs. Null: no improvement or hard constraint breach.

## Mathematical design
Delta A=sum_d N_d alpha_d (r_final,d-r_used,d) 1{contract permits revision}; N principal, alpha year fraction, r versioned rate; final selection follows contract and timestamp, not always latest.

## Methods
Baseline: overwrite fixing with latest observation. Candidate: bitemporal decimal rate revision ledger. Advanced: versioned policy automaton with independent replay.

## Data and timing
initial/revised benchmark timestamps, contract fixing policy, principal and accrual days. Decision: first publication then authorized revision window; replay as-of invoice cutoff. Principal risk: final-vintage overwrite, missing original snapshots, revisions after invoice lock.

## Economics
Illustrative only: 24-month all-in project budget $85k; annual benefit $75k, driven by 600 avoided adjustments × $125 net; delay 3 months. Net undiscounted ROI = (annual benefit × (24-delay)/12 − budget)/budget = 54.4%. At 50% realization: -22.8%; zero benefit: −100%; break-even annual benefit $48.6k. Assume benefits net of marginal spread/impact/fees or review labor as applicable; budget includes build, data and upkeep. No measured return or capacity; overlapping benefits cannot be summed.

## Publication contribution
benchmark revision governance and temporal accounting; academic originality unproven. Archive distinction: benchmark outage and fee amendments: published fixing revisions, not missing rates or negotiated fees.

## Evidence
1. Public first: https://www.newyorkfed.org/markets/reference-rates/additional-information-about-reference-rates — New York Fed publishes reference-rate publication and revision policies; historic first-vintage retention needs verification. Page located 2026-12-25; historical data and redistribution terms not audited.
2. Licensed if necessary: licensed archived first-release benchmark snapshots; access, price and usage rights unconfirmed, do not download without approval.
3. Permissioned only: approved fixing clauses and invoice records; no such records included in this public package. Synthetic fixtures precede any access.
