---
name: exclusive-lending-mandate-bid
description: "Research procedure for Exclusive Securities-Lending Mandate Bid Valuation"
---
# SKILL — Exclusive Securities-Lending Mandate Bid Valuation
A — Securities finance | US and European fund lending | ID 09
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

Trigger: Estimate risk-adjusted maximum bid for a defined exclusive mandate.
1. Confirm hypothesis and authorized clock/fields: public fund reports, mandate terms, historical loan opportunity and revenue, guarantee/fees; bid clock prior to award..
2. Register sources and units; build fixture zero eligible demand; owner recall stress.
3. Calculate max_b p_win(b)·(E[R−K−b | win,b]−λES_95(b+K−R | win,b)); R/K/b=USD revenue, operating cost, guaranteed bid; p_win is bounded award probability estimated only from approved bid outcomes, not assumed known. Include no-bid with value zero; owner restrictions hard constraints; 0≤b≤risk budget. If competition is unidentified, report break-even bid bounds rather than an optimal bid.
4. Reproduce trailing average revenue less flat buffer; implement hierarchical cash-flow simulation; ablate distributionally robust bid cap under demand and recall shocks.
5. Evaluate ≥10% reduction in loss-making simulated awards; participation within 5pp; stress selection of won mandates and unknown competing bids; report negative/inconclusive results.
6. Produce manifest, claims, metrics and HANDOFF. If data absent, BLOCKED, not invented. Reusable units/temporal and evaluation modules; no executable skill currently installed.
