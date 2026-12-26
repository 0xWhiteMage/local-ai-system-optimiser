# Wave: entry 3970 (2026-12-26)

## 3970. single-process benchmark load generators saturate at a fraction of target rates — vllm bench caps at 146 of 1000 target qps — producing 7.2x throughput measurement discrepancies and up to 58 seconds of phantom latency — measurement — https://arxiv.org/html/2605.24217

- Grade: A- (controlled measurement)
- Bucket: measurement. The load-fidelity failure quantified: most published serving benchmarks cannot generate the load they claim meaning measurements reflect client saturation not server capacity — benchmark tool architecture determines results. Serving numbers in the literature are systematically load-starved. Rate fidelity is a validity prerequisite.
