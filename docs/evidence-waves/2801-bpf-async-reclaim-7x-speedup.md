# Wave: entry 2801 (2026-12-26)

## 2801. bpf-driven asynchronous proactive reclaim: pressured workload finishes in 2.0s versus 15.3s baseline — 62-94 percent speedup — reclaim never blocks the monitored workload — kernel sample implementation — https://github.com/teawater/memcg-async-reclaim

- Grade: B+ (kernel-adjacent measurement)
- Bucket: linux-memory. The reclaim-architecture proof of concept: moving reclaim decisions out of the allocation path into asynchronous bpf-driven passes nearly eliminates the latency cost — the direct-reclaim problem is architectural not inherent. When memory policy becomes programmable, the static-sysctl era ends: when and how hard to reclaim becomes workload-specific policy rather than hard-coded thresholds.
