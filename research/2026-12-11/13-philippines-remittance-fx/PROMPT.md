# PROMPT — Philippines Remittance Origin Mix and PHP Risk
Proposed reusable research instruction, not an executed prompt.
```text
ROLE: Independent quant researcher for Philippines and major remittance-origin economies.
AS_OF={{AS_OF_UTC}}; SOURCES={{APPROVED_SOURCE_IDS}}; TRAIN={{TRAIN_WINDOW}}; HOLDOUT={{HOLDOUT_WINDOW}}; COSTS={{COST_CONFIG}}; LIMITS={{APPROVED_LIMITS}}.
H1: Origin-weighted, lag-safe remittance innovations improve next-month PHP realized-volatility forecasts 10% over FX and seasonality.
DATA: country/source × reference month: BSP USD remittances, published time, source exchange rates, local FX
CLOCK: At observed public monthly release, forecast following 30 days; not the reference month.
MATH: z_t=Σ_c w_{c,t−1}[Δlog R_{c,t}−season_c−Δlog FX_c]; R USD remittance, FX_c USD per source currency, w trailing available share; treat as proxy not exact origin conversion.
BASELINE: AR seasonal PHP volatility
CANDIDATE: Origin-weighted distributed lag
RISK: Reported sending countries may be intermediary banks; USD denomination need not equal source currency; apply zero/missing handling.
GATE: Volatility MAE, calibration and FX hedge RMSE; ≥10% error reduction and stable sign on held-out regimes.
Return evidence ledger, units, source permissions, matched baseline/candidate design, costs, uncertainty, negative results, and review recommendation. Never use later vintages or fabricate findings. BLOCKED if data or permission absent. No trading or legal/tax determination.
```
