# Wave: entry 2834 (2026-12-26)

## 2834. ksm memory sharing requires different configuration parameters per workload for maximum savings: cpu copy-on-write overhead versus sharing benefit trade — adaptive aggressiveness needed as memory availability changes — empirical analysis — https://doi.org/10.1109/hipc.2013.6799096

- Grade: B+ (peer-reviewed empirical analysis)
- Bucket: linux-memory. Deduplication joins the pattern: ksm benefit is workload-sharing-opportunity-dependent and its cost is cpu scanning plus cow faults — the correct aggressiveness varies with both workload and memory pressure over time. Static ksm configuration cannot be right continuously. The need for adaptive feedback configuration documented over a decade ago — senpai-before-senpai.
