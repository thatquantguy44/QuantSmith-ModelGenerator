# 02 — TIPS collateral index-ratio convention replay

Category: A — Securities finance | Geography: US Treasury collateral

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Reusable prompt (parameters: AS_OF_UTC, MANIFEST, UNIVERSE, TRAIN_END, HOLDOUT_START, BUDGET, SEED):

Research TIPS collateral index-ratio convention replay in US Treasury collateral. Use only MANIFEST rows available by AS_OF_UTC and explicitly authorized for this study. Specify V=q I (P+AI)/100 × (1-h); q original par, I published index ratio, P and AI unadjusted price and accrual per 100, h approved haircut. Reject adjusted inputs or unsupported convention; sum V>=required coverage.. Build nominal face value mark before typed decimal TIPS valuation adapter; test I=1.25 and adjusted price input; deflation ratio below 1; treat retroactive ratios, price already adjusted, maturity floor incorrectly applied before redemption as an explicit threat. Decision clock: before margin calculation; known future ratio only if already published. Report 100% seeded ratio errors; 25% fewer adjudicated false alerts; cent reconciliation, uncertainty, hard violations, evidence URLs and source versions. For missing history, output BLOCKED rather than invent data. Use 800 avoided reviews × $150 net only as a hypothetical benefit driver. No trading, deployment, legal certification or redistribution. Return JSON fields hypothesis, data_status, split_hash, baseline_metric, candidate_metric, constraints, evidence, stop_go, blockers, scenario_economics.
