# Wave: entry 3719 (2026-12-26)

## 3719. memory clock state shifts median inference latency up to 45 percent but cpu-times-gpu frequency estimators cannot observe it: emc-blind governors miss 25-28 percent of deadline cycles — measurement — https://arxiv.org/html/2606.16106v2

- Grade: B+ (controlled measurement)
- Bucket: power-thermal. The memory-clock observability gap documented: dvfs models treating frequency as cpu-plus-gpu miss the third clock domain that determines memory-bound workload latency — governor decisions based on incomplete state land on infeasible operating points. Memory frequency is a first-order inference variable hidden from standard tuning. Validates memory-clock findings.
