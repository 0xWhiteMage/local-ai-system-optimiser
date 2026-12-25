# Wave: entry 2199 (2026-12-25)

## 2199. cuda context creation forces clocks up: sm jumps from 120-345 to 1410-2520 mhz the moment a context exists — the context overhead is 5-19 percent of tdp while parked vram costs statistically zero per gb — cross-architecture measurement — https://arxiv.org/abs/2605.23918v2
- Grade: A (controlled cross-architecture measurement with regression statistics)
- Bucket: gpu-power. The gpu idle-power anatomy completed: dram physics predicts zero per-gb cost and measurement confirms it — parked model memory is free. The entire parking tax is the cuda context forcing dvfs into high clock state. Consolidation logic: one gpu with many models beats many gpus with one model each — contexts not capacity are the cost. Directly actionable for multi-model serving fleet design.
