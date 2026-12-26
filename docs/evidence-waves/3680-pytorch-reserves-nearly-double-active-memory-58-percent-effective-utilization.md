# Wave: entry 3680 (2026-12-26)

## 3680. pytorch caching allocator reserves 33-45gb while active peaks are only 19-38gb yielding 58 percent effective utilization: static layout keeps reserved close to active reaching 97-99 percent — measurement — https://arxiv.org/abs/2607.11136

- Grade: B+ (controlled measurement)
- Bucket: inference-physics. The allocator overhead magnitude documented: nearly half of reserved gpu memory is allocator waste not workload need — capacity planning against reserved memory halves effective capacity. Expandable segments help but leave overhead. Memory efficiency is an allocator-design property.
