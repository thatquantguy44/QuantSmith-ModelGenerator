# PLAN — Concurrent Locate Queue Fairness and Capacity Allocation
**QMG-20261130-03 | A — Securities finance | US equity stock-loan locates | priority 95/100 | proposed design**

## Architecture and data contract
`source/locate-queue-fairness -> raw_event -> asof_snapshot -> baseline/locate-queue-fairness -> candidate/locate-queue-fairness -> economics/locate-queue-fairness -> review`. Raw records retain provider key, security/country identity, geography/currency, units, `observed_at`, `published_at`, `available_at`, `ingested_at`, version, license tier and source URL. Canonical event joins must log unmatched US equity stock-loan locates identifiers rather than silently dropping them.

**Temporal join:** Snapshot inventory at locate receipt; decision at microbatch close before request expiry; never use later borrow fills as inputs. Compute features only when `available_at <= decision_time`; outcomes begin after the first executable quote, and late corrections remain a separate vintage. The joined dataset requires a universe that includes disappeared issuers, contracts, or inactive events where applicable.

**Build order:** public-source schema probe (no persistent raw redistribution); synthetic fixture for Duplicate-inventory synthetic race and request-order randomization; assert zero over-allocation.; implement Timestamp FIFO with hard capacity check; implement min-cost flow with calibrated conversion probabilities; compare online constrained bandit with conservative off-policy evaluation only after evaluation. Private adapter is disabled by default and needs entitlement approval.

**Alternative architecture:** manual event ledger and rule screen for small event counts; choose it if timestamps or licensed stock-loan indicative fee, quote and short interest cannot be licensed at usable history. **Decision guardrail:** One share cannot satisfy two locates; legal priority, borrower caps, expiration, and audit order override objective.
