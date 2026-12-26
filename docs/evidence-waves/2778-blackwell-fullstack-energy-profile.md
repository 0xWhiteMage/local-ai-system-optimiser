# Wave: entry 2778 (2026-12-26)

## 2778. full-stack energy profiling on blackwell: nvml gpu rapl cpu dram and ipmi system sensors in one timing loop — energy per token measured at every level — qwen 27b continuous serving — https://arxiv.org/html/2609.29707v1

- Grade: A- (peer-reviewed measurement methodology)
- Bucket: power-energy. The energy-measurement stack documented: gpu counters miss cpu dram and fans; system-level ipmi at 1hz misses bursts; rapl misses gpu. Only the combination tells where energy actually goes — most energy-per-token claims in the literature measure one interface and silently miss the rest. The denominator problem quantified: total system energy per token is the honest metric.
