# 12 — Australian Building Approval-to-Commencement Conversion and Supplier Demand

**B — Domestic/global quant | Australian equities and macro | Priority 96/100 | Proposal only**

Proposed Python 3.11+ stack: scipy, statsmodels, polars; shared pyarrow/duckdb for immutable snapshots and pytest for tests. Adapters expose read(source_id, as_of)->typed records; feature builder build(records, decision_at); baseline/candidate fit(train), predict(as_of_features); evaluator compare(predictions, realized, costs). Domain input region, building_type, approval_count, commencements, completion_count, release_version, issuer geography; preserve unit and time metadata. Proposed pinning: resolve versions with uv lock in isolated environment; freeze hash-verified lock after compatibility tests, no guessed version or claimed installed package. No actual executable adapter, CLI or API implemented. Guard against Revised approvals, inconsistent units, incomplete quarter, seasonal change.
