# 11 — Corporate interest-rate swap-adjusted debt exposure

Category: B — Domestic/global quant | Geography: US equities and credit

Status: research design only; executable implementation and empirical validation **BLOCKED** pending rights, vintage and label checks.

Reusable prompt (parameters: AS_OF_UTC, MANIFEST, UNIVERSE, TRAIN_END, HOLDOUT_START, BUDGET, SEED):

Research Corporate interest-rate swap-adjusted debt exposure in US equities and credit. Use only MANIFEST rows available by AS_OF_UTC and explicitly authorized for this study. Specify E_b=D_float,b+S_receive_fixed,b-S_pay_fixed,b; D and S are compatible benchmark reset notionals in bucket b; sign convention verified, no double count; scenario interest change=sum E_b delta r_b yearfraction.. Build reported floating debt share before evidence-backed reset-bucket bridge plus panel regression; test receive-fixed vs pay-fixed sign reversal; missing benchmark; expired swap; treat notional mistaken for fair value, hedges expire, current restated filings as an explicit threat. Decision clock: after filing dissemination; next quarter forecast. Report 10% lower next-quarter interest-expense MAE; >=98% evidence precision, uncertainty, hard violations, evidence URLs and source versions. For missing history, output BLOCKED rather than invent data. Use $250m monitored exposure × 5 bp assumed annual net only as a hypothetical benefit driver. No trading, deployment, legal certification or redistribution. Return JSON fields hypothesis, data_status, split_hash, baseline_metric, candidate_metric, constraints, evidence, stop_go, blockers, scenario_economics.
