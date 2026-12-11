---
name: nz-dairy-product-mix
description: "Research workflow for New Zealand Dairy Auction Product-Mix and NZD Risk; point-in-time validation and falsification."
---
# Reusable skill
Trigger: Headline auction index mixes products with different importance for exporter revenue and margins.
1. Read SPEC and SOURCES; verify auction event × product × delivery period: product price, supply/volume, timestamp, historical basket, FX. 2. Apply clock: At published event results, next executable market session; weights pre-event and never contemporaneous sold mix. 3. Build deterministic fixture and Headline GDT index change + FX persistence. 4. Run proposed Fixed-basket distributed lag only after baseline parity. 5. Challenge Selection of traded products, contract month changes, FX reaction before result access; no fill claim. 6. Evaluate NZD volatility/revenue forecast MAE, net hedge cost; ≥10% improvement across held-out events. 7. Emit proposed manifest, comparison, claims ledger and BLOCKED/PASS/FAIL recommendation; human approves. Advanced extension: Hierarchical product/tenor state-space with composition uncertainty. Never invent outcomes or publish private inputs. Skill is documentation, not executable.
