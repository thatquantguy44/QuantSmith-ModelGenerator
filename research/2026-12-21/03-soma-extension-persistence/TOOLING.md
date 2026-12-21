# 03 — SOMA Loan Extension Persistence and Scarcity Duration

**A — Securities finance | US Treasury securities lending | Priority 95/100 | Proposal only**

Proposed Python 3.11+ stack: polars, statsmodels, scipy; shared pyarrow/duckdb for immutable snapshots and pytest for tests. Adapters expose read(source_id, as_of)->typed records; feature builder build(records, decision_at); baseline/candidate fit(train), predict(as_of_features); evaluator compare(predictions, realized, costs). Domain input CUSIP, operation_type, accepted_par, extension_par, extension_fee, released_at, GC/specific repo rate; preserve unit and time metadata. Proposed pinning: resolve versions with uv lock in isolated environment; freeze hash-verified lock after compatibility tests, no guessed version or claimed installed package. No actual executable adapter, CLI or API implemented. Guard against Exercise mixed into extensions, zero amounts, missing quotes not zero.
