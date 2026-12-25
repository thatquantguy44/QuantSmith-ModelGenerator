# 19 — Norway petroleum fiscal FX conversion and NOK hedging

Category: B — Domestic/global quant | Geography: Norway FX/global macro

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Reusable prompt (parameters: AS_OF_UTC, MANIFEST, UNIVERSE, TRAIN_END, HOLDOUT_START, BUDGET, SEED):

Research Norway petroleum fiscal FX conversion and NOK hedging in Norway FX/global macro. Use only MANIFEST rows available by AS_OF_UTC and explicitly authorized for this study. Specify r_NOK,t+h=alpha+beta (F_t-E_{t-1}F_t)/ADV_t+gamma X_t+e; F signed announced daily conversion, ADV matched market turnover or omit normalization, X oil, rates, broad USD; use actual quote times.. Build oil/rates/FX autoregression before announcement surprise regression; test unchanged announcement; month-end holiday; negative amount; treat using next-month announcement early, sign inversion, inferred actual intraday order timing as an explicit threat. Decision clock: at 10:00 Oslo last business day announcement or later; next eligible execution window. Report 10% lower next-week hedge RMSE net spread; no attribution to intervention without identification, uncertainty, hard violations, evidence URLs and source versions. For missing history, output BLOCKED rather than invent data. Use $100m annual hedge turnover × 7 bp net only as a hypothetical benefit driver. No trading, deployment, legal certification or redistribution. Return JSON fields hypothesis, data_status, split_hash, baseline_metric, candidate_metric, constraints, evidence, stop_go, blockers, scenario_economics.
