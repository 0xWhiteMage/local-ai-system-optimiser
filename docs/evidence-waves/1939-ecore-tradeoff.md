# Wave: entry 1939 (2026-12-25)

## 1939. e-cores cost 39.5 percent tail latency but save 30 percent power on latency-critical workloads: the energy-latency tradeoff is quantifiable per workload class — db workload measurement — https://doi.org/10.1145/3662010.3663444
- Grade: A- (controlled measurement)
- Bucket: cpu-topology. The hybrid-core tradeoff quantified cleanly: e-cores are a power decision with a measurable tail-latency price, not a free efficiency win. For batch-1 inference decode — a latency-critical memory-bound workload — the p-core/e-core placement choice is exactly this tradeoff. Tuning guides that treat e-cores as free capacity ignore the measured tail cost; guides that say never-use-e-cores ignore the measured power win. Workload-dependent again.
