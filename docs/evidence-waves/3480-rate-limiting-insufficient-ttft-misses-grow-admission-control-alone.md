# Wave: entry 3480 (2026-12-26)

## 3480. admission control with fcfs still incurs 6.8-28.9 percent ttft miss rates as slos tighten: rate limiting alone is insufficient for deadline guarantees formal schedulability requires response-time analysis — measurement — https://doi.org/10.3389/fcomp.2026.1873627

- Grade: B+ (formal analysis with measurement)
- Bucket: serving. The admission-control ceiling documented: keeping utilization below capacity does not prevent ttft misses because prefill duration variance creates blocking even at safe average load — scheduling granularity inside the admitted set determines tails. Goodput claims need schedulability analysis not just rate arithmetic.
