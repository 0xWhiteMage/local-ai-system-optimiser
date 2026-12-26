# Wave: entry 4041 (2026-12-26)

## 4041. pytorch gpu memory allocation fragments because freed blocks do not match later tensor sizes: reserved memory grows beyond active memory purely from allocation ordering — measurement — https://arxiv.org/abs/2607.11136

- Grade: B+ (controlled measurement)
- Bucket: kv-cache. The gpu allocator fragmentation mechanism documented: allocation-order-dependent holes mean identical logical memory consumption yields different physical requirements depending on history — gpu memory capacity is partly consumed by allocator artifacts. Memory efficiency is history-dependent. Allocator fragmentation is structural.
