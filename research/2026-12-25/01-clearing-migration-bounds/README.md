# 01 — Cleared repo adoption versus genuine migration

Category: A — Securities finance | Geography: US Treasury repo

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Priority: 96/100 (editorial assessment of decision relevance, tractability and distinctness). Difficulty: medium; production feasibility conditional on evidence, synthetic prototype feasible.

## Problem and value
Gross cleared turnover growth can reflect new volume rather than bilateral migration; size capacity planning without asserting causal migration.

## Falsifiable hypothesis
Candidate exceeds baseline under the following preregistered gate: 10% lower next-month share MAE; 90% synthetic migration-bound coverage; do not identify participants. Null: no improvement or hard constraint breach.

## Mathematical design
M in [max(0,C1-C0-G), min(C1,U0)] under no cleared exits, where C is comparable cleared turnover, U0 initial uncleared turnover, G upper bound on new cleared flow; relax no-exit assumption in sensitivity.

## Methods
Baseline: trailing cleared share. Candidate: interval accounting + constrained panel. Advanced: optimal transport bounds with entry/exit scenarios.

## Data and timing
ISDA-Actrix monthly cleared ADV; harmonized OFR total and uncleared turnover, venue coverage and counting basis. Decision: monthly after actual report publication; predict next-month cleared share. Principal risk: double-counted matched legs; inconsistent ADV denominators; unknown entry.

## Economics
Illustrative only: 24-month all-in project budget $115k; annual benefit $100k, driven by 1000 annual capacity reviews × $100 net; delay 5 months. Net undiscounted ROI = (annual benefit × (24-delay)/12 − budget)/budget = 37.7%. At 50% realization: -31.2%; zero benefit: −100%; break-even annual benefit $72.6k. Assume benefits net of marginal spread/impact/fees or review labor as applicable; budget includes build, data and upkeep. No measured return or capacity; overlapping benefits cannot be summed.

## Publication contribution
partial identification of market structure; academic originality unproven. Archive distinction: repo fragmentation and SOFR mix: target migration bounds, not rates.

## Evidence
1. Public first: https://www.isda.org/2026/12/24/isda-actrix-us-treasury-repo-market-clearing-indicators-november-2026/ — Monthly reported cleared ADV $8.4tn and sponsored $2.6tn in November; aggregates do not identify migrating trades. Page located 2026-12-25; historical data and redistribution terms not audited.
   Additional background: https://academic.oup.com/rfs/advance-article-abstract/doi/10.1093/rfs/hhag099/9116174 — methodology/background only, not evidence of efficacy.
2. Licensed if necessary: licensed harmonized venue history; access, price and usage rights unconfirmed, do not download without approval.
3. Permissioned only: approved anonymized venue transition labels; no such records included in this public package. Synthetic fixtures precede any access.
