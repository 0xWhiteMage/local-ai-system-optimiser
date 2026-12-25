# Wave: entry 1882 (2026-12-25)

## 1882. glibc malloc returns memory to the os only when the top chunk is large enough: arena structure means fragmentation is structural, arenas cap at 8x core count with a mutex each — allocator internals analysis — https://arxiv.org/abs/1905.01135
- Grade: A- (systematic analysis)
- Bucket: memory-management. Why python serving processes never shrink: glibc's design returns memory only in contiguous top chunks, so scattered long-lived allocations pin the heap forever — the mechanism behind the leak-looking growth in long-running servers that is actually fragmentation, not leakage. Arena mutex contention is a thread-scaling ceiling for allocation-heavy phases. jemalloc/tcmalloc differ meaningfully under memory pressure — allocator choice is an undocumented engine-performance variable.
