# 06 — Callable bond collateral early-redemption risk

Category: A — Securities finance | Geography: US/Asian corporate repo collateral

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Reusable prompt (parameters: AS_OF_UTC, MANIFEST, UNIVERSE, TRAIN_END, HOLDOUT_START, BUDGET, SEED):

Research Callable bond collateral early-redemption risk in US/Asian corporate repo collateral. Use only MANIFEST rows available by AS_OF_UTC and explicitly authorized for this study. Specify min_x sum_s p_s [k_s x_s + penalty max(0,R-V_s)] + carry(x); V_s surviving eligible collateral after scenario call, R coverage, x authorized replacement schedule; never count unconfirmed cash as collateral.. Build final maturity only before discrete-time call hazard plus scenario buffer; test callable but not called; notice cancelled; ineligible cash; treat using actual call date early, survivor-only bond master, confusion of notice and redemption as an explicit threat. Decision clock: daily before collateral decision; confirmed calls only after notice. Report 10% lower simulated coverage-shortfall expected shortfall at equal carry; no seeded breaches, uncertainty, hard violations, evidence URLs and source versions. For missing history, output BLOCKED rather than invent data. Use $400m eligible callable collateral × 2 bp assumed net only as a hypothetical benefit driver. No trading, deployment, legal certification or redistribution. Return JSON fields hypothesis, data_status, split_hash, baseline_metric, candidate_metric, constraints, evidence, stop_go, blockers, scenario_economics.
