# 14 — Singapore REIT lease-expiry rental reversion

Category: B — Domestic/global quant | Geography: Singapore real estate equities

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Reusable prompt (parameters: AS_OF_UTC, MANIFEST, UNIVERSE, TRAIN_END, HOLDOUT_START, BUDGET, SEED):

Research Singapore REIT lease-expiry rental reversion in Singapore real estate equities. Use only MANIFEST rows available by AS_OF_UTC and explicitly authorized for this study. Specify Delta NOI=sum_b A_b p_b (r_new,b-r_old,b)(1-d_b) - incentives - incremental expenses; A expiring area, p renewal/reletting probability, d downtime fraction, r annual rent per area; 0<=p,d<=1.. Build lagged NOI and current occupancy before lease-cohort cash-flow bridge; test zero expiry despite higher spot rents; vacancy and incentives; treat weighted-average lease expiry not actual schedule, hindsight rent, disposed properties as an explicit threat. Decision clock: after issuer announcement; next four quarters forecast. Report 10% lower next-year NOI MAE; >=98% evidence mapping precision, uncertainty, hard violations, evidence URLs and source versions. For missing history, output BLOCKED rather than invent data. Use $200m monitored REIT exposure × 5 bp assumed net only as a hypothetical benefit driver. No trading, deployment, legal certification or redistribution. Return JSON fields hypothesis, data_status, split_hash, baseline_metric, candidate_metric, constraints, evidence, stop_go, blockers, scenario_economics.
