---
name: dealer-fail-imbalance
description: "Research workflow for Primary-Dealer Receive/Deliver Fail Imbalance Monitor; point-in-time validation and falsification."
---
# Reusable skill
Trigger: Gross fails alone obscure whether reported receiving and delivering failures are asymmetric across security groups.
1. Read SPEC and SOURCES; verify week × asset category: cumulative receive/deliver fails, financing volume, release date and revisions. 2. Apply clock: First public release after reporting week; forecast next not-yet-published week. 3. Build deterministic fixture and Trailing gross fails quantile. 4. Run proposed Quantile regression with lagged normalized imbalance only after baseline parity. 5. Challenge Fails include outright trades; no inferred dealer identity or causal direction; test category breaks and zero totals. 6. Evaluate Pinball loss, alert precision; ≥10% improvement at same false alert rate. 7. Emit proposed manifest, comparison, claims ledger and BLOCKED/PASS/FAIL recommendation; human approves. Advanced extension: Multivariate state-space regime model with reporting-break indicators. Never invent outcomes or publish private inputs. Skill is documentation, not executable.
