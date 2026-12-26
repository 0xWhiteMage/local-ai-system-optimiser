# Wave: entry 3789 (2026-12-26)

## 3789. both lru and mglru thrash when mmap-ed model memory exceeds availability: 10 percent below model size costs 28 percent lru and 24 percent mglru performance — measurement — https://acm-stag.literatumonline.com/doi/10.1145/3736586

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The mmap-cliff replication across eviction algorithms: neither generation-aware nor classic eviction can solve the thrashing because inference access patterns defeat recency tracking — every page is hot in sequence so eviction always removes soon-needed pages. Memory reclamation improvements cannot fix undersized memory. The only fix is fitting the model.
