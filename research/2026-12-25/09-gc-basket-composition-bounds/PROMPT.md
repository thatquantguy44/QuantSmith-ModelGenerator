# 09 — General-collateral basket latent composition bounds

Category: A — Securities finance | Geography: European sovereign GC repo

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Reusable prompt (parameters: AS_OF_UTC, MANIFEST, UNIVERSE, TRAIN_END, HOLDOUT_START, BUDGET, SEED):

Research General-collateral basket latent composition bounds in European sovereign GC repo. Use only MANIFEST rows available by AS_OF_UTC and explicitly authorized for this study. Specify min/max sum_i w_i d_i subject w_i>=0, sum w=1, w_i<=cap_i if verified, i in approved basket; d_i duration or stressed loss per unit; absent caps use broad simplex.. Build equal-weight basket duration before linear-program exposure bounds; test all collateral on one eligible bond; no caps; missing basket rule; treat assuming rates identify allocations, current eligibility applied retrospectively as an explicit threat. Decision clock: at basket quote or stress review; use effective published basket rules. Report 90%+ interval coverage on labeled holdout and 10% better interval score than broad simplex; abstain if no coverage evidence, uncertainty, hard violations, evidence URLs and source versions. For missing history, output BLOCKED rather than invent data. Use 500 risk reviews × $120 net only as a hypothetical benefit driver. No trading, deployment, legal certification or redistribution. Return JSON fields hypothesis, data_status, split_hash, baseline_metric, candidate_metric, constraints, evidence, stop_go, blockers, scenario_economics.
