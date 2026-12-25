# 12 — UK RPI reform liability hedge basis

Category: B — Domestic/global quant | Geography: UK rates and inflation derivatives

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Reusable prompt (parameters: AS_OF_UTC, MANIFEST, UNIVERSE, TRAIN_END, HOLDOUT_START, BUDGET, SEED):

Research UK RPI reform liability hedge basis in UK rates and inflation derivatives. Use only MANIFEST rows available by AS_OF_UTC and explicitly authorized for this study. Specify min_w sum_s p_s(L_s-H_s w)^2+sum c_j|w_j|; L liability cash flow under clause-specific inflation paths, H gilt/swap payoff matrix, w positions; duration, collateral and approved gross limits.. Build single RPI duration hedge before scenario cash-flow matched quadratic optimizer; test 8-month vs 3-month lag; CPI-linked liability; reform scenario shift; treat known future realized RPI, mixing lag conventions, liability caps/floors omitted as an explicit threat. Decision clock: after policy releases, monthly before hedge rebalance; only then-known reform assumptions. Report 10% lower scenario hedge RMSE at same cost and liquidity; stress across reform basis paths, uncertainty, hard violations, evidence URLs and source versions. For missing history, output BLOCKED rather than invent data. Use $300m eligible hedge exposure × 3 bp assumed net only as a hypothetical benefit driver. No trading, deployment, legal certification or redistribution. Return JSON fields hypothesis, data_status, split_hash, baseline_metric, candidate_metric, constraints, evidence, stop_go, blockers, scenario_economics.
