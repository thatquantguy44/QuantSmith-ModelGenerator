---
name: sofr-median-influence
description: "Research workflow for SOFR Volume-Median Influence and Clearing-Mix Sensitivity; point-in-time validation and falsification."
---
# Reusable skill
Trigger: A stable median can conceal sensitivity to marginal changes in volume distribution around its central rank.
1. Read SPEC and SOURCES; verify business day × rate percentile: published SOFR quantiles/volume; optional eligible transaction rates/weights. 2. Apply clock: After actual benchmark release; freeze vintage and model next release; no intraday assumption. 3. Build deterministic fixture and Persistence and trailing median move. 4. Run proposed Partial-identification bounds using published quantiles only after baseline parity. 5. Challenge Quantile interpolation not identified; compositional filtering, unknown G, benchmark revisions; compare wide honest bounds. 6. Evaluate Interval coverage at least 90% for nominal 90% bands and ≥10% lower interval score vs baseline; no claim of exact influence with aggregates. 7. Emit proposed manifest, comparison, claims ledger and BLOCKED/PASS/FAIL recommendation; human approves. Advanced extension: Weighted empirical CDF perturbation on authorized eligible trades. Never invent outcomes or publish private inputs. Skill is documentation, not executable.
