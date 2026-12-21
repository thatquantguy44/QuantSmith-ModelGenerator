# 02 — Collateral Concentration Denominator-Cliff Stress

**A — Securities finance | US/EU collateralized financing | Priority 96/100 | Proposal only**

Proposed Python 3.11+ stack: numpy, scipy, cvxpy, hypothesis; shared pyarrow/duckdb for immutable snapshots and pytest for tests. Adapters expose read(source_id, as_of)->typed records; feature builder build(records, decision_at); baseline/candidate fit(train), predict(as_of_features); evaluator compare(predictions, realized, costs). Domain input lot_id, issuer_id, valuation_basis, price, haircut, concentration_cap, scenario_id, withdrawal_status; preserve unit and time metadata. Proposed pinning: resolve versions with uv lock in isolated environment; freeze hash-verified lock after compatibility tests, no guessed version or claimed installed package. No actual executable adapter, CLI or API implemented. Guard against Unrelated asset shock, zero denominator, haircut basis mismatch.
