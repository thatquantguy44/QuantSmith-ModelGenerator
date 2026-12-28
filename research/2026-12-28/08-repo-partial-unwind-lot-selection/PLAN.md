# Repo partial unwind lot selection and remaining economics

Q27-08 | A — Securities Finance | US and European bilateral repo

## Architecture and contract
Adapter repo_partial_unwind_lot_selection.ingest maps Public repo and security metadata only; no partial-close confirmations. into timestamped records; separate licensed adapter for Executable replacement rates and security marks; permissioned Original lot IDs, authorized unwind rules, accrued fees and settlement evidence stays outside the public project. Define typed schema raw(source_id, entity_id, observed_at, published_at, available_at, version, field, value, unit, rights, hash), decisions(decision_id, decision_at, entity_id, eligible_set_hash), outcomes(decision_id, outcome_at, label, unit, adjudication_version). Domain feature adapter builds only the inputs named in: min sum_j x_j (k_j + PV_j); sum x_j=Q; 0<=x_j<=q_j; x_j lot quantity closed, q_j open quantity, k_j authorized unwind fee, PV_j signed difference in remaining financing cost versus replacement on common horizon. Fixed allocation if agreement requires it; no unauthorized netting.

Store observed_at, published_at, ingested_at, available_at=max(published_at, ingested_at), source_id, version, entity_id, units, rights and content hash. Require available_at <= decision_at; keep raw vintages immutable; unknown timestamps/units/rights block features. Fit transformations only on training. Preserve delisted, rejected, failed and withdrawn observations where legally permitted. No restricted or internal records in this public repository.
Clock: Before authorized unwind acceptance with then-open balances; confirm actual closure after execution.
Implement baseline FIFO within approved eligible lots first, then Lot-level linear or integer cost allocation. Challenger Rolling stochastic lot selection with replacement rates and inventory restrictions only after simple model survives holdout; otherwise stop. Domain-specific failure: Two same-CUSIP lots have different rate/maturity; mandatory FIFO overrides apparent cheaper close.
Data acquisition, schema validation and real runtime remain BLOCKED.
