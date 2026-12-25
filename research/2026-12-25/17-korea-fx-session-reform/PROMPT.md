# 17 — Korean won 24-hour session price discovery

Category: B — Domestic/global quant | Geography: Korea FX

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Reusable prompt (parameters: AS_OF_UTC, MANIFEST, UNIVERSE, TRAIN_END, HOLDOUT_START, BUDGET, SEED):

Research Korean won 24-hour session price discovery in Korea FX. Use only MANIFEST rows available by AS_OF_UTC and explicitly authorized for this study. Specify delta p_on,t=alpha(p_off,t-1-p_on,t-1-basis_t)+sum beta_k delta p_t-k+e; p synchronized log spot-equivalent quotes, basis adjusts NDF maturity/carry; only executable overlapping sessions; no cross-venue parity assumption.. Build fixed local-session hedge timing before session-specific error-correction model; test holiday session, zero depth, noncomparable NDF maturity; treat asynchronous stale quotes, future session returns, simultaneous reforms as an explicit threat. Decision clock: timestamp by receipt, decide at pre-specified overlapping windows; regime dates frozen. Report 10% lower out-of-sample hedge slippage RMSE at comparable fill and size; placebo reform dates, uncertainty, hard violations, evidence URLs and source versions. For missing history, output BLOCKED rather than invent data. Use $100m annual hedge turnover × 10 bp assumed net only as a hypothetical benefit driver. No trading, deployment, legal certification or redistribution. Return JSON fields hypothesis, data_status, split_hash, baseline_metric, candidate_metric, constraints, evidence, stop_go, blockers, scenario_economics.
