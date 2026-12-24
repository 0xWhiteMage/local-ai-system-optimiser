# Wave: entry 1690 (2026-12-24)

## 1690. pytorch caching allocator achieves only 58-89 percent memory utilization: fragmentation means oom happens even when active tensors would fit — diffusion serving measurement — https://arxiv.org/abs/2607.11136
- Grade: B+ (systematic measurement)
- Bucket: gpu-memory. GPU memory capacity is not what it appears: allocator fragmentation wastes 11-42% of reserved memory, so OOM fires while active tensors fit comfortably. Expandable segments reduce but don't eliminate the gap and add page-mapping latency on large allocations. Memory headroom requirements are allocator-property-dependent: effective GPU memory is less than nominal by an allocator-specific fraction.
