# Wave: entry 2767 (2026-12-26)

## 2767. cxl memory slowdown is predictable but workload-dependent: dram run exposes causal pressure points, 12 counters decompose slowdown into demand reads cache prefetching and stores — 91-97 percent accuracy across 265 workloads — asplos measurement — https://huaicheng.github.io/p/asplos26-camp.pdf

- Grade: A (peer-reviewed measurement)
- Bucket: memory-tiering. The heterogeneous-memory question has no universal answer but a measurable one: cxl slowdown is workload-mechanism-determined — the same latency costs differently depending on whether the workload stalls on demand reads, prefetching, or stores. Weighted interleaving has a closed-form optimum per dram-cxl ratio. Tiered memory joins the long list of placement-is-a-workload-function findings — with the corrective being measurement infrastructure, not heuristics.
