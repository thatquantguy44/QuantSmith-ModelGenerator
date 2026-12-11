# SPEC — Official Gold Reserve Quantity versus Valuation Factor
ID QMG-20261211-18; B — Domestic/global quant; Global gold, real rates and reserve holders; status draft.
## Decision and falsification
Rising dollar value of official gold may reflect price appreciation instead of net purchases.
H1: Quantity-adjusted reported reserve changes improve monthly gold return forecast or risk score 5% over real yields and USD alone; reject tradability without cost evidence.
H0: Real yield and USD monthly regression is not materially worse at comparable opportunity, cost and risk.
## Mathematical contract
ΔV=P_0ΔQ+Q_0ΔP+ΔQΔP; V USD, P USD per ounce, Q monetary gold ounces; if Q derived, flag valuation basis and breaks.
## Inputs and clocks
country × reserve reporting period: gold quantity/value, publication date, gold spot, real rates, coverage. After each country's actual release; asynchronous countries not backfilled before publication. Record observed_at, published_at, available_at, effective_at, source_id, version and license class; available_at must be no earlier than lawful actual receipt. Preserve missingness and corrections.
## Requirements and acceptance
- REQ-001: establish input grain, units and clock; AC-001 rejects future and invalid records.
- REQ-002: implement Real yield and USD monthly regression; AC-002 independent synthetic comparator with exact units and costs.
- REQ-003: implement Quantity/valuation decomposition with lag-safe panel; AC-003 compares on matched holdout with preregistered scope.
- REQ-004: AC-004 Out-of-sample RMSE, calibration, net-cost simulation; ≥5% RMSE improvement; publication-delay placebo.
- NFR-001: AC-005 reproducible configuration, event lineage and independent validation; fail closed on unknown permissions.
## Risks
Valuation methods differ, swaps and reclassification, missing official reporters; changes not necessarily market purchases.
## Economics
Illustrative only: total 24-month project cost $125k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $80k after 6 months. Lever: $50m illustrative exposure × 16bp annual net research/hedge value = $80k/year. Base ROI -4.0%, 50% benefit ROI -52.0%, zero benefit −100%; break-even annual benefit $83.3k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.
No execution, legal/tax determination or financial performance claim.
