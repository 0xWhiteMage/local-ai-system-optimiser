# Wave: entry 1656 (2026-12-24)

## 1656. production kv cache reuse is skewed and workload-dependent: single-turn reuse equals multi-turn in importance, reuse patterns predictable within categories, and ideal cache size is moderate — large cloud provider characterization — https://www.usenix.org/conference/atc25/presentation/wang-jiahao
- Grade: A (first production characterization)
- Bucket: serving-memory. Real KV cache workloads differ from synthetic assumptions: reuse is skewed, single-turn cross-request reuse matters as much as conversational reuse, and eviction policies are highly workload-dependent. A workload-aware eviction policy outperforms LRU under real traces with limited capacity. Cache sizing and eviction are deployment-specific arithmetic — the moderate ideal cache size means capacity beyond it buys nothing.
