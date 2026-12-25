# Wave: entry 2076 (2026-12-25)

## 2076. gb10 memory bandwidth asymmetric by agent: gpu reads 161 gb/s, cpu reads only 7.62 single-core — concurrent total 162.89 — first direct ptx-instrumented measurement — https://github.com/parallelArchitect/nvidia-uma-fault-probe
- Grade: A- (first direct hardware measurement, ptx instrumentation)
- Bucket: gb10-platform. The gb10 memory system measured directly for the first time: gpu access is fast, single-core cpu read bandwidth is shockingly low — explaining why cpu-side data processing bottlenecks serving pipelines on this hardware. Concurrent cpu+gpu access totals 162.89 gb/s against a 273 spec — the contention overhead is real but modest at these rates. Capacity planning must treat cpu and gpu bandwidth as separate budgets.
