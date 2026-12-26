# Wave: entry 3479 (2026-12-26)

## 3479. intensive background writeback on fast storage significantly interferes with foreground io: foreground bandwidth degrades 31.7 percent during active writeback phases — measurement — https://www.usenix.org/system/files/atc24-li-zhiyue.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-io. The writeback interference measured on modern nvme: the kernel flushing machinery consumes the same device queues foreground latency depends on — faster storage makes interference worse not better. Dirty-page management is a latency variable even when memory is plentiful because the flush cost arrives in io not memory.
