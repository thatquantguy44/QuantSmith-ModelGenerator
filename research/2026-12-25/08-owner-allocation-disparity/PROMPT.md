# 08 — Beneficial-owner lending allocation disparity audit

Category: A — Securities finance | Geography: US/global agency lending

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Reusable prompt (parameters: AS_OF_UTC, MANIFEST, UNIVERSE, TRAIN_END, HOLDOUT_START, BUDGET, SEED):

Research Beneficial-owner lending allocation disparity audit in US/global agency lending. Use only MANIFEST rows available by AS_OF_UTC and explicitly authorized for this study. Specify min_x sum_i |x_i/T_i - a_i| subject sum x=D, 0<=x_i<=available_i, mandate and indivisible lot constraints; T eligible opportunity size, a approved allocation target, D eligible demand; omit zero denominators.. Build approved FIFO or current documented rule before constrained allocation disparity audit; test owner ineligible despite supply; ties; odd lots; treat conditioning on winners only, owner-specific rights omitted, ex post eligibility as an explicit threat. Decision clock: before award; replay eligibility and opportunity at decision. Report 20% lower unexplained allocation disparity without reducing net contribution >2%; zero mandate violations, uncertainty, hard violations, evidence URLs and source versions. For missing history, output BLOCKED rather than invent data. Use 800 avoided disputes × $100 net only as a hypothetical benefit driver. No trading, deployment, legal certification or redistribution. Return JSON fields hypothesis, data_status, split_hash, baseline_metric, candidate_metric, constraints, evidence, stop_go, blockers, scenario_economics.
