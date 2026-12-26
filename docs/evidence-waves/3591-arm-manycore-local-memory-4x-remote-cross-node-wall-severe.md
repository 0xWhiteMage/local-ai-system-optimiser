# Wave: entry 3591 (2026-12-26)

## 3591. arm many-core measurements show local memory access approximately 4x faster than remote across nodes: the cross-node memory access wall is severe enough to dominate thread scaling — measurement — https://arxiv.org/html/2603.07770v2

- Grade: B+ (controlled measurement)
- Bucket: numa. The cross-node penalty measured at 4x on kunpeng arm platforms — much larger than the 20-30 percent x86 wire-delay penalty — because congestion compounds distance on many-core machines. Numa locality is a first-order throughput variable on arm servers. Thread scaling without memory placement is scaling into the wall.
