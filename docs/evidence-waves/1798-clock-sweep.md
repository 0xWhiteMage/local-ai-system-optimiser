# Wave: entry 1798 (2026-12-25)

## 1798. full gb10 clock sweep 1400-2600 mhz: 2000 mhz gives 16.7 tok/s at 22w versus unlimited 17.5 at 45w — video generation gains end at 2200-2400; above 2600 the clock stays 2495 — nacyot operator measurement — https://artifacts.nacyot.com/dgx-spark-node-setup-en/
- Grade: A- (systematic operator sweep, third independent)
- Bucket: gpu-power. The decode power curve quantified per cap: halving the clock cap roughly halves decode power at single-digit percent throughput cost — and different workloads have different knees (video generation compute-bound wants 2200-2400, llm decode memory-bound is indifferent down to 1800). The one-cap-fits-all premise is workload-dependent, matching the project's 2200 recommendation as the balanced knee. Clock capping is a benchmark condition: numbers without the cap condition are not comparable.
