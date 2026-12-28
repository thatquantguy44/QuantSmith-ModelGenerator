# Securities-loan withholding recovery cash duration

Q27-05 | A — Securities Finance | US-source distributions / cross-border owners

## Architecture and contract
Adapter loan_withholding_recovery_duration.ingest maps IRS guidance describes substitute payments and withholding; no refund eligibility or timing for any specific owner. into timestamped records; separate licensed adapter for Tax event reference feed and official FX marks; permissioned Approved tax documentation, claim status, cash receipts and adjudicated eligibility stays outside the public project. Define typed schema raw(source_id, entity_id, observed_at, published_at, available_at, version, field, value, unit, rights, hash), decisions(decision_id, decision_at, entity_id, eligible_set_hash), outcomes(decision_id, outcome_at, label, unit, adjudication_version). Domain feature adapter builds only the inputs named in: PV_loss=W-sum_k p_k R_k/(1+r)^(t_k/365); W withheld cash, R_k eligible refund in scenario k, t_k days to receipt, r discount rate; sum p_k<=1, R_k<=W, no claim without verified eligibility. Compare authorized review priority by recoverable PV per analyst hour.

Store observed_at, published_at, ingested_at, available_at=max(published_at, ingested_at), source_id, version, entity_id, units, rights and content hash. Require available_at <= decision_at; keep raw vintages immutable; unknown timestamps/units/rights block features. Fit transformations only on training. Preserve delisted, rejected, failed and withdrawn observations where legally permitted. No restricted or internal records in this public repository.
Clock: At payment posting or claim status update; never use eventual refund amount until posted.
Implement baseline Rank by gross withheld amount first, then Competing-risk recovery timing and evidence-based priority. Challenger Robust interval recovery with administrative censoring and tax review only after simple model survives holdout; otherwise stop. Domain-specific failure: Unverified treaty documentation must return abstention, even if historical recovery is high.
Data acquisition, schema validation and real runtime remain BLOCKED.
