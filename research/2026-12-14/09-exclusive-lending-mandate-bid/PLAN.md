# PLAN — Exclusive Securities-Lending Mandate Bid Valuation
A — Securities finance | US and European fund lending | ID 09
**Design only. Implementation and empirical evaluation BLOCKED pending data access and review.**

## Architecture
Source adapter → immutable source/event ledger → as-of view → typed exclusive_lending_mandate_bid features → baseline → candidate → paired holdout → economics and evidence review.
Inputs: public fund reports, mandate terms, historical loan opportunity and revenue, guarantee/fees; bid clock prior to award.
Define exact field units and join keys before coding. Missingness is not zero; late corrections retained as new vintages. Public proxy does not establish granular access.
## Model choices
Baseline trailing average revenue less flat buffer; candidate hierarchical cash-flow simulation; advanced distributionally robust bid cap under demand and recall shocks. Compare same decision universe, costs and constraints. max_b p_win(b)·(E[R−K−b | win,b]−λES_95(b+K−R | win,b)); R/K/b=USD revenue, operating cost, guaranteed bid; p_win is bounded award probability estimated only from approved bid outcomes, not assumed known. Include no-bid with value zero; owner restrictions hard constraints; 0≤b≤risk budget. If competition is unidentified, report break-even bid bounds rather than an optimal bid.
## Controls
Stress selection of won mandates and unknown competing bids. Fixture: zero eligible demand; owner recall stress. REQ-01→T01/T02, REQ-02→T03, REQ-03→T04, REQ-04→T05, NFR→T02/T06. No live execution. high/medium.
