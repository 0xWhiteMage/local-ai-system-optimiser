# Wave: entry 4220 (2026-12-26)

## 4220. memory pool fragmentation accounts for 33.6-43.4 percent of unallocated memory in vllm serving: allocator fragmentation is the dominant memory waste in production inference — measurement — https://arxiv.org/abs/2606.11916

- Grade: A- (controlled measurement)
- Bucket: serving. The memory pool fragmentation quantified: over a third of unallocated memory is lost to allocator fragmentation making memory capacity effectively smaller than physical — fragmentation is the dominant waste. Memory is there but unusable. Allocator overhead is real.
