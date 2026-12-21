# 13 — Japan Foreign Securities Flow Holiday and Sign Harmonization

**B — Domestic/global quant | Japan FX and global rates | Priority 95/100 | Proposal only**

Proposed Python 3.11+ stack: polars, statsmodels, exchange-calendars; shared pyarrow/duckdb for immutable snapshots and pytest for tests. Adapters expose read(source_id, as_of)->typed records; feature builder build(records, decision_at); baseline/candidate fit(train), predict(as_of_features); evaluator compare(predictions, realized, costs). Domain input report_date, period_start/end, transaction category, flow JPY, sign regime, holiday count, FX observations; preserve unit and time metadata. Proposed pinning: resolve versions with uv lock in isolated environment; freeze hash-verified lock after compatibility tests, no guessed version or claimed installed package. No actual executable adapter, CLI or API implemented. Guard against Pre-2014 sign inversion, holiday shortened week, revision, investor coverage changes.
