# Wave: entry 9306 (2026-12-26)

## 9306. Hierarchical context caching in production: fragmented I/O from paged layouts prevents full bandwidth utilization when transferring cached context back to GPU, and existing schedulers fail to account for cache-loading delays — systems end up loading-bound rather than compute-bound; GPU-assisted I/O decoupling layouts plus cache-aware scheduling cuts TTFT up to 5x. https://arxiv.org/abs/2508.18572

- Grade: A
- Bucket: memory-hierarchy
