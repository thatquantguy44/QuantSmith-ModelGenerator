# 17 — Korean won 24-hour session price discovery

Category: B — Domestic/global quant | Geography: Korea FX

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Priority: 96/100 (editorial assessment of decision relevance, tractability and distinctness). Difficulty: high; production feasibility conditional on evidence, synthetic prototype feasible.

## Problem and value
Extended onshore hours can alter offshore/onshore price leadership; estimate whether hedge timing changes improve execution.

## Falsifiable hypothesis
Candidate exceeds baseline under the following preregistered gate: 10% lower out-of-sample hedge slippage RMSE at comparable fill and size; placebo reform dates. Null: no improvement or hard constraint breach.

## Mathematical design
delta p_on,t=alpha(p_off,t-1-p_on,t-1-basis_t)+sum beta_k delta p_t-k+e; p synchronized log spot-equivalent quotes, basis adjusts NDF maturity/carry; only executable overlapping sessions; no cross-venue parity assumption.

## Methods
Baseline: fixed local-session hedge timing. Candidate: session-specific error-correction model. Advanced: regime-switching price discovery with matched control currencies.

## Data and timing
BOK reform notices, synchronized spot/NDF quotes and fees, calendar, macro releases. Decision: timestamp by receipt, decide at pre-specified overlapping windows; regime dates frozen. Principal risk: asynchronous stale quotes, future session returns, simultaneous reforms.

## Economics
Illustrative only: 24-month all-in project budget $150k; annual benefit $100k, driven by $100m annual hedge turnover × 10 bp assumed net; delay 6 months. Net undiscounted ROI = (annual benefit × (24-delay)/12 − budget)/budget = 0.0%. At 50% realization: -50.0%; zero benefit: −100%; break-even annual benefit $100.0k. Assume benefits net of marginal spread/impact/fees or review labor as applicable; budget includes build, data and upkeep. No measured return or capacity; overlapping benefits cannot be summed.

## Publication contribution
market access reform and FX price discovery; academic originality unproven. Archive distinction: RMB fixing: trading-hours structural intervention, not daily fixing.

## Evidence
1. Public first: https://www.bok.or.kr/portal/bbs/B0000156/view.do?menuNo=200067&nttId=11064613 — BOK September 2026 report describes 24-hour weekday trading from July 6, 2026, subject to exceptions. Page located 2026-12-25; historical data and redistribution terms not audited.
   Additional background: https://english.mofe.go.kr/pc/selectTbPressCenterDtl.do?boardCd=N0001&seq=5892 — methodology/background only, not evidence of efficacy.
2. Licensed if necessary: licensed time-stamped onshore and offshore quotes; access, price and usage rights unconfirmed, do not download without approval.
3. Permissioned only: approved executable hedge records; no such records included in this public package. Synthetic fixtures precede any access.
