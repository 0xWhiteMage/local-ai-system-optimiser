# Wave: entry 3557 (2026-12-26)

## 3557. existing schedulers greedily admit prefill without considering future decode kv requirements causing overflows and preemption: predictive admission yields up to 7.34x throughput and 8x lower latency — measurement — https://dl.acm.org/doi/full/10.1145/3806645.3807819

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The admission-myopia cost quantified: prefill admission creates a decode memory liability the scheduler never prices — the overflow-preemption cascade is a direct consequence of not simulating forward. Largest gains on long-context where liability is biggest. Admission control needs memory futures not memory present.
