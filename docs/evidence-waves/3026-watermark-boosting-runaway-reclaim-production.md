# Wave: entry 3026 (2026-12-26)

## 3026. watermark boosting caused runaway reclaim in production: machines reclaiming to 10gb free with cache refault stalls while memory was plentiful — google disables it because throughput scales with available memory — production kernel documentation — https://github.com/googleprodkernel/linux-cc/commit/597c892038e08098b17ccfe65afd9677e6979800

- Grade: A (production kernel commit documentation)
- Bucket: linux-memory. The fragmentation-defense cost documented by the operator: proactive anti-fragmentation reclaim destroys page cache to protect against future fragmentation — trading today's performance for tomorrow's allocation success. Google chose utilization over fragmentation protection, and the kernel made boosting conditional. Another replication that memory management defaults optimize for worst cases at steady-state cost.
