# Wave: entry 1893 (2026-12-25)

## 1893. nvml energy counters underestimate by 95.4 percent at sub-100ms sampling on consumer gpus: stale reads dominate, reliability is device and interval dependent — measurement-frequency study — https://energy.acm.org/eir/evaluating-the-influence-of-measurement-frequency-on-energy-readings-using-intel-rapl-and-nvidia-nvml/
- Grade: A- (588 controlled runs)
- Bucket: measurement-methodology. Power measurement itself is a trap: nvml cumulative-energy counters are unreliable at short intervals in platform-dependent ways — consumer gpus lie by 95% while datacenter parts agree with integrated power. Energy attribution tooling built on unvalidated nvml counters is measuring noise. Prefer power integration over cumulative counters; sample rapl at 10ms or coarser. Benchmarks comparing energy claims need to audit the measurement path before the numbers.
