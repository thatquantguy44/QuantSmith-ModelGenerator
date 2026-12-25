# 13 — Brazil Pix payment substitution and bank fee income

Category: B — Domestic/global quant | Geography: Brazil financial equities

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Reusable prompt (parameters: AS_OF_UTC, MANIFEST, UNIVERSE, TRAIN_END, HOLDOUT_START, BUDGET, SEED):

Research Brazil Pix payment substitution and bank fee income in Brazil financial equities. Use only MANIFEST rows available by AS_OF_UTC and explicitly authorized for this study. Specify fee_it=alpha_i+beta exposure_i0*PixShare_t+gamma X_it+e; exposure fixed pre-period, PixShare comparable transaction share, X rate, activity and bank mix; fees normalized by active customers where disclosed.. Build lagged fee growth and economic activity before fixed-effects exposure panel; test Pix increases while total payments grow; unknown bank exposure; treat national totals assigned to firms, missing baseline payment categories, survivorship as an explicit threat. Decision clock: monthly/quarterly after actual release, predict next-quarter comparable fee income. Report 10% lower fee-income MAE; causal language only with credible exogeneity and placebo tests, uncertainty, hard violations, evidence URLs and source versions. For missing history, output BLOCKED rather than invent data. Use $150m monitored bank equity exposure × 6 bp assumed net only as a hypothetical benefit driver. No trading, deployment, legal certification or redistribution. Return JSON fields hypothesis, data_status, split_hash, baseline_metric, candidate_metric, constraints, evidence, stop_go, blockers, scenario_economics.
