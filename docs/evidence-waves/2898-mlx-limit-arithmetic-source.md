# Wave: entry 2898 (2026-12-26)

## 2898. mlx allocator source: block limit is min of 1.5x recommended working set and 95 percent of memory, gc limit 95 percent of recommended — the default limits are arithmetic not magic — source code documentation — https://raw.githubusercontent.com/ml-explore/mlx/main/mlx/backend/metal/allocator.cpp

- Grade: A- (source code)
- Bucket: apple-memory. The mlx memory limits decompiled: the defaults are simple multipliers of the metal recommendation — a heuristic stack two layers deep (metal's recommendation times mlx's multiplier). Every layer of heuristic is a place workload reality diverges from the default. Reading the allocator source is the only way to know what memory policy you are actually running.
