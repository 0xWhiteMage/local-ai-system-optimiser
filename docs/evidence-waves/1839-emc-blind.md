# Wave: entry 1839 (2026-12-25)

## 1839. memory-clock state is a required governor input: emc-blind dvfs misses 25-28 percent of deadline cycles while memory-aware holds under 0.9 percent — deployed jetson governor measurement — https://arxiv.org/html/2606.16106
- Grade: A- (deployed system measurement)
- Bucket: gpu-power. Production-governor proof that memory clock is a first-order dvfs dimension: treating it as fixed or invisible causes systematic deadline misses. Compute-clock-only control is structurally insufficient on memory-bound workloads — the memory fabric clock decides whether compute frequency even matters. Validates the prohibition on memory-clock locking as a universal lever while confirming memory frequency is the binding constraint to measure.
