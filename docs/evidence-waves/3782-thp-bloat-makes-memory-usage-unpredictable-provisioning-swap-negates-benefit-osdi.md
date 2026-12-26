# Wave: entry 3782 (2026-12-26)

## 3782. thp memory bloat makes production memory usage unpredictable and can push provisioned systems into swapping which negates the entire caching benefit: redis measured at 69 percent bloat mongodb 23 — measurement — https://usenix.org/system/files/conference/osdi16/osdi16-kwon.pdf

- Grade: A (peer-reviewed osdi measurement)
- Bucket: thp. The osdi-grade evidence on the experimental thp tier: greedy hugepage promotion creates internal fragmentation proportional to allocation sparsity — an administrator provisioning 1.5x overhead still hits swap because thp usage depends on fragmentation state. Memory accounting becomes non-deterministic. The bloat-latency tradeoff is workload-allocation-pattern shaped. Experimental placement confirmed correct with strong negative evidence class.
