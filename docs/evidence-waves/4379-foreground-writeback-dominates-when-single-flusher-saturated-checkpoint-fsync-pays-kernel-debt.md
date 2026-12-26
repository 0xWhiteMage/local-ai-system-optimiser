# Wave: entry 4379 (2026-12-26)

## 4379. when the single kernel flusher saturates the majority of writeback is driven by foreground processes through checkpoint fsync: dirty page debt is collected synchronously from applications — measurement — https://arxiv.org/abs/2609.12597

- Grade: A- (controlled measurement, ebpf)
- Bucket: linux-memory. The foreground writeback mechanism documented: kernel flushers falling behind transfers writeback cost to application threads making io stalls hidden application latency — apps pay kernel debt. Flusher saturates. Stalls are foreground.
