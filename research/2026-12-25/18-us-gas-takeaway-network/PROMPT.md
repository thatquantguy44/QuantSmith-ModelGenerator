# 18 — US gas takeaway network binding capacity

Category: B — Domestic/global quant | Geography: US commodities

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Reusable prompt (parameters: AS_OF_UTC, MANIFEST, UNIVERSE, TRAIN_END, HOLDOUT_START, BUDGET, SEED):

Research US gas takeaway network binding capacity in US commodities. Use only MANIFEST rows available by AS_OF_UTC and explicitly authorized for this study. Specify min_f sum_e c_e f_e + sum_n p_n u_n; flow conservation A f+s+u=d, 0<=f_e<=K_e effective capacity, u>=0 unmet demand; dual node price gap proxy, not executable quote.. Build production and seasonal price history before min-cost network flow plus residual regression; test announced but not commissioned segment; outage; disconnected node; treat future project status, double-counted parallel segments, contractual capacity unknown as an explicit threat. Decision clock: daily/weekly after published operational status; forecast next-week Waha basis. Report 10% lower basis MAE; mass balance and capacity constraints always pass, uncertainty, hard violations, evidence URLs and source versions. For missing history, output BLOCKED rather than invent data. Use $200m equivalent monitored commodity exposure × 4 bp net only as a hypothetical benefit driver. No trading, deployment, legal certification or redistribution. Return JSON fields hypothesis, data_status, split_hash, baseline_metric, candidate_metric, constraints, evidence, stop_go, blockers, scenario_economics.
