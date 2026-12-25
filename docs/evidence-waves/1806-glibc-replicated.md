# Wave: entry 1806 (2026-12-25)

## 1806. glibc malloc hugepage tunable replicated independently: up to 21 percent more requests per second and a fifth sooner first token — page faults fell 124000 to 1850 per request — tensward h100 l4 measurement — https://tensward.com/blog/huge-pages-llama-cpp
- Grade: A- (operator measurement, two gpu models, fresh server per run)
- Bucket: memory-management. CROSS-SYSTEM replication of the glibc-hugepage finding with the mechanism quantified: the GPU was idle half the time because the snapshot-writing thread was stuck in page faults — 124k faults per request is an allocation-pattern pathology, and hugepages fix it at the source. Mechanism insight: the same thread feeds the GPU, so host-side memory stalls become GPU idle time directly. First-token improvement exceeds throughput improvement — the fault storm is concentrated in the prefill/snapshot phase.
