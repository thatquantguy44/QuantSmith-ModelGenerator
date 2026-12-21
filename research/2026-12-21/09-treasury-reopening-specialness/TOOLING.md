# 09 — Treasury Reopening Settlement Supply Shock to Specialness

**A — Securities finance | US Treasury repo | Priority 89/100 | Proposal only**

Proposed Python 3.11+ stack: linearmodels, statsmodels, polars; shared pyarrow/duckdb for immutable snapshots and pytest for tests. Adapters expose read(source_id, as_of)->typed records; feature builder build(records, decision_at); baseline/candidate fit(train), predict(as_of_features); evaluator compare(predictions, realized, costs). Domain input CUSIP, announcement/result/issue timestamps, offered/accepted par, outstanding float, GC and specific repo quote; preserve unit and time metadata. Proposed pinning: resolve versions with uv lock in isolated environment; freeze hash-verified lock after compatibility tests, no guessed version or claimed installed package. No actual executable adapter, CLI or API implemented. Guard against Anticipation, unscheduled reopening, simultaneous buybacks, no quote.
