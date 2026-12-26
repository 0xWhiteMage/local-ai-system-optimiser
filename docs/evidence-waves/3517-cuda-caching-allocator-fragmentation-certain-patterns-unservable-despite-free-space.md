# Wave: entry 3517 (2026-12-26)

## 3517. certain allocation patterns fragment the cuda caching allocator so that requests fail despite technically sufficient free space: reserved memory and usable memory diverge structurally in llm serving — documentation — https://docs.pytorch.org/devlogs/eager/2026-06-01-cuda-caching-allocator/

- Grade: A- (PyTorch vendor documentation)
- Bucket: engines. The allocator fragmentation documented by the vendor: penny-inching gpu memory utilization hits a structural ceiling because free space is not contiguous usable space — the llm serving practice of maximizing kv allocation inherits allocator-shaped risk. Every megabyte saved for kv cache increases exposure to the fragmentation boundary.
