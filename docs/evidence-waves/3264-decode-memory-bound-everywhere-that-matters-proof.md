# Wave: entry 3264 (2026-12-26)

## 3264. the batch at which decode weights could become compute bound is exactly the batch where any meaningful context makes kv dominant: decode is memory bound everywhere that matters — formal analysis — https://arxiv.org/abs/2609.30854

- Grade: A- (peer-reviewed analysis)
- Bucket: decode-physics. The memory-bound impossibility proof completed: the compute-bound escape hatch closes exactly where it opens — batch 295 makes weights compute-bound but also makes a single page of context kv-bound. Even 2-bit kv storage leaves intensity 4.6x below the h100 ridge. No system configuration can make decode compute-bound: bandwidth and latency are the only levers, permanently.
