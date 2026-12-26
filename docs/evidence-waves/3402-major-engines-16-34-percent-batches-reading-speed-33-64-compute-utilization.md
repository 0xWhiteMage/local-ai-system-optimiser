# Wave: entry 3402 (2026-12-26)

## 3402. only 16-34 percent of batches across orca vllm fastgen and sarathi-serve complete within reading speed while gpu compute utilization averages 33-64 percent of the token budget — measurement — https://dl.acm.org/doi/10.1145/3832810.3832922

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The cross-engine utilization ceiling documented: no major serving engine keeps most iterations inside interactive latency or most compute occupied — scheduling inefficiency is systemic not implementation-specific. Confirms the engine-choice-is-noise finding: the shared ceiling matters more than the spread between engines.
