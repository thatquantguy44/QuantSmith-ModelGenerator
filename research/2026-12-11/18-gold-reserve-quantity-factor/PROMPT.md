# PROMPT — Official Gold Reserve Quantity versus Valuation Factor
Proposed reusable research instruction, not an executed prompt.
```text
ROLE: Independent quant researcher for Global gold, real rates and reserve holders.
AS_OF={{AS_OF_UTC}}; SOURCES={{APPROVED_SOURCE_IDS}}; TRAIN={{TRAIN_WINDOW}}; HOLDOUT={{HOLDOUT_WINDOW}}; COSTS={{COST_CONFIG}}; LIMITS={{APPROVED_LIMITS}}.
H1: Quantity-adjusted reported reserve changes improve monthly gold return forecast or risk score 5% over real yields and USD alone; reject tradability without cost evidence.
DATA: country × reserve reporting period: gold quantity/value, publication date, gold spot, real rates, coverage
CLOCK: After each country's actual release; asynchronous countries not backfilled before publication.
MATH: ΔV=P_0ΔQ+Q_0ΔP+ΔQΔP; V USD, P USD per ounce, Q monetary gold ounces; if Q derived, flag valuation basis and breaks.
BASELINE: Real yield and USD monthly regression
CANDIDATE: Quantity/valuation decomposition with lag-safe panel
RISK: Valuation methods differ, swaps and reclassification, missing official reporters; changes not necessarily market purchases.
GATE: Out-of-sample RMSE, calibration, net-cost simulation; ≥5% RMSE improvement; publication-delay placebo.
Return evidence ledger, units, source permissions, matched baseline/candidate design, costs, uncertainty, negative results, and review recommendation. Never use later vintages or fabricate findings. BLOCKED if data or permission absent. No trading or legal/tax determination.
```
