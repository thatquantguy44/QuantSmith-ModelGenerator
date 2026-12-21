# 17 — Canadian Grain Rail Car-Cycle Congestion and Prairie Basis

**B — Domestic/global quant | Canada grain / rail equities | Priority 91/100 | Proposal only**

Proposed Python 3.11+ stack: polars, statsmodels, scipy; shared pyarrow/duckdb for immutable snapshots and pytest for tests. Adapters expose read(source_id, as_of)->typed records; feature builder build(records, decision_at); baseline/candidate fit(train), predict(as_of_features); evaluator compare(predictions, realized, costs). Domain input crop_week, reported car cycles, cars in service or proxy, load factor, shipments, stocks, regional cash prices; preserve unit and time metadata. Proposed pinning: resolve versions with uv lock in isolated environment; freeze hash-verified lock after compatibility tests, no guessed version or claimed installed package. No actual executable adapter, CLI or API implemented. Guard against Weather disruption, double-counted cars, cycle zero, crop-year rollover.
