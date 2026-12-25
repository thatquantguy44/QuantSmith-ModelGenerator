# 04 — Repo end-date alignment netting value

Category: A — Securities finance | Geography: US cleared Treasury repo

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Reusable prompt (parameters: AS_OF_UTC, MANIFEST, UNIVERSE, TRAIN_END, HOLDOUT_START, BUDGET, SEED):

Research Repo end-date alignment netting value in US cleared Treasury repo. Use only MANIFEST rows available by AS_OF_UTC and explicitly authorized for this study. Specify min_x sum_j c_j x_j + k sum_d |b_d+sum_j a_dj x_j|; x_j binary quote selection, sum x=1, a signed par by settlement date and security, b existing eligible net obligations, k movement cost; enforce cash ladder, legal netting sets and approved tenor.. Build lowest all-in quote without movement cost before mixed-integer date-specific netting objective; test opposite legs on different dates cannot net; no feasible alternative; treat future trades, assumed clearing acceptance, mismatched CUSIPs as an explicit threat. Decision clock: at quote selection before execution; only accepted existing legs. Report 5% lower modeled all-in costs with zero hard violations; match independent CCP obligation replay, uncertainty, hard violations, evidence URLs and source versions. For missing history, output BLOCKED rather than invent data. Use $500m eligible average notional × 2 bp annual net only as a hypothetical benefit driver. No trading, deployment, legal certification or redistribution. Return JSON fields hypothesis, data_status, split_hash, baseline_metric, candidate_metric, constraints, evidence, stop_go, blockers, scenario_economics.
