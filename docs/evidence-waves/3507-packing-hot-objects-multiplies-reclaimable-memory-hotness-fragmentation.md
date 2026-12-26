# Wave: entry 3507 (2026-12-26)

## 3507. packing hot objects onto shared pages multiplies the memory proactive reclaim can actually free because scattered hot objects pin whole pages: object placement determines reclaimability independent of access frequency — measurement — https://arxiv.org/abs/2612.02176

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The hotness-fragmentation mechanism confirmed with cgroup v2 reclaim: memory savings depend on where objects land not just how often they are touched — placement is an application-level property the kernel cannot fix. Even perfect hotness detection cannot reclaim a page one hot object pins. Memory efficiency is application-architecture-determined.
