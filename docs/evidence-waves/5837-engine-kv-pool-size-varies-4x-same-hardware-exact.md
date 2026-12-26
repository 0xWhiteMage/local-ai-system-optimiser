# Wave: entry 5837 (2026-12-26)

## 5837. kv cache pool capacity varies 4x across serving engines on identical hardware with tensorrt llm exposing 291k tokens versus sglang 68k making engine selection a capacity decision not just a speed one while batch invariant determinism modes cost half throughput — controlled cross engine measurement — https://mcmlv1.com/assets/reports/h100-serving-engines/

- Grade: B+ (controlled measurement)
- Bucket: engine-evidence. Capacity variance across engines exact: kv pool size differs 4x making engine choice the largest capacity decision and determinism modes costing 2x throughput — engine dominance replicated.
