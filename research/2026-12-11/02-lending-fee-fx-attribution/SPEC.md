# SPEC — Securities-Lending Fee Currency Translation Attribution
ID QMG-20261211-02; A — Securities finance; USD/EUR/GBP/JPY global stock loan; status draft.
## Decision and falsification
Reporting-currency revenue changes blend local fee economics, price movements and currency conversion.
H1: Exact translation attribution reduces unexplained P&L residual by 90% and flags FX-vintage errors before desk performance attribution.
H0: Compare USD revenue day-over-day is not materially worse at comparable opportunity, cost and risk.
## Mathematical contract
Δ(FX×L)=FX_0ΔL+L_0ΔFX+ΔFXΔL; L local fee accrual, FX reporting currency per local unit; contributions sum exactly to total.
## Inputs and clocks
loan × currency × day: local accrual, reporting FX source, conversion policy, booking and corrections. At daily reporting cut use only rates actually published/approved; later FX fixes create new snapshots. Record observed_at, published_at, available_at, effective_at, source_id, version and license class; available_at must be no earlier than lawful actual receipt. Preserve missingness and corrections.
## Requirements and acceptance
- REQ-001: establish input grain, units and clock; AC-001 rejects future and invalid records.
- REQ-002: implement Compare USD revenue day-over-day; AC-002 independent synthetic comparator with exact units and costs.
- REQ-003: implement Decimal exact decomposition with separately reported interaction; AC-003 compares on matched holdout with preregistered scope.
- REQ-004: AC-004 Residual dollars and exception precision; ≥90% residual reduction, exact synthetic identity to cent.
- NFR-001: AC-005 reproducible configuration, event lineage and independent validation; fail closed on unknown permissions.
## Risks
Inverse currency quote, mismatched timezone, rounded values, holiday carry; ECB reference is not a fill.
## Economics
Illustrative only: total 24-month project cost $90k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $120k after 3 months. Lever: 1,200 annual investigations × $100 net avoidable effort = $120k/year. Base ROI 133.3%, 50% benefit ROI 16.7%, zero benefit −100%; break-even annual benefit $51.4k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.
No execution, legal/tax determination or financial performance claim.
