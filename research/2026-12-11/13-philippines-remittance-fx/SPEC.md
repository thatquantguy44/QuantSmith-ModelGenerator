# SPEC — Philippines Remittance Origin Mix and PHP Risk
ID QMG-20261211-13; B — Domestic/global quant; Philippines and major remittance-origin economies; status draft.
## Decision and falsification
Headline USD remittance growth mixes source-country currency valuation, seasonal transfers and real income.
H1: Origin-weighted, lag-safe remittance innovations improve next-month PHP realized-volatility forecasts 10% over FX and seasonality.
H0: AR seasonal PHP volatility is not materially worse at comparable opportunity, cost and risk.
## Mathematical contract
z_t=Σ_c w_{c,t−1}[Δlog R_{c,t}−season_c−Δlog FX_c]; R USD remittance, FX_c USD per source currency, w trailing available share; treat as proxy not exact origin conversion.
## Inputs and clocks
country/source × reference month: BSP USD remittances, published time, source exchange rates, local FX. At observed public monthly release, forecast following 30 days; not the reference month. Record observed_at, published_at, available_at, effective_at, source_id, version and license class; available_at must be no earlier than lawful actual receipt. Preserve missingness and corrections.
## Requirements and acceptance
- REQ-001: establish input grain, units and clock; AC-001 rejects future and invalid records.
- REQ-002: implement AR seasonal PHP volatility; AC-002 independent synthetic comparator with exact units and costs.
- REQ-003: implement Origin-weighted distributed lag; AC-003 compares on matched holdout with preregistered scope.
- REQ-004: AC-004 Volatility MAE, calibration and FX hedge RMSE; ≥10% error reduction and stable sign on held-out regimes.
- NFR-001: AC-005 reproducible configuration, event lineage and independent validation; fail closed on unknown permissions.
## Risks
Reported sending countries may be intermediary banks; USD denomination need not equal source currency; apply zero/missing handling.
## Economics
Illustrative only: total 24-month project cost $125k (engineering, data, maintenance); annual benefit after incremental execution/operating frictions $90k after 6 months. Lever: $50m eligible hedge exposure × 18bp assumed net annual benefit = $90k/year. Base ROI 8.0%, 50% benefit ROI -46.0%, zero benefit −100%; break-even annual benefit $83.3k. These inputs are scenarios, not observed economics; validate adoption, capacity and overlap before funding.
No execution, legal/tax determination or financial performance claim.
