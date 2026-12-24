# Wave: entry 1580 (2026-12-24)

## 1580. damon access monitoring costs about 1 percent cpu with worst case 4 percent slowdown: accurate memory access data is cheap enough for continuous production use — daos evaluation — https://doi.org/10.1145/3502181.3531466
- Grade: A (peer-reviewed systematic evaluation)
- Bucket: measurement. Continuous memory-access monitoring is affordable: DAMON's overhead-control mechanisms keep costs at ~1.4% of one CPU with 1% average (4% worst) workload slowdown regardless of monitored memory size. Data-driven memory management no longer has an overhead excuse — the instrumentation cost of knowing what memory is hot is below the noise floor of the effects being managed.
